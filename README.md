# Batch-sticke
<JSL & CSL>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Advanced Batch Scanner QR Generator</title>

<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
*{box-sizing:border-box}
body{margin:0;padding:14px;background:#edf2f7;font-family:Arial;color:#182438}
.container{max-width:850px;margin:auto;background:white;padding:18px;border-radius:14px}
h1{text-align:center;color:#075da9;font-size:24px}
h3{color:#075da9}
.section{padding:15px;border:1px solid #ddd;border-radius:10px;margin:14px 0}
input,select,textarea{width:100%;padding:12px;margin:8px 0;border:1px solid #ccc;border-radius:7px;font-size:15px}
button{padding:12px;margin:4px 2px;border:0;border-radius:7px;background:#0875ce;color:white;font-weight:bold;cursor:pointer}
.green{background:#168647}
.red{background:#d33}
.gray{background:#555}
#status{padding:12px;background:#eef6ff;border-radius:8px;white-space:pre-wrap;line-height:1.6}
#bar{height:9px;width:0;background:#168647;transition:.2s}
.progress{background:#ddd;border-radius:10px;overflow:hidden;margin-top:10px}
#output{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px}
.qr-card{padding:12px;border:1px solid #ddd;border-radius:10px;text-align:center;overflow-wrap:anywhere}
.qr-card canvas,.qr-card img{max-width:100%;height:auto}
#video{display:none;width:100%;max-height:350px;background:#111}
.small{font-size:12px;color:#666}
</style>
</head>
<body>
<div class="container">

<h1>Batch Scanner & QR Generator</h1>
<p style="text-align:center">Advanced Automatic Batch Detection</p>

<div class="section">
<h3>1. Upload Photo / PDF</h3>
<input id="files" type="file" accept="image/*,.pdf" multiple>
<button onclick="scanFiles()">SCAN DOCUMENTS</button>
<p class="small">टेबल, स्टिकर, PDF और मल्टीपल फोटो सपोर्ट।</p>
</div>

<div class="section">
<h3>2. Mobile Camera</h3>
<button class="green" onclick="startCamera()">OPEN CAMERA</button>
<video id="video" autoplay playsinline></video>
<canvas id="camCanvas" hidden></canvas>
<div id="camControls" style="display:none">
<button onclick="capture()">CAPTURE PHOTO</button>
<button class="red" onclick="stopCamera()">CLOSE CAMERA</button>
</div>
</div>

<div class="section">
<h3>3. Scanning Status</h3>
<div id="status">फोटो या PDF अपलोड करें।</div>
<div class="progress"><div id="bar"></div></div>
</div>

<div class="section">
<h3>4. Detected Batch Numbers</h3>
<textarea id="numbers" rows="10" placeholder="Batch Numbers यहाँ आएंगे..."></textarea>
<button class="green" onclick="makeQR()">GENERATE QR</button>
<button class="red" onclick="clearAll()">CLEAR ALL</button>
</div>

<div class="section">
<h3>5. QR Settings</h3>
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
<h3>6. Generated QR Codes</h3>
<div id="output"></div>
<button class="green" onclick="downloadPNG()">DOWNLOAD PNG</button>
<button class="gray" onclick="downloadPDF()">DOWNLOAD PDF</button>
</div>
</div>

<script>
pdfjsLib.GlobalWorkerOptions.workerSrc=
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

let stream=null, qrList=[], worker=null, busy=false;

const $=id=>document.getElementById(id);
function status(s){$('status').textContent=s}
function progress(n){$('bar').style.width=n+'%'}

function clean(s){
 return (s||'').toUpperCase()
 .replace(/[^A-Z0-9-]/g,'');
}

function valid(s){
 return /^[A-Z0-9][A-Z0-9-]{7,19}$/.test(s) &&
 !/^(BATCHNUMBER|BATCHNO|HEATNUMBER|SECTION|GRADE|MATERIAL|QUANTITY|PRODUCT|SERIALNUMBER)$/.test(s);
}

// OCR lines बनाना
function getLines(data){
 const map={};

 for(let i=0;i<data.text.length;i++){
  const t=(data.text[i]||'').trim();
  if(!t)continue;

  const key=[
   data.block_num[i],
   data.par_num[i],
   data.line_num[i]
  ].join('-');

  if(!map[key])map[key]={
   words:[],y:data.top[i],x:data.left[i]
  };

  map[key].words.push({
   text:t,
   x:data.left[i],
   y:data.top[i],
   w:data.width[i],
   h:data.height[i],
   confidence:data.confidence[i]
  });
 }

 return Object.values(map).map(line=>{
  line.words.sort((a,b)=>a.x-b.x);
  line.text=line.words.map(w=>w.text).join(' ');
  line.y=line.words.reduce((a,w)=>a+w.y+w.h/2,0)/line.words.length;
  return line;
 }).sort((a,b)=>a.y-b.y);
}

function isHeader(text){
 return /\bBATCH\b|\bBATCH\s*NO\b|\bBATCH\s*NUMBER\b/.test(
  text.toUpperCase().replace(/[^A-Z0-9 ]/g,' ')
 );
}

// लेबल वाली फोटो में Batch No के बाद का नंबर
function extractSticker(lines){
 const found=[];

 for(let i=0;i<lines.length;i++){
  if(!isHeader(lines[i].text))continue;

  const current=lines[i];
  const rest=current.text.replace(
   /BATCH\s*(NUMBER|NO\.?|NO)?/i,' '
  );

  const same=rest.match(/[A-Z0-9][A-Z0-9-]{7,19}/gi)||[];

  same.forEach(x=>{
   if(valid(clean(x)))found.push(clean(x));
  });

  // अगली कुछ लाइनों में Batch value खोजें
  for(let j=i+1;j<Math.min(i+4,lines.length);j++){
   const line=lines[j];
   const tokens=line.words.map(w=>w.text);

   const candidates=tokens.filter(x=>valid(clean(x)));

   if(candidates.length){
    candidates.forEach(x=>found.push(clean(x)));
    break;
   }

   // उसी पंक्ति में लेबल के बाद नंबर होने पर
   const matches=line.text.match(/[A-Z0-9][A-Z0-9-]{7,19}/gi)||[];
   matches.forEach(x=>{
    if(valid(clean(x)))found.push(clean(x));
   });

   if(matches.length)break;
  }
 }
 return found;
}

// टेबल में Batch कॉलम पहचानना
function extractTable(lines){
 const result=[];

 for(let i=0;i<lines.length;i++){
  const header=lines[i];
  if(!isHeader(header.text))continue;

  const word=header.words.find(w=>
   /\bBATCH\b/i.test(w.text)
  ) || header.words.find(w=>
   /BATCH/i.test(w.text)
  );

  if(!word)continue;

  const center=word.x+word.w/2;

  // आसपास के header cells से कॉलम की सीमा
  const other=header.words
   .filter(w=>w!==word)
   .map(w=>w.x+w.w/2);

  const lefts=other.filter(x=>x<center);
  const rights=other.filter(x=>x>center);

  const left=lefts.length?
   (Math.max(...lefts)+center)/2:center-90;

  const right=rights.length?
   (Math.min(...rights)+center)/2:center+110;

  for(let j=i+1;j<lines.length;j++){
   const line=lines[j];

   if(line.y-header.y>1200)break;

   const candidates=line.words.filter(w=>{
    const x=w.x+w.w/2;
    return x>left && x<right;
   });

   const values=candidates
    .map(w=>clean(w.text))
    .filter(valid);

   if(values.length){
    result.push(...values);
   }
  }
 }
 return result;
}

// सामान्य fallback: केवल संभावित लंबे अल्फान्यूमेरिक नंबर
function extractFallback(lines){
 const out=[];

 for(const line of lines){
  const tokens=line.text.match(
   /[A-Za-z0-9][A-Za-z0-9-]{7,19}/g
  )||[];

  for(const t of tokens){
   const value=clean(t);
   if(valid(value))out.push(value);
  }
 }
 return out;
}

function unique(arr){
 return arr.filter((v,i)=>arr.indexOf(v)===i);
}

// फोटो को अलग-अलग कोणों पर OCR करना
async function scanImage(canvas){
 const rotations=[0,90,180,270];
 let best=null;

 for(const angle of rotations){
  const c=document.createElement('canvas');
  const ctx=c.getContext('2d');

  if(angle===90 || angle===270){
   c.width=canvas.height;
   c.height=canvas.width;
  }else{
   c.width=canvas.width;
   c.height=canvas.height;
  }

  ctx.translate(c.width/2,c.height/2);
  ctx.rotate(angle*Math.PI/180);
  ctx.drawImage(canvas,-canvas.width/2,-canvas.height/2);

  // Contrast enhancement
  const img=ctx.getImageData(0,0,c.width,c.height);
  for(let i=0;i<img.data.length;i+=4){
   const gray=img.data[i]*.299+
    img.data[i+1]*.587+img.data[i+2]*.114;
   const v=Math.max(0,Math.min(255,(gray-125)*1.35+128));
   img.data[i]=img.data[i+1]=img.data[i+2]=v;
  }
  ctx.putImageData(img,0,0);

  const result=await worker.recognize(c);
  const lines=getLines(result.data);
  const headers=lines.filter(l=>isHeader(l.text)).length;
  const confidence=result.data.confidence||0;

  const score=confidence+headers*25;

  if(!best || score>best.score){
   best={lines,score,headers};
  }
 }
 return best.lines;
}

async function imageToCanvas(file){
 const img=new Image();
 const url=URL.createObjectURL(file);

 await new Promise((resolve,reject)=>{
  img.onload=resolve;
  img.onerror=reject;
  img.src=url;
 });

 URL.revokeObjectURL(url);

 const scale=Math.min(2.5,2600/Math.max(img.width,img.height));
 const c=document.createElement('canvas');
 c.width=Math.round(img.width*scale);
 c.height=Math.round(img.height*scale);
 c.getContext('2d').drawImage(img,0,0,c.width,c.height);
 return c;
}

async function scanFiles(){
 if(busy)return;

 const files=[...$('files').files];
 if(!files.length){
  alert('फोटो या PDF चुनें।');return;
 }

 busy=true;
 let all=[];

 try{
  $('status').textContent='OCR शुरू हो रहा है...';
  worker=await Tesseract.createWorker('eng');

  // सभी पेज पहले तैयार करना
  const pages=[];

  for(const file of files){
   if(file.type==='application/pdf' ||
      file.name.toLowerCase().endsWith('.pdf')){

    const pdf=await pdfjsLib.getDocument({
     data:await file.arrayBuffer()
    }).promise;

    for(let p=1;p<=pdf.numPages;p++){
     const page=await pdf.getPage(p);
     const viewport=page.getViewport({scale:2.2});
     const c=document.createElement('canvas');
     c.width=viewport.width;
     c.height=viewport.height;
     await page.render({
      canvasContext:c.getContext('2d'),
      viewport
     }).promise;
     pages.push({canvas:c,name:file.name});
    }
   }else if(file.type.startsWith('image/')){
    pages.push({
     canvas:await imageToCanvas(file),
     name:file.name
    });
   }
  }

  if(!pages.length)throw new Error('कोई मान्य फाइल नहीं मिली।');

  for(let i=0;i<pages.length;i++){
   status(
    'फाइल: '+pages[i].name+
    '\nपेज '+(i+1)+' / '+pages.length+
    '\nचारों दिशाओं में Batch Number खोजे जा रहे हैं...'
   );

   const lines=await scanImage(pages[i].canvas);

   let extracted=extractSticker(lines);

   if(!extracted.length)extracted=extractTable(lines);
   if(!extracted.length)extracted=extractFallback(lines);

   all.push(...extracted);

   progress(Math.round((i+1)/pages.length*100));
  }

  await worker.terminate();
  worker=null;

  all=unique(all);

  $('numbers').value=all.join('\n');

  status(
   'स्कैन पूरा हुआ।\n'+
   'कुल Batch Numbers: '+all.length+
   '\nकृपया नंबरों को मूल फोटो से मिलाकर जाँचें।'
  );

 }catch(e){
  console.error(e);
  status('Error: '+e.message);
  if(worker){
   try{await worker.terminate()}catch(_){}
   worker=null;
  }
 }finally{
  busy=false;
 }
}

// CAMERA
async function startCamera(){
 try{
  stream=await navigator.mediaDevices.getUserMedia({
   video:{facingMode:{ideal:'environment'}},audio:false
  });
  $('video').srcObject=stream;
  $('video').style.display='block';
  $('camControls').style.display='block';
 }catch(e){
  alert('कैमरा अनुमति दें और HTTPS वेबसाइट पर खोलें।');
 }
}

function stopCamera(){
 if(stream)stream.getTracks().forEach(t=>t.stop());
 stream=null;
 $('video').style.display='none';
 $('camControls').style.display='none';
}

function capture(){
 const v=$('video'),c=$('camCanvas');
 c.width=v.videoWidth;c.height=v.videoHeight;
 c.getContext('2d').drawImage(v,0,0);

 c.toBlob(blob=>{
  const file=new File([blob],'camera.jpg',{type:'image/jpeg'});
  const dt=new DataTransfer();

  [...$('files').files].forEach(f=>dt.items.add(f));
  dt.items.add(file);
  $('files').files=dt.files;

  stopCamera();
  status('फोटो अपलोड हो गई। अब SCAN DOCUMENTS दबाएँ।');
 },'image/jpeg',.95);
}

// QR GENERATION
function makeQR(){
 const numbers=$('numbers').value.split(/\r?\n/)
  .map(x=>x.trim()).filter(Boolean);

 if(!numbers.length){
  alert('पहले Batch Number निकालें।');return;
 }

 const mode=$('mode').value;
 const sep=$('separator').value;
 const separator=sep==='slash'?'/':sep==='comma'?',':'\n';
 const size=Number($('size').value);

 const jobs=[];
 if(mode==='separate'||mode==='both'){
  numbers.forEach((v,i)=>jobs.push({
   title:'Batch '+(i+1)+' - '+v,value:v
  }));
 }
 if(mode==='combined'||mode==='both'){
  jobs.push({
   title:'Combined QR',
   value:numbers.join(separator)
  });
 }

 $('output').innerHTML='';
 qrList=[];

 jobs.forEach((job,i)=>{
  const card=document.createElement('div');
  card.className='qr-card';

  const title=document.createElement('b');
  title.textContent=job.title;

  const qr=document.createElement('div');
  qr.id='qr'+i;

  card.append(title,qr);
  $('output').appendChild(card);

  new QRCode(qr,{
   text:job.value,
   width:size,height:size,
   correctLevel:QRCode.CorrectLevel.M
  });

  qrList.push({title:job.title,value:job.value,element:qr});
 });

 status('QR तैयार हैं। कुल QR: '+jobs.length);
}

async function getCanvas(item){
 await new Promise(r=>setTimeout(r,100));
 const canvas=item.element.querySelector('canvas');
 if(canvas)return canvas;

 const img=item.element.querySelector('img');
 if(img){
  const c=document.createElement('canvas');
  c.width=img.naturalWidth;c.height=img.naturalHeight;
  c.getContext('2d').drawImage(img,0,0);
  return c;
 }
 throw new Error('QR तैयार नहीं हुआ।');
}

async function downloadPNG(){
 if(!qrList.length){alert('पहले QR बनाएं।');return;}

 for(let i=0;i<qrList.length;i++){
  const c=await getCanvas(qrList[i]);
  const a=document.createElement('a');
  a.href=c.toDataURL('image/png');
  a.download='Batch_QR_'+(i+1)+'.png';
  a.click();
  await new Promise(r=>setTimeout(r,300));
 }
}

async function downloadPDF(){
 if(!qrList.length){alert('पहले QR बनाएं।');return;}

 try{
  const {jsPDF}=window.jspdf;
  const pdf=new jsPDF();

  for(let i=0;i<qrList.length;i++){
   if(i)pdf.addPage();

   const c=await getCanvas(qrList[i]);
   pdf.setFontSize(16);
   pdf.text('Batch QR Generator',105,20,{align:'center'});
   pdf.setFontSize(12);
   pdf.text(qrList[i].title,105,35,{align:'center'});
   pdf.addImage(c.toDataURL('image/png'),'PNG',55,45,100,100);
   pdf.setFontSize(10);

   const lines=pdf.splitTextToSize(qrList[i].value,170);
   pdf.text(lines,20,160);
  }
  pdf.save('Batch_QR_Codes.pdf');
 }catch(e){alert('PDF Error: '+e.message);}
}

function clearAll(){
 $('files').value='';
 $('numbers').value='';
 $('output').innerHTML='';
 qrList=[];
 progress(0);
 status('सभी डेटा साफ कर दिया गया है।');
}
</script>
</body>
</html>
