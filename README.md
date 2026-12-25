
===== FILE: settings.gradle =====

pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement { repositories { google(); mavenCentral() } }
rootProject.name = "MyWorld"
include ':app'

===== FILE: build.gradle =====

plugins { id 'com.android.application' version '8.5.2' apply false }

===== FILE: app/build.gradle =====

plugins { id 'com.android.application' }
android {
    namespace 'com.myworld.maker'
    compileSdk 34
    defaultConfig {
        applicationId 'com.myworld.maker'
        minSdk 29
        targetSdk 34
        versionCode 1
        versionName '1.0'
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
}

===== FILE: app/src/main/AndroidManifest.xml =====

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <queries>
        <intent><action android:name="android.intent.action.TTS_SERVICE" /></intent>
    </queries>
    <application android:label="My World" android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
        <activity android:name=".MainActivity" android:exported="true"
            android:configChanges="orientation|screenSize|keyboardHidden">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>

===== FILE: app/src/main/java/com/myworld/maker/MainActivity.java =====

package com.myworld.maker;

import android.app.Activity;
import android.content.ContentValues;
import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.provider.MediaStore;
import android.speech.tts.TextToSpeech;
import android.speech.tts.UtteranceProgressListener;
import android.util.Base64;
import android.view.WindowManager;
import android.webkit.JavascriptInterface;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebSettings;
import android.webkit.WebView;

import java.io.File;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.file.Files;
import java.util.Locale;

public class MainActivity extends Activity {
    private WebView web;
    private TextToSpeech tts;
    private volatile Integer ttsStatus;
    private ValueCallback<Uri[]> fileCallback;
    private OutputStream out;
    private Uri outUri;

    @Override
    protected void onCreate(Bundle state) {
        super.onCreate(state);
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
        web = new WebView(this);
        WebSettings s = web.getSettings();
        s.setJavaScriptEnabled(true);
        s.setDomStorageEnabled(true);
        s.setMediaPlaybackRequiresUserGesture(false);
        web.setWebChromeClient(new WebChromeClient() {
            @Override
            public boolean onShowFileChooser(WebView view, ValueCallback<Uri[]> callback, FileChooserParams params) {
                if (fileCallback != null) fileCallback.onReceiveValue(null);
                fileCallback = callback;
                Intent intent = new Intent(Intent.ACTION_GET_CONTENT);
                intent.addCategory(Intent.CATEGORY_OPENABLE);
                intent.setType("text/*");
                startActivityForResult(intent, 1);
                return true;
            }
        });
        web.addJavascriptInterface(new Bridge(), "Android");
        tts = new TextToSpeech(this, status -> ttsStatus = status);
        tts.setOnUtteranceProgressListener(new UtteranceProgressListener() {
            @Override public void onStart(String id) { }
            @Override public void onDone(String id) {
                File f = new File(getCacheDir(), id + ".wav");
                try {
                    reply(id, Base64.encodeToString(Files.readAllBytes(f.toPath()), Base64.NO_WRAP));
                } catch (IOException e) {
                    reply(id, null);
                }
                f.delete();
            }
            @Override public void onError(String id) { reply(id, null); }
        });
        setContentView(web);
        web.loadUrl("file:///android_asset/index.html");
    }

    private void reply(String id, String data) {
        String arg = data == null ? "null" : "'" + data + "'";
        web.post(() -> web.evaluateJavascript("onSpeech('" + id + "'," + arg + ")", null));
    }

    @Override
    protected void onActivityResult(int request, int result, Intent data) {
        if (request == 1 && fileCallback != null) {
            fileCallback.onReceiveValue(WebChromeClient.FileChooserParams.parseResult(result, data));
            fileCallback = null;
        }
    }

    @Override
    protected void onDestroy() {
        tts.shutdown();
        super.onDestroy();
    }

    private class Bridge {
        @JavascriptInterface
        public void speak(String id, String text, String lang) {
            if (ttsStatus == null) {
                web.postDelayed(() -> speak(id, text, lang), 300);
                return;
            }
            if (ttsStatus != TextToSpeech.SUCCESS) {
                reply(id, null);
                return;
            }
            tts.setLanguage(new Locale(lang, "IN"));
            File f = new File(getCacheDir(), id + ".wav");
            if (tts.synthesizeToFile(text, new Bundle(), f, id) != TextToSpeech.SUCCESS) reply(id, null);
        }

        @JavascriptInterface
        public boolean beginSave(String name, String mime) {
            try {
                ContentValues v = new ContentValues();
                v.put(MediaStore.Video.Media.DISPLAY_NAME, name);
                v.put(MediaStore.Video.Media.MIME_TYPE, mime);
                v.put(MediaStore.Video.Media.RELATIVE_PATH, "Movies/MyWorld");
                outUri = getContentResolver().insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, v);
                if (outUri == null) return false;
                out = getContentResolver().openOutputStream(outUri);
                return out != null;
            } catch (Exception e) {
                return false;
            }
        }

        @JavascriptInterface
        public boolean writeChunk(String base64) {
            try {
                out.write(Base64.decode(base64, Base64.DEFAULT));
                return true;
            } catch (Exception e) {
                return false;
            }
        }

        @JavascriptInterface
        public boolean endSave() {
            try {
                out.close();
                return true;
            } catch (Exception e) {
                return false;
            }
        }
    }
}

