#Raju#
<JSL&CSLl>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Advanced Batch Scanner & QR Generator</title>

<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
*{box-sizing:border-box}
body{
 margin:0;padding:14px;background:#edf2f7;
 font-family:Arial,sans-serif;color:#182438
}
.container{
 max-width:850px;margin:auto;background:white;
 padding:18px;border-radius:14px;
 box-shadow:0 3px 15px #0001
}
h1{text-align:center;color:#075da9;font-size:24px}
h3{color:#075da9;margin-top:0}
.subtitle{text-align:center;color:#666}
.section{
 padding:15px;border:1px solid #ddd;
 border-radius:10px;margin:15px 0
}
input,select,textarea{
 width:100%;padding:12px;margin:8px 0;
 border:1px solid #ccc;border-radius:7px;
 font-size:15px
}
button{
 padding:12px 15px;margin:5px 2px;
 border:0;border-radius:7px;
 background:#0875ce;color:white;
 font-weight:bold;cursor:pointer
}
button:disabled{opacity:.5}
.green{background:#168647}
.red{background:#d33}
.gray{background:#555}
#status{
 padding:12px;background:#eef6ff;
 border-radius:8px;white-space:pre-wrap;
 line-height:1.6;overflow-wrap:anywhere
}
.progress{
 background:#ddd;border-radius:10px;
 height:10px;overflow:hidden;margin-top:10px
}
#bar{height:100%;width:0;background:#168647}
#video{
 display:none;width:100%;max-height:350px;
 background:#111;border-radius:8px
}
#output{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
 gap:12px;margin-top:12px
}
.qr-card{
 padding:12px;border:1px solid #ddd;
 border-radius:10px;text-align:center;
 overflow-wrap:anywhere
}
.qr-card canvas,.qr-card img{
 max-width:100%;height:auto;margin:auto
}
.small{font-size:12px;color:#666;line-height:1.6}
</style>
</head>

<body>
<div class="container">

<h1>Batch Scanner & QR Generator</h1>
<p class="subtitle">Automatic Batch Number Detection System</p>

<div class="section">
<h3>1. Upload Documents / Photos</h3>

<input type="file" id="files" accept="image/*,.pdf" multiple>

<button onclick="scanFiles()" id="scanBtn">
SCAN DOCUMENTS
</button>

<p class="small">
एक साथ कई फोटो और PDF अपलोड कर सकते हैं।
</p>
</div>

<div class="section">
<h3>2. Mobile Camera Scanner</h3>

<button class="green" onclick="startCamera()">
OPEN CAMERA
</button>

<video id="video" autoplay playsinline></video>

<canvas id="camCanvas" hidden></canvas>

<div id="camControls" style="display:none">
<button onclick="capturePhoto()">CAPTURE PHOTO</button>
<button class="red" onclick="stopCamera()">CLOSE CAMERA</button>
</div>
</div>

<div class="section">
<h3>3. Scanning Status</h3>

<div id="status">कृपया फोटो या PDF अपलोड करें।</div>

<div class="progress">
<div id="bar"></div>
</div>
</div>

<div class="section">
<h3>4. Detected Batch Numbers</h3>

<p class="small">
यहाँ पहचाने गए Batch Numbers दिखाई देंगे।
QR बनाने से पहले नंबर जाँच लें।
गलत नंबर को आप खुद सुधार सकते हैं।
हर लाइन में एक Batch Number रखें।
</p>

<textarea id="numbers" rows="10"
placeholder="Detected Batch Numbers..."></textarea>

<button class="green" onclick="generateQR()">
GENERATE QR CODE
</button>

<button class="red" onclick="clearAll()">
CLEAR ALL
</button>
</div>

<div class="section">
<h3>5. QR Code Settings</h3>

<label>QR Generation Method</label>

<select id="mode">
<option value="both">Both - Separate + Combined</option>
<option value="separate">Separate QR Codes</option>
<option value="combined">Combined QR Code</option>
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
<h3>6. Generated QR Codes</h3>

<div id="output"></div>

<button class="green" onclick="downloadPNG()">
DOWNLOAD PNG
</button>

<button class="gray" onclick="downloadPDF()">
DOWNLOAD PDF
</button>
</div>

</div>

<script>

// PDF SETTINGS
pdfjsLib.GlobalWorkerOptions.workerSrc =
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

let cameraStream=null;
let ocrWorker=null;
let qrList=[];
let busy=false;

const $=id=>document.getElementById(id);

function setStatus(message){
 $('status').textContent=message;
}

function setProgress(value){
 $('bar').style.width=value+'%';
}

// --------------------------------
// CLEAN BATCH NUMBER
// --------------------------------

function cleanBatch(value){
 return (value||'')
 .toUpperCase()
 .replace(/[^A-Z0-9-]/g,'')
 .trim();
}

function validBatch(value){
 if(!/^[A-Z0-9][A-Z0-9-]{7,19}$/.test(value)){
  return false;
 }

 const unwanted=[
  'BATCHNUMBER','BATCHNO',
  'HEATNUMBER','HEATNO',
  'SECTION','GRADE',
  'MATERIAL','QUANTITY',
  'PRODUCT','SERIALNUMBER'
 ];

 return !unwanted.includes(value);
}

function isBatchHeader(text){
 const t=text.toUpperCase()
 .replace(/[^A-Z0-9 ]/g,' ');

 return /\bBATCH\b|\bBATCHNO\b|\bBATCHNUMBER\b/.test(
  t.replace(/\s+/g,' ')
 );
}

// --------------------------------
// OCR WORDS TO ROWS
// --------------------------------

function getLines(data){

 const words=Array.isArray(data.words)?data.words:[];
 const rows=[];

 for(const word of words){

  if(!word || !word.text)continue;

  const box=word.bbox||{};

  const x0=Number(box.x0)||0;
  const y0=Number(box.y0)||0;
  const x1=Number(box.x1)||x0;
  const y1=Number(box.y1)||y0;

  const centerY=(y0+y1)/2;

  let row=rows.find(r=>
   Math.abs(r.y-centerY)<18
  );

  if(!row){
   row={y:centerY,words:[]};
   rows.push(row);
  }

  row.words.push({
   text:word.text.trim(),
   x:x0,
   y:y0,
   w:x1-x0,
   h:y1-y0,
   confidence:Number(word.confidence)||0
  });
 }

 rows.sort((a,b)=>a.y-b.y);

 return rows.map(row=>{

  row.words.sort((a,b)=>a.x-b.x);

  row.text=row.words
  .map(w=>w.text)
  .join(' ');

  return row;
 });
}

// --------------------------------
// FIND STICKER BATCH NUMBER
// --------------------------------

function extractSticker(lines){

 const result=[];

 for(let i=0;i<lines.length;i++){

  if(!isBatchHeader(lines[i].text))continue;

  // पहले उसी लाइन में Batch Number खोजें
  const text=lines[i].text;

  const remaining=text.replace(
   /BATCH\s*(NUMBER|NO\.?)?/i,' '
  );

  const same=remaining.match(
   /[A-Z0-9][A-Z0-9-]{7,19}/gi
  )||[];

  for(const token of same){
   const value=cleanBatch(token);
   if(validBatch(value))result.push(value);
  }

  if(result.length)continue;

  // अगली लाइन में Batch Number खोजें
  for(let j=i+1;j<Math.min(i+3,lines.length);j++){

   const tokens=lines[j].words
    .map(w=>cleanBatch(w.text))
    .filter(validBatch);

   if(tokens.length){
    result.push(...tokens);
    break;
   }

   const matches=lines[j].text.match(
    /[A-Z0-9][A-Z0-9-]{7,19}/gi
   )||[];

   const valid=matches.map(cleanBatch).filter(validBatch);

   if(valid.length){
    result.push(...valid);
    break;
   }
  }
 }

 return result;
}

// --------------------------------
// FIND TABLE BATCH COLUMN
// --------------------------------

function extractTable(lines){

 const result=[];

 for(let i=0;i<lines.length;i++){

  const header=lines[i];

  if(!isBatchHeader(header.text))continue;

  const batchWord=header.words.find(w=>
   /BATCH/i.test(w.text)
  );

  if(!batchWord)continue;

  const center=batchWord.x+batchWord.w/2;

  const leftBoundary=header.words
   .filter(w=>w.x+w.w/2<center)
   .map(w=>w.x+w.w/2);

  const rightBoundary=header.words
   .filter(w=>w.x+w.w/2>center)
   .map(w=>w.x+w.w/2);

  const left=leftBoundary.length?
   (Math.max(...leftBoundary)+center)/2:
   center-100;

  const right=rightBoundary.length?
   (Math.min(...rightBoundary)+center)/2:
   center+110;

  for(let j=i+1;j<lines.length;j++){

   const row=lines[j];

   if(row.y-header.y>1500)break;

   const candidates=row.words.filter(w=>{
    const x=w.x+w.w/2;
    return x>left && x<right;
   });

   const values=candidates
    .map(w=>cleanBatch(w.text))
    .filter(validBatch);

   if(values.length){
    result.push(...values);
   }
  }
 }

 return result;
}

// --------------------------------
// PHOTO ROTATION OCR
// --------------------------------

async function scanImage(originalCanvas){

 const angles=[0,90,180,270];

 let best=null;

 for(const angle of angles){

  const canvas=document.createElement('canvas');
  const ctx=canvas.getContext('2d');

  if(angle===90 || angle===270){
   canvas.width=originalCanvas.height;
   canvas.height=originalCanvas.width;
  }else{
   canvas.width=originalCanvas.width;
   canvas.height=originalCanvas.height;
  }

  ctx.translate(canvas.width/2,canvas.height/2);
  ctx.rotate(angle*Math.PI/180);

  ctx.drawImage(
   originalCanvas,
   -originalCanvas.width/2,
   -originalCanvas.height/2
  );

  const imageData=ctx.getImageData(
   0,0,canvas.width,canvas.height
  );

  const pixels=imageData.data;

  for(let i=0;i<pixels.length;i+=4){

   const gray=
    pixels[i]*0.299+
    pixels[i+1]*0.587+
    pixels[i+2]*0.114;

   const value=Math.max(
    0,Math.min(255,(gray-125)*1.3+128)
   );

   pixels[i]=value;
   pixels[i+1]=value;
   pixels[i+2]=value;
  }

  ctx.putImageData(imageData,0,0);

  const result=await ocrWorker.recognize(canvas);

  const lines=getLines(result.data);

  const headers=lines.filter(
   l=>isBatchHeader(l.text)
  ).length;

  const confidence=Number(result.data.confidence)||0;

  const score=confidence+headers*35;

  if(!best || score>best.score){
   best={
    score:score,
    lines:lines,
    angle:angle
   };
  }
 }

 return best;
}

// --------------------------------
// IMAGE LOADER
// --------------------------------

async function loadImage(file){

 const url=URL.createObjectURL(file);
 const img=new Image();

 try{

  await new Promise((resolve,reject)=>{
   img.onload=resolve;
   img.onerror=()=>reject(
    new Error('फोटो खुल नहीं पाई।')
   );
   img.src=url;
  });

  const scale=Math.min(
   2.5,
   2600/Math.max(img.width,img.height)
  );

  const canvas=document.createElement('canvas');

  canvas.width=Math.round(img.width*scale);
  canvas.height=Math.round(img.height*scale);

  canvas.getContext('2d').drawImage(
   img,0,0,canvas.width,canvas.height
  );

  return canvas;

 }finally{
  URL.revokeObjectURL(url);
 }
}

// --------------------------------
// PDF TO IMAGE
// --------------------------------

async function loadPDF(file){

 const pdf=await pdfjsLib.getDocument({
  data:await file.arrayBuffer()
 }).promise;

 const pages=[];

 for(let i=1;i<=pdf.numPages;i++){

  const page=await pdf.getPage(i);

  const viewport=page.getViewport({scale:2});

  const canvas=document.createElement('canvas');

  canvas.width=viewport.width;
  canvas.height=viewport.height;

  await page.render({
   canvasContext:canvas.getContext('2d'),
   viewport:viewport
  }).promise;

  pages.push(canvas);
 }

 return pages;
}

// --------------------------------
// MAIN SCAN
// --------------------------------

async function scanFiles(){

 if(busy)return;

 const files=Array.from($('files').files);

 if(!files.length){
  alert('कृपया फोटो या PDF अपलोड करें।');
  return;
 }

 busy=true;
 $('scanBtn').disabled=true;

 let allNumbers=[];

 try{

  setProgress(0);
  setStatus('OCR इंजन चालू हो रहा है...');

  ocrWorker=await Tesseract.createWorker('eng');

  const pages=[];

  for(const file of files){

   if(
    file.type==='application/pdf' ||
    file.name.toLowerCase().endsWith('.pdf')
   ){

    const pdfPages=await loadPDF(file);

    pdfPages.forEach((canvas,index)=>{
     pages.push({
      canvas:canvas,
      name:file.name+' - Page '+(index+1)
     });
    });

   }else if(file.type.startsWith('image/')){

    const canvas=await loadImage(file);

    pages.push({
     canvas:canvas,
     name:file.name
    });

   }
  }

  if(!pages.length){
   throw new Error('कोई मान्य फोटो या PDF नहीं मिली।');
  }

  for(let i=0;i<pages.length;i++){

   setStatus(
    'फाइल: '+pages[i].name+
    '\nपेज: '+(i+1)+' / '+pages.length+
    '\nचारों दिशाओं में Batch Number खोजे जा रहे हैं...'
   );

   const best=await scanImage(pages[i].canvas);

   let extracted=extractSticker(best.lines);

   if(!extracted.length){
    extracted=extractTable(best.lines);
   }

   // यदि Batch header नहीं मिला तो मनमाने नंबर नहीं चुनेंगे।
   allNumbers.push(...extracted);

   setProgress(
    Math.round((i+1)/pages.length*100)
   );
  }

  await ocrWorker.terminate();
  ocrWorker=null;

  // क्रम बनाए रखते हुए duplicate हटाना
  allNumbers=allNumbers.filter(
   (v,i,a)=>a.indexOf(v)===i
  );

  $('numbers').value=allNumbers.join('\n');

  if(allNumbers.length){

   setStatus(
    'स्कैन पूरा हुआ।'+
    '\nकुल Batch Numbers: '+allNumbers.length+
    '\nकृपया नंबर मूल फोटो से मिलाकर जाँचें।'
   );

  }else{

   setStatus(
    'स्कैन पूरा हुआ, लेकिन Batch Number नहीं मिला।'+
    '\nफोटो साफ और सीधी करके दोबारा अपलोड करें।'
   );
  }

 }catch(error){

  console.error(error);

  setStatus('Scanning Error: '+error.message);

  if(ocrWorker){
   try{await ocrWorker.terminate()}catch(e){}
   ocrWorker=null;
  }

 }finally{

  busy=false;
  $('scanBtn').disabled=false;
 }
}

// --------------------------------
// CAMERA
// --------------------------------

async function startCamera(){

 try{

  cameraStream=await navigator.mediaDevices.getUserMedia({
   video:{facingMode:{ideal:'environment'}},
   audio:false
  });

  $('video').srcObject=cameraStream;
  $('video').style.display='block';
  $('camControls').style.display='block';

 }catch(error){

  alert(
   'कैमरा चालू नहीं हुआ।'+
   '\nकैमरा Permission दें और HTTPS वेबसाइट खोलें।'
  );
 }
}

function stopCamera(){

 if(cameraStream){
  cameraStream.getTracks().forEach(
   track=>track.stop()
  );
 }

 cameraStream=null;
 $('video').style.display='none';
 $('camControls').style.display='none';
}

function capturePhoto(){

 const video=$('video');
 const canvas=$('camCanvas');

 canvas.width=video.videoWidth;
 canvas.height=video.videoHeight;

 canvas.getContext('2d').drawImage(
  video,0,0
 );

 canvas.toBlob(blob=>{

  if(!blob){
   alert('फोटो नहीं बन पाई।');
   return;
  }

  const file=new File(
   [blob],
   'Camera_Batch_Photo.jpg',
   {type:'image/jpeg'}
  );

  const dt=new DataTransfer();

  Array.from($('files').files).forEach(
   f=>dt.items.add(f)
  );

  dt.items.add(file);

  $('files').files=dt.files;

  stopCamera();

  setStatus(
   'कैमरा फोटो अपलोड हो गई। अब SCAN DOCUMENTS दबाएँ।'
  );

 },'image/jpeg',0.95);
}

// --------------------------------
// QR GENERATOR
// --------------------------------

function generateQR(){

 const numbers=$('numbers').value
 .split(/\r?\n/)
 .map(x=>x.trim())
 .filter(Boolean);

 if(!numbers.length){
  alert('पहले Batch Numbers स्कैन करें।');
  return;
 }

 const mode=$('mode').value;
 const size=Number($('size').value);

 let separator='\n';

 if($('separator').value==='slash'){
  separator='/';
 }

 if($('separator').value==='comma'){
  separator=',';
 }

 const jobs=[];

 if(mode==='separate'||mode==='both'){

  numbers.forEach((value,index)=>{

   jobs.push({
    title:'Batch '+(index+1)+': '+value,
    value:value
   });

  });
 }

 if(mode==='combined'||mode==='both'){

  jobs.push({
   title:'Combined QR Code',
   value:numbers.join(separator)
  });

 }

 $('output').innerHTML='';
 qrList=[];

 try{

  jobs.forEach((job,index)=>{

   const card=document.createElement('div');
   card.className='qr-card';

   const title=document.createElement('p');
   title.textContent=job.title;

   const qr=document.createElement('div');
   qr.id='qr'+index;

   card.appendChild(title);
   card.appendChild(qr);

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

  setStatus(
   'QR Code तैयार हैं। कुल QR Codes: '+jobs.length
  );

 }catch(error){

  setStatus('QR Error: '+error.message);
 }
}

// --------------------------------
// QR CANVAS
// --------------------------------

async function getQRCanvas(item){

 await new Promise(resolve=>setTimeout(resolve,150));

 const canvas=item.element.querySelector('canvas');

 if(canvas)return canvas;

 const img=item.element.querySelector('img');

 if(img){

  if(!img.complete){
   await new Promise(resolve=>{
    img.onload=resolve;
    img.onerror=resolve;
   });
  }

  const canvas=document.createElement('canvas');

  canvas.width=img.naturalWidth;
  canvas.height=img.naturalHeight;

  canvas.getContext('2d').drawImage(img,0,0);

  return canvas;
 }

 throw new Error('QR Code नहीं मिला।');
}

// --------------------------------
// DOWNLOAD PNG
// --------------------------------

async function downloadPNG(){

 if(!qrList.length){
  alert('पहले QR Code बनाएं।');
  return;
 }

 for(let i=0;i<qrList.length;i++){

  try{

   const canvas=await getQRCanvas(qrList[i]);

   const link=document.createElement('a');

   link.href=canvas.toDataURL('image/png');
   link.download='Batch_QR_'+(i+1)+'.png';

   link.click();

   await new Promise(resolve=>setTimeout(resolve,300));

  }catch(error){

   alert(error.message);
   return;
  }
 }
}

// --------------------------------
// DOWNLOAD PDF
// --------------------------------

async function downloadPDF(){

 if(!qrList.length){
  alert('पहले QR Code बनाएं।');
  return;
 }

 try{

  const {jsPDF}=window.jspdf;

  const pdf=new jsPDF({
   orientation:'portrait',
   unit:'mm',
   format:'a4'
  });

  for(let i=0;i<qrList.length;i++){

   if(i>0)pdf.addPage();

   const canvas=await getQRCanvas(qrList[i]);

   const image=canvas.toDataURL('image/png');

   pdf.setFontSize(17);

   pdf.text(
    'Batch QR Generator',
    105,20,{align:'center'}
   );

   pdf.setFontSize(12);

   pdf.text(
    qrList[i].title,
    105,35,{align:'center'}
   );

   pdf.addImage(
    image,'PNG',55,45,100,100
   );

   pdf.setFontSize(10);

   const lines=pdf.splitTextToSize(
    qrList[i].value,170
   );

   pdf.text(lines,20,160);
  }

  pdf.save('Batch_QR_Codes.pdf');

 }catch(error){

  alert('PDF Error: '+error.message);
 }
}

// --------------------------------
// CLEAR ALL
// --------------------------------

function clearAll(){

 if(!confirm('क्या आप सभी डेटा हटाना चाहते हैं?')){
  return;
 }

 $('files').value='';
 $('numbers').value='';
 $('output').innerHTML='';

 qrList=[];

 setProgress(0);

 setStatus('सभी डेटा साफ कर दिया गया है।');
}

</script>
</body>
</html>

