
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Smart Batch QR Scanner</title>

<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
*{box-sizing:border-box}
body{margin:0;padding:12px;background:#edf2f7;font-family:Arial;color:#222}
.container{max-width:850px;margin:auto;background:white;padding:16px;border-radius:12px}
h2{text-align:center;color:#075da9}
h3{color:#075da9}
.section{padding:14px;border:1px solid #ddd;border-radius:10px;margin:14px 0}
input,textarea,select{width:100%;padding:12px;margin:8px 0;border:1px solid #ccc;border-radius:7px;font-size:15px}
button{padding:12px;margin:5px 2px;border:0;border-radius:7px;background:#0875ce;color:white;font-weight:bold}
.green{background:#168647}
.red{background:#d33}
.gray{background:#555}
#status{padding:12px;background:#eef6ff;border-radius:8px;white-space:pre-wrap;line-height:1.6;overflow-wrap:anywhere}
#previewBox{position:relative;width:100%;overflow:hidden;background:#222;border-radius:8px}
#preview{display:block;width:100%;height:auto;max-height:65vh;object-fit:contain}
#selectLayer{position:absolute;inset:0;width:100%;height:100%;touch-action:none}
#video{width:100%;display:none;border-radius:8px}
#output{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.qr-card{text-align:center;padding:12px;border:1px solid #ddd;border-radius:10px;overflow-wrap:anywhere}
.qr-card canvas,.qr-card img{max-width:100%;height:auto}
.small{font-size:12px;color:#666;line-height:1.6}
#orientation{font-weight:bold;color:#168647}
</style>
</head>

<body>
<div class="container">

<h2>Smart Batch Scanner & QR Generator</h2>
<p style="text-align:center">Automatic Rotation + OCR + QR Generator</p>

<div class="section">
<h3>1. Upload Photo / PDF</h3>
<input type="file" id="files" accept="image/*,.pdf" multiple>
<button class="green" onclick="loadSelected()">UPLOAD & AUTO STRAIGHTEN</button>
<p class="small">एक या कई फोटो और PDF अपलोड कर सकते हैं।</p>
</div>

<div class="section">
<h3>2. Camera Scanner</h3>
<button onclick="startCamera()">OPEN CAMERA</button>
<video id="video" autoplay playsinline></video>
<div id="cameraButtons" style="display:none">
<button onclick="capturePhoto()">CAPTURE PHOTO</button>
<button class="red" onclick="stopCamera()">CLOSE CAMERA</button>
</div>
</div>

<div class="section">
<h3>3. Automatic Photo Straightening</h3>
<div id="orientation">अभी फोटो अपलोड नहीं हुई है।</div>
<div id="previewBox">
<img id="preview" alt="Straightened photo" style="display:none">
<canvas id="selectLayer"></canvas>
</div>
<button class="gray" onclick="manualRotate(-90)">ROTATE LEFT</button>
<button class="gray" onclick="manualRotate(90)">ROTATE RIGHT</button>
<p class="small">ऑटो रोटेशन के बाद भी जरूरत हो तो मैनुअल रोटेशन कर सकते हैं।</p>
</div>

<div class="section">
<h3>4. Select Area / हिस्सा चुनें</h3>
<p class="small">फोटो में जिस शब्द या नंबर का QR बनाना है, उसके चारों तरफ बॉक्स बनाएँ।</p>
<button class="green" onclick="scanSelected()">SCAN SELECTED AREA</button>
<button class="gray" onclick="resetSelection()">RESET SELECTION</button>
</div>

<div class="section">
<h3>5. Full Photo OCR</h3>
<button onclick="scanFullImage()">SCAN FULL PHOTO</button>
<div id="status">कृपया फोटो अपलोड करें।</div>
</div>

<div class="section">
<h3>6. Detected Word / Batch Number</h3>
<textarea id="resultText" rows="7" placeholder="यहाँ पहचाना गया टेक्स्ट दिखाई देगा..."></textarea>
<button class="green" onclick="generateQR()">GENERATE QR CODE</button>
</div>

<div class="section">
<h3>7. QR Settings</h3>
<label>QR Method</label>
<select id="mode">
<option value="both">Both - Separate + Combined</option>
<option value="separate">Separate QR</option>
<option value="combined">Combined QR</option>
</select>

<label>Combined QR Separator</label>
<select id="separator">
<option value="newline">New Line</option>
<option value="slash">Slash /</option>
<option value="comma">Comma</option>
</select>

<label>QR Size</label>
<select id="size">
<option value="200">200 x 200</option>
<option value="300" selected>300 x 300</option>
<option value="400">400 x 400</option>
</select>
</div>

<div class="section">
<h3>8. Generated QR Codes</h3>
<div id="output"></div>
<button class="green" onclick="downloadPNG()">DOWNLOAD PNG</button>
<button class="gray" onclick="downloadPDF()">DOWNLOAD PDF</button>
</div>

</div>

<script>
pdfjsLib.GlobalWorkerOptions.workerSrc =
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

const $=id=>document.getElementById(id);

let imageCanvas=null;
let worker=null;
let cameraStream=null;
let selection=null;
let start=null;
let qrList=[];
let busy=false;

// ---------------------------------
// OCR WORKER
// ---------------------------------

async function getWorker(){
 if(!worker){
  worker=await Tesseract.createWorker('eng');
 }
 return worker;
}

function setStatus(s){
 $('status').textContent=s;
}

// ---------------------------------
// IMAGE ROTATION
// ---------------------------------

function rotateCanvas(source,angle){

 const canvas=document.createElement('canvas');

 if(angle===90 || angle===270){
  canvas.width=source.height;
  canvas.height=source.width;
 }else{
  canvas.width=source.width;
  canvas.height=source.height;
 }

 const ctx=canvas.getContext('2d');

 ctx.translate(canvas.width/2,canvas.height/2);
 ctx.rotate(angle*Math.PI/180);

 ctx.drawImage(
  source,
  -source.width/2,
  -source.height/2
 );

 return canvas;
}

// ---------------------------------
// IMAGE ORIENTATION DETECTION
// ---------------------------------

async function autoStraighten(source){

 const ocr=await getWorker();

 const angles=[0,90,180,270];

 let best=null;

 for(let i=0;i<angles.length;i++){

  const angle=angles[i];

  setStatus(
   'फोटो की दिशा जाँची जा रही है...\n'+
   'Testing: '+angle+'° ('+(i+1)+'/4)'
  );

  const rotated=rotateCanvas(source,angle);

  const result=await ocr.recognize(rotated);

  const text=(result.data.text||'').trim();

  const confidence=Number(result.data.confidence)||0;

  const words=Array.isArray(result.data.words)
   ?result.data.words.filter(w=>w.text&&w.text.trim()).length:0;

  // Batch heading और readable text को अधिक महत्व
  const headerMatches=(text.match(
   /\bBATCH\b|\bBATCH\s*NO\b|\bBATCH\s*NUMBER\b/gi
  )||[]).length;

  const score=confidence+
   Math.min(words,100)*0.35+
   headerMatches*35;

  if(!best || score>best.score){
   best={
    canvas:rotated,
    angle:angle,
    score:score,
    confidence:confidence
   };
  }
 }

 return best;
}

// ---------------------------------
// DISPLAY CORRECTED PHOTO
// ---------------------------------

function displayImage(canvas){

 imageCanvas=canvas;

 $('preview').src=canvas.toDataURL('image/jpeg',0.95);
 $('preview').style.display='block';

 $('preview').onload=()=>{
  resizeLayer();
  resetSelection();
 };
}

async function processImage(source){

 $('orientation').textContent='फोटो की दिशा जाँची जा रही है...';

 const best=await autoStraighten(source);

 displayImage(best.canvas);

 $('orientation').textContent=
  'फोटो सीधी कर दी गई: '+best.angle+'° | OCR Confidence: '+
  best.confidence.toFixed(1)+'%';

 setStatus(
  'फोटो की दिशा जाँच पूरी हुई।\n'+
  'सही दिशा: '+best.angle+'°\n'+
  'अब Batch Number वाला हिस्सा चुनें।'
 );
}

// ---------------------------------
// UPLOAD IMAGE / PDF
// ---------------------------------

async function loadSelected(){

 if(busy)return;

 const files=Array.from($('files').files);

 if(!files.length){
  alert('पहले फोटो या PDF चुनें।');
  return;
 }

 busy=true;

 try{

  const file=files[0];

  let source;

  if(file.type==='application/pdf' ||
     file.name.toLowerCase().endsWith('.pdf')){

   const pdf=await pdfjsLib.getDocument({
    data:await file.arrayBuffer()
   }).promise;

   const page=await pdf.getPage(1);

   const viewport=page.getViewport({scale:2});

   source=document.createElement('canvas');
   source.width=viewport.width;
   source.height=viewport.height;

   await page.render({
    canvasContext:source.getContext('2d'),
    viewport:viewport
   }).promise;

  }else{

   const bitmap=await createImageBitmap(file);

   source=document.createElement('canvas');

   const scale=Math.min(
    2.5,2600/Math.max(bitmap.width,bitmap.height)
   );

   source.width=Math.round(bitmap.width*scale);
   source.height=Math.round(bitmap.height*scale);

   source.getContext('2d').drawImage(
    bitmap,0,0,source.width,source.height
   );

   bitmap.close();
  }

  await processImage(source);

 }catch(e){
  setStatus('Upload Error: '+e.message);
 }finally{
  busy=false;
 }
}

// ---------------------------------
// MANUAL ROTATION
// ---------------------------------

function manualRotate(angle){

 if(!imageCanvas){
  alert('पहले फोटो अपलोड करें।');
  return;
 }

 const rotated=rotateCanvas(imageCanvas,angle);

 displayImage(rotated);

 $('orientation').textContent=
  'मैनुअल रोटेशन: '+angle+'°';
}

// ---------------------------------
// AREA SELECTION
// ---------------------------------

function resizeLayer(){

 const img=$('preview');
 const layer=$('selectLayer');

 layer.width=img.clientWidth;
 layer.height=img.clientHeight;

 drawSelection();
}

function getPoint(e){

 const r=$('selectLayer').getBoundingClientRect();

 return{
  x:e.clientX-r.left,
  y:e.clientY-r.top
 };
}

$('selectLayer').addEventListener('pointerdown',e=>{

 if(!imageCanvas)return;

 e.preventDefault();

 $('selectLayer').setPointerCapture(e.pointerId);

 start=getPoint(e);
 selection=null;
 drawSelection();
});

$('selectLayer').addEventListener('pointermove',e=>{

 if(!start)return;

 const p=getPoint(e);

 selection={
  x:Math.min(start.x,p.x),
  y:Math.min(start.y,p.y),
  w:Math.abs(start.x-p.x),
  h:Math.abs(start.y-p.y)
 };

 drawSelection();
});

$('selectLayer').addEventListener('pointerup',()=>{
 start=null;
});

$('selectLayer').addEventListener('pointercancel',()=>{
 start=null;
});

function drawSelection(){

 const layer=$('selectLayer');
 const ctx=layer.getContext('2d');

 ctx.clearRect(0,0,layer.width,layer.height);

 if(!selection)return;

 ctx.fillStyle='rgba(0,130,255,.15)';
 ctx.fillRect(
  selection.x,selection.y,
  selection.w,selection.h
 );

 ctx.strokeStyle='#00e676';
 ctx.lineWidth=3;

 ctx.strokeRect(
  selection.x,selection.y,
  selection.w,selection.h
 );
}

function resetSelection(){
 selection=null;
 drawSelection();
}

function cropSelected(){

 if(!imageCanvas || !selection){
  throw new Error('पहले फोटो में एरिया Select करें।');
 }

 const img=$('preview');

 const scaleX=imageCanvas.width/img.clientWidth;
 const scaleY=imageCanvas.height/img.clientHeight;

 const sx=Math.max(0,Math.round(selection.x*scaleX));
 const sy=Math.max(0,Math.round(selection.y*scaleY));

 const sw=Math.min(
  imageCanvas.width-sx,
  Math.round(selection.w*scaleX)
 );

 const sh=Math.min(
  imageCanvas.height-sy,
  Math.round(selection.h*scaleY)
 );

 if(sw<5 || sh<5){
  throw new Error('कृपया बड़ा एरिया Select करें।');
 }

 const canvas=document.createElement('canvas');

 canvas.width=sw*2;
 canvas.height=sh*2;

 canvas.getContext('2d').drawImage(
  imageCanvas,sx,sy,sw,sh,
  0,0,canvas.width,canvas.height
 );

 return canvas;
}

// ---------------------------------
// SELECTED AREA SCAN
// ---------------------------------

async function scanSelected(){

 if(busy)return;

 busy=true;

 try{

  setStatus('Selected Area OCR चल रहा है...');

  const crop=cropSelected();

  const ocr=await getWorker();

  const result=await ocr.recognize(crop);

  const text=(result.data.text||'').trim();

  $('resultText').value=text;

  setStatus(
   text?
   'Selected Area Scan पूरा हुआ। टेक्स्ट जाँचकर QR बनाएँ।':
   'टेक्स्ट नहीं मिला। साफ और बड़ा हिस्सा चुनें।'
  );

 }catch(e){
  setStatus('Scan Error: '+e.message);
 }finally{
  busy=false;
 }
}

// ---------------------------------
// FULL PHOTO SCAN
// ---------------------------------

async function scanFullImage(){

 if(!imageCanvas){
  alert('पहले फोटो अपलोड करें।');
  return;
 }

 if(busy)return;

 busy=true;

 try{

  setStatus('पूरी सीधी फोटो स्कैन हो रही है...');

  const ocr=await getWorker();

  const result=await ocr.recognize(imageCanvas);

  $('resultText').value=(result.data.text||'').trim();

  setStatus('Full Photo OCR पूरा हुआ। नंबर जाँचें।');

 }catch(e){
  setStatus('Scan Error: '+e.message);
 }finally{
  busy=false;
 }
}

// ---------------------------------
// CAMERA
// ---------------------------------

async function startCamera(){

 try{

  cameraStream=await navigator.mediaDevices.getUserMedia({
   video:{facingMode:{ideal:'environment'}},
   audio:false
  });

  $('video').srcObject=cameraStream;
  $('video').style.display='block';
  $('cameraButtons').style.display='block';

 }catch(e){
  alert('कैमरा अनुमति दें और HTTPS पर वेबसाइट खोलें।');
 }
}

function stopCamera(){

 if(cameraStream){
  cameraStream.getTracks().forEach(t=>t.stop());
 }

 cameraStream=null;
 $('video').style.display='none';
 $('cameraButtons').style.display='none';
}

async function capturePhoto(){

 const video=$('video');

 if(!video.videoWidth){
  alert('कैमरा तैयार नहीं है।');
  return;
 }

 const canvas=document.createElement('canvas');

 canvas.width=video.videoWidth;
 canvas.height=video.videoHeight;

 canvas.getContext('2d').drawImage(video,0,0);

 stopCamera();

 await processImage(canvas);
}

// ---------------------------------
// QR GENERATION
// ---------------------------------

function generateQR(){

 const text=$('resultText').value.trim();

 if(!text){
  alert('पहले कोई शब्द या नंबर स्कैन करें।');
  return;
 }

 const values=text.split(/\r?\n/)
  .map(v=>v.trim())
  .filter(Boolean);

 const mode=$('mode').value;
 const size=Number($('size').value);

 let separator='\n';

 if($('separator').value==='slash')separator='/';
 if($('separator').value==='comma')separator=',';

 const jobs=[];

 if(mode==='separate'||mode==='both'){
  values.forEach((v,i)=>{
   jobs.push({
    title:'QR '+(i+1)+': '+v,
    value:v
   });
  });
 }

 if(mode==='combined'||mode==='both'){
  jobs.push({
   title:'Combined QR Code',
   value:values.join(separator)
  });
 }

 $('output').innerHTML='';
 qrList=[];

 jobs.forEach((job,i)=>{

  const card=document.createElement('div');
  card.className='qr-card';

  const title=document.createElement('p');
  title.textContent=job.title;

  const qr=document.createElement('div');

  card.append(title,qr);
  $('output').appendChild(card);

  new QRCode(qr,{
   text:job.value,
   width:size,
   height:size,
   correctLevel:QRCode.CorrectLevel.L
  });

  qrList.push({
   title:job.title,
   value:job.value,
   element:qr
  });
 });

 setStatus('QR Codes तैयार हो गए। कुल QR: '+jobs.length);
}

// ---------------------------------
// DOWNLOAD
// ---------------------------------

async function getQRCanvas(item){

 await new Promise(r=>setTimeout(r,150));

 const canvas=item.element.querySelector('canvas');

 if(canvas)return canvas;

 const img=item.element.querySelector('img');

 if(!img)throw new Error('QR नहीं मिला।');

 const c=document.createElement('canvas');

 c.width=img.naturalWidth;
 c.height=img.naturalHeight;

 c.getContext('2d').drawImage(img,0,0);

 return c;
}

async function downloadPNG(){

 if(!qrList.length){
  alert('पहले QR बनाएँ।');
  return;
 }

 for(let i=0;i<qrList.length;i++){

  const canvas=await getQRCanvas(qrList[i]);

  const a=document.createElement('a');

  a.href=canvas.toDataURL('image/png');
  a.download='Batch_QR_'+(i+1)+'.png';
  a.click();

  await new Promise(r=>setTimeout(r,300));
 }
}

async function downloadPDF(){

 if(!qrList.length){
  alert('पहले QR बनाएँ।');
  return;
 }

 try{

  const {jsPDF}=window.jspdf;
  const pdf=new jsPDF();

  for(let i=0;i<qrList.length;i++){

   if(i>0)pdf.addPage();

   const canvas=await getQRCanvas(qrList[i]);

   pdf.setFontSize(16);
   pdf.text('Batch QR Generator',105,20,{align:'center'});

   pdf.setFontSize(11);
   pdf.text(qrList[i].title,105,35,{align:'center'});

   pdf.addImage(
    canvas.toDataURL('image/png'),
    'PNG',55,45,100,100
   );

   const lines=pdf.splitTextToSize(
    qrList[i].value,170
   );

   pdf.text(lines,20,160);
  }

  pdf.save('Batch_QR.pdf');

 }catch(e){
  alert('PDF Error: '+e.message);
 }
}

window.addEventListener('resize',()=>{
 if(imageCanvas && $('preview').style.display!=='none'){
  resizeLayer();
 }
});

</script>
</body>
</html>