===== FILE: app/src/main/assets/index.html =====

<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>My World Video Maker</title>
<style>
body{margin:0;padding:16px;font-family:system-ui,sans-serif;background:#12141c;color:#eee;max-width:520px;margin:auto}
h1{font-size:20px}label{display:block;margin:10px 0 4px;font-size:14px;color:#aab}
input,textarea,select,button{width:100%;box-sizing:border-box;font:inherit;padding:10px;border-radius:8px;border:1px solid #334;background:#1c2030;color:#eee}
button{margin-top:14px;background:#5b6cff;border:0;font-weight:600}button:disabled{opacity:.5}
canvas{width:100%;border-radius:12px;margin-top:14px;background:#000}
a{display:block;color:#9fb0ff;padding:10px 0}
</style></head><body>
<h1>My World Video Maker</h1>
<p>Works offline. No AI, no tokens. Put one item on each line.</p>
<label>World name</label><input id="world" value="Nimbara">
<label>Characters</label><textarea id="chars" rows="4">Tiko
Meera
Old Bramble
Zuno</textarea>
<label>Places</label><textarea id="places" rows="4">the Glass Forest
Lantern Lake
the Sleeping Mountain
Cloud Market</textarea>
<label>Magical things</label><textarea id="things" rows="4">a singing key
a jar of moonlight
a paper dragon
the last blue seed</textarea>
<label>Your script (optional .txt file)</label><input id="file" type="file" accept=".txt,text/plain">
<label>Or paste your script here</label><textarea id="script" rows="6" placeholder="[Lantern Lake]
In my world, the lake glows at night.
Meera: I have never seen it this bright!"></textarea>
<p>One line per scene. <b>[Place]</b> changes the background. <b>Name: words</b> shows that character. Leave empty for a random story. 90 to 130 words makes about one video.</p>
<label>How many videos (random stories only)</label><input id="count" type="number" min="1" value="1">
<button id="go">Make videos</button>
<button id="stop" disabled>Stop</button>
<p id="status">Keep this screen open while it records (40 to 60 seconds per video).</p>
<canvas id="c" width="720" height="1280"></canvas>
<div id="list"></div>
<script>
const $=id=>document.getElementById(id),cv=$('c'),g=cv.getContext('2d'),W=720,H=1280,MIN=40,MAX=60,APP=window.Android;
let stopFlag=false,audio;
function rng(s){return()=>{s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
const pick=(r,a)=>a[Math.floor(r()*a.length)];
const lines=(id,d)=>{const a=$(id).value.split('\n').map(s=>s.trim()).filter(Boolean);return a.length?a:[d]};
const hash=s=>[...s].reduce((h,c)=>Math.imul(h^c.charCodeAt(0),16777619),2166136261)>>>0;
const cap=s=>s[0].toUpperCase()+s.slice(1);

function story(r){
  const w=$('world').value.trim()||'My World',cs=lines('chars','Someone'),ps=lines('places','a far place'),ts=lines('things','a strange thing');
  const hero=pick(r,cs),others=cs.filter(c=>c!==hero),friend=others.length?pick(r,others):'a stranger';
  const p1=pick(r,ps),rest=ps.filter(p=>p!==p1),p2=rest.length?pick(r,rest):p1,t=pick(r,ts);
  const S=(place,who,o,extra)=>({place,who,text:pick(r,o),...extra}),A=[hero],B=[hero,friend];
  return{title:pick(r,[`${hero} and ${t}`,`The secret of ${p2}`,`A strange day in ${w}`,`Who took ${t}?`]),
  scenes:[
   S(p1,A,[`In my world, ${w}, ${hero} lives near ${p1}.`,`Welcome to ${w}. This is ${hero}.`]),
   S(p1,A,[`Every morning, ${hero} walked the same quiet path, hoping for something new.`,`${cap(hero)} always wondered what was hiding beyond ${p1}.`]),
   S(p1,A,[`One day, ${hero} found ${t} lying on the ground.`,`Then ${t} fell from the sky, right at ${hero}'s feet.`],{item:1}),
   S(p1,B,[`${cap(friend)} came running and said, do not touch it!`,`${cap(friend)} had heard old stories about it.`],{item:1}),
   S(p2,B,[`The stories said it belonged to ${p2}, far across the land.`,`So together they set off towards ${p2}.`],{item:1}),
   S(p2,B,[`The road was long, and strange shadows followed them all the way.`,`Nobody who went there had ever explained what they saw.`]),
   S(p2,B,[`At night, it suddenly began to glow.`,`Suddenly, the whole sky turned dark.`],{item:1,dark:1}),
   S(p2,B,[`Then a deep voice answered from far away. You are finally here.`,`The ground shook, and a hidden door slowly opened.`],{dark:1}),
   S(p2,B,[`${cap(hero)} took a deep breath and gave back ${t}.`,`${cap(friend)} smiled, because now they knew the truth.`],{item:1}),
   S(p2,B,[`And that is why ${p2} still shines today.`,`Since that day, ${w} has never been the same. Follow for part two.`])]};
}
function chunks(t){const o=[];while(t.length>110){let c=-1;for(const m of t.slice(0,110).matchAll(/[.!?।,] /g))c=m.index+1;if(c<40)c=t.lastIndexOf(' ',110);if(c<1)c=110;o.push(t.slice(0,c).trim());t=t.slice(c).trim()}if(t)o.push(t);return o}
function fromScript(text){
  const cs=lines('chars','Someone'),ps=lines('places','a far place'),scenes=[];let place=ps[0],who=[cs[0]];
  for(const raw of text.split('\n')){
    const l=raw.trim();if(!l)continue;
    let m=l.match(/^\[(.+)\]$/);if(m){place=m[1];continue}
    m=l.match(/^([^:]{1,24}):\s*(.+)$/);
    const name=m?m[1].trim():null,body=m?m[2]:l;
    const found=cs.filter(c=>body.includes(c));
    who=name?[name,...found.filter(c=>c!==name)].slice(0,2):found.length?found.slice(0,2):who;
    place=ps.find(p=>body.toLowerCase().includes(p.toLowerCase()))||place;
    for(const c of chunks(body))scenes.push({place,who,text:name?name+': '+c:c,say:c,dark:/night|dark|रात|अंधेरा/i.test(c)});
  }
  return{title:$('world').value.trim()||'My World',scenes};
}
const waiting={};let uid=0;
window.onSpeech=(id,b64)=>{const f=waiting[id];if(f){delete waiting[id];f(b64)}};
async function voice(text){
  if(!APP)return null;
  const id='u'+(++uid);
  const b64=await new Promise(res=>{waiting[id]=res;setTimeout(()=>window.onSpeech(id,null),30000);APP.speak(id,text,/[\u0900-\u097F]/.test(text)?'hi':'en')});
  if(!b64)return null;
  try{return await audio.decodeAudioData(Uint8Array.from(atob(b64),c=>c.charCodeAt(0)).buffer)}catch(e){return null}
}
async function prepare(st){
  for(const sc of st.scenes){
    if(stopFlag)return[];
    const say=sc.say||sc.text;sc.buf=await voice(say);
    sc.dur=Math.max(2.5,sc.buf?sc.buf.duration+.6:say.split(/\s+/).length/2.3+1);
  }
  const total=st.scenes.reduce((a,x)=>a+x.dur,0),k=Math.ceil(total/(MAX-2)),parts=[[]];let done=0,sum=0;
  for(const sc of st.scenes){
    const cur=parts[parts.length-1];
    if(cur.length&&(sum+sc.dur>MAX||(parts.length<k&&done+sc.dur/2>total*parts.length/k))){parts.push([]);sum=0}
    parts[parts.length-1].push(sc);sum+=sc.dur;done+=sc.dur;
  }
  return parts.map((scenes,i)=>{
    const len=scenes.reduce((a,x)=>a+x.dur,0),pad=Math.max(0,MIN+.2-len)/scenes.length;let at=0;
    for(const sc of scenes){sc.dur+=pad;sc.start=at;at+=sc.dur}
    return{title:st.title+(parts.length>1?' Part '+(i+1):''),scenes,dur:at};
  });
}
function character(name,x,y,t,s){
  const r=rng(hash(name)),hue=r()*360,shape=Math.floor(r()*3),bob=Math.sin(t*4+hue)*10*s;
  g.save();g.translate(x,y+bob);g.scale(s,s);
  g.fillStyle=`hsl(${hue},70%,60%)`;g.beginPath();
  if(shape==0)g.arc(0,0,90,0,7);else if(shape==1)g.roundRect(-75,-95,150,190,50);else{g.moveTo(0,-115);g.lineTo(100,85);g.lineTo(-100,85);g.closePath()}
  g.fill();
  const blink=(t+r()*3)%3<.12?.1:1;
  for(const e of[-30,30]){g.fillStyle='#fff';g.beginPath();g.ellipse(e,-10,20,22*blink,0,0,7);g.fill();g.fillStyle='#111';g.beginPath();g.ellipse(e+4,-8,9,10*blink,0,0,7);g.fill()}
  g.strokeStyle='#111';g.lineWidth=7;g.beginPath();g.arc(0,30,22,.3,2.8);g.stroke();
  g.fillStyle='#fff';g.font='bold 30px system-ui';g.textAlign='center';g.fillText(name,0,150);
  g.restore();
}
function wrap(text,max){const out=[];let l='';for(const w of text.split(' ')){const n=l?l+' '+w:w;if(g.measureText(n).width>max&&l){out.push(l);l=w}else l=n}out.push(l);return out}
function draw(st,t){
  const sc=st.scenes.findLast(x=>x.start<=t)||st.scenes[0],lt=t-sc.start,r=rng(hash(sc.place)),hue=r()*360;
  const sky=g.createLinearGradient(0,0,0,H);
  sky.addColorStop(0,`hsl(${hue},60%,${sc.dark?8:35}%)`);sky.addColorStop(1,`hsl(${(hue+60)%360},70%,${sc.dark?22:70}%)`);
  g.fillStyle=sky;g.fillRect(0,0,W,H);
  g.fillStyle=sc.dark?'#eef':'#ffe9a8';g.beginPath();g.arc(120+r()*480,230+r()*100,60,0,7);g.fill();
  g.fillStyle='#fff';for(let k=0;k<40;k++){const x=(r()*W+t*(5+r()*20))%W,y=r()*800;g.globalAlpha=.3+.3*Math.sin(t*3+k);g.fillRect(x,y,5,5)}g.globalAlpha=1;
  for(let layer=0;layer<3;layer++){
    g.fillStyle=`hsl(${(hue+120+layer*20)%360},40%,${(sc.dark?22:45)-layer*9}%)`;g.beginPath();g.moveTo(0,H);
    let base=680+layer*110;for(let x=0;x<=W+360;x+=120)g.lineTo(x-lt*(layer+1)*6,base-r()*(220-layer*60));
    g.lineTo(W,H);g.fill();
  }
  const enter=Math.min(1,lt/.8);
  if(sc.who.length==1)character(sc.who[0],-150+510*enter,780,t,1.3);
  else{character(sc.who[0],210,800,t,1.1);character(sc.who[1],W+150-(W+150-510)*enter,800,t,1.1)}
  if(sc.item){const gl=g.createRadialGradient(360,540,5,360,540,110+20*Math.sin(t*5));gl.addColorStop(0,'#fffbe0');gl.addColorStop(1,'rgba(255,220,80,0)');g.fillStyle=gl;g.fillRect(200,380,320,320)}
  g.textAlign='center';g.font='bold 34px system-ui';g.fillStyle='rgba(0,0,0,.45)';g.fillRect(0,60,W,80);g.fillStyle='#ffd766';g.fillText(st.title,W/2,113,W-40);
  g.font='bold 46px system-ui';const ls=wrap(sc.text,620),top=1160-ls.length*30;
  g.fillStyle='rgba(0,0,0,.6)';g.beginPath();g.roundRect(30,top-60,660,ls.length*60+36,24);g.fill();
  g.fillStyle='#fff';ls.forEach((l,k)=>g.fillText(l,W/2,top+k*60));
  const fade=Math.max(0,1-lt/.3);if(fade){g.fillStyle=`rgba(0,0,0,${fade})`;g.fillRect(0,0,W,H)}
}
function music(dest,r,now,dur,level){
  const root=pick(r,[196,220,262,294]),scale=[0,2,4,7,9,12,14],nodes=[];
  const out=n=>{n.connect(dest);n.connect(audio.destination)};
  for(let k=0;k<Math.floor(dur*2);k++){
    const o=audio.createOscillator(),v=audio.createGain(),at=now+k*.5;
    o.type='triangle';o.frequency.value=root*2**(pick(r,scale)/12);
    v.gain.setValueAtTime(0,at);v.gain.linearRampToValueAtTime(level,at+.02);v.gain.exponentialRampToValueAtTime(.001,at+.48);
    o.connect(v);out(v);o.start(at);o.stop(at+.5);nodes.push(o);
  }
  return{nodes,out};
}
async function make(st,seed){
  const r=rng(seed),dest=audio.createMediaStreamDestination();
  draw(st,0);
  const stream=new MediaStream([...cv.captureStream(30).getVideoTracks(),...dest.stream.getAudioTracks()]);
  const type=['video/mp4;codecs=avc1.42E01F,mp4a.40.2','video/webm;codecs=vp8,opus','video/webm','video/mp4'].find(m=>MediaRecorder.isTypeSupported(m));
  const rec=new MediaRecorder(stream,{mimeType:type,videoBitsPerSecond:4e6}),data=[];
  rec.ondataavailable=e=>data.push(e.data);
  const done=new Promise(res=>rec.onstop=res);
  rec.start(1000);
  const now=audio.currentTime+.1,{nodes,out}=music(dest,r,now,st.dur,st.scenes.some(x=>x.buf)?.04:.15);
  for(const sc of st.scenes)if(sc.buf){const n=audio.createBufferSource();n.buffer=sc.buf;out(n);n.start(now+sc.start+.2);nodes.push(n)}
  await new Promise(res=>{(function f(){const t=Math.max(0,audio.currentTime-now);if(t>=st.dur||stopFlag)return res();draw(st,t);requestAnimationFrame(f)})()});
  rec.stop();nodes.forEach(n=>{try{n.stop()}catch(e){}});await done;stream.getTracks().forEach(x=>x.stop());
  return{blob:new Blob(data,{type:type.split(';')[0]}),ext:type.includes('mp4')?'mp4':'webm',title:st.title};
}
async function saveInApp(blob,name){
  if(!APP.beginSave(name,blob.type))return false;
  for(let i=0;i<blob.size;i+=393216){
    const url=await new Promise(res=>{const f=new FileReader();f.onload=()=>res(f.result);f.readAsDataURL(blob.slice(i,i+393216))});
    if(!APP.writeChunk(url.slice(url.indexOf(',')+1))){APP.endSave();return false}
  }
  return APP.endSave();
}
$('file').onchange=async e=>{const f=e.target.files[0];if(f)$('script').value=await f.text()};
$('go').onclick=async()=>{
  if(!window.MediaRecorder||!cv.captureStream){$('status').textContent='This browser cannot record. Open the file in Chrome.';return}
  audio=audio||new AudioContext();await audio.resume();
  stopFlag=false;$('go').disabled=true;$('stop').disabled=false;
  const script=$('script').value.trim(),n=script?1:Math.max(1,parseInt($('count').value)||1);let made=0,failed=0,silent=false;
  for(let i=0;i<n&&!stopFlag;i++){
    $('status').textContent='Preparing the voice and scenes...';
    const seed=crypto.getRandomValues(new Uint32Array(1))[0],st=script?fromScript(script):story(rng(seed));
    if(!st.scenes.length){$('status').textContent='The script has no lines to show.';break}
    for(const part of await prepare(st)){
      if(stopFlag)break;
      if(APP&&part.scenes.some(x=>!x.buf))silent=true;
      $('status').textContent=`Recording ${part.title} (${Math.round(part.dur)} seconds). Keep this screen open.`;
      const v=await make(part,seed);
      if(stopFlag)break;
      const file=v.title.replace(/[^\p{L}\p{M}\p{N} ]/gu,'').slice(0,60)+' '+Date.now()+'.'+v.ext;
      if(APP){if(await saveInApp(v.blob,file))made++;else failed++}
      else{const a=document.createElement('a');a.href=URL.createObjectURL(v.blob);a.download=file;a.textContent='Save: '+v.title;$('list').prepend(a);made++}
    }
  }
  if(made||failed)$('status').textContent=(APP?`${made} video(s) saved in Movies/MyWorld.`:`${made} video(s) ready below. Tap each one to save it.`)+(failed?` ${failed} could not be saved.`:'')+(silent?' Some lines have no voice. Check Text-to-speech in your phone settings.':'');
  $('go').disabled=false;$('stop').disabled=true;
};
$('stop').onclick=()=>stopFlag=true;
document.addEventListener('visibilitychange',()=>{if(document.hidden&&$('go').disabled){stopFlag=true;$('status').textContent='Stopped because the screen was left.'}});
for(const id of['world','chars','places','things','script']){try{const v=localStorage.getItem('mw_'+id);if(v)$(id).value=v}catch(e){}$(id).oninput=()=>{try{localStorage.setItem('mw_'+id,$(id).value)}catch(e){}}}
{const s0=story(rng(7));s0.scenes[0].start=0;draw({title:s0.title,scenes:[s0.scenes[0]]},2)}
</script></body></html>

===== FILE: .github/workflows/build.yml =====

name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - run: unzip -o MyWorldApp.zip -d src && gradle -p src assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: MyWorld-APK
          path: src/app/build/outputs/apk/debug/app-debug.apk


