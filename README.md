<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>สถิติเชิงพรรณนา (Descriptive Statistics) – Web App</title>
  <style>
    :root{
      --bg: #0b1020; /* deep navy */
      --panel: #141a2e;
      --muted: #7d89b0;
      --text: #e9eefb;
      --accent: #6aa6ff;
      --accent-2: #a9ffcb;
      --danger: #ff6a6a;
      --ok: #69e2a3;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 16px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;
      background: radial-gradient(1200px 800px at 20% -10%, #1a2250, transparent),
                  radial-gradient(800px 600px at 120% 10%, #1b3a5b, transparent),
                  var(--bg);
      color:var(--text);
    }
    header{
      padding:24px 20px 8px; text-align:center;
    }
    h1{margin:0 0 8px; font-size: clamp(22px, 3.8vw, 34px); letter-spacing:.3px}
    .sub{color:var(--muted); font-size: clamp(12px, 2.2vw, 14px)}
    .container{max-width:1200px; margin:20px auto 60px; padding:0 16px;}
    .grid{display:grid; grid-template-columns: 1fr; gap:16px}
    @media(min-width: 1024px){
      .grid{grid-template-columns: 420px 1fr}
    }
    .card{background:linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));
      border:1px solid rgba(255,255,255,.08); border-radius: var(--radius); box-shadow: var(--shadow)}
    .card h2{font-size:18px; margin:0 0 10px}
    .card .body{padding:18px}

    textarea, input[type="text"], input[type="number"], select{
      width:100%; background:#0e1430; color:var(--text); border:1px solid rgba(255,255,255,.15);
      border-radius:12px; padding:12px 12px; outline:none; font-size:14px
    }
    textarea{min-height:160px; resize:vertical}
    .row{display:flex; gap:10px; flex-wrap:wrap}
    .row > *{flex:1}
    .hint{color:var(--muted); font-size:12px}
    .btn{appearance:none; border:none; background:linear-gradient(180deg, #2a6bff, #2154cc);
      color:white; padding:12px 16px; border-radius:12px; font-weight:600; cursor:pointer; box-shadow: var(--shadow)}
    .btn.secondary{background:transparent; border:1px solid rgba(255,255,255,.2)}
    .btn.ghost{background:transparent; color:var(--text); border:1px dashed rgba(255,255,255,.25)}
    .btn.danger{background:linear-gradient(180deg, #ff5b5b, #c73c3c)}

    .toolbar{display:flex; gap:10px; flex-wrap:wrap}

    .stats{display:grid; grid-template-columns: repeat(1, minmax(0, 1fr)); gap:10px}
    @media(min-width:760px){
      .stats{grid-template-columns: repeat(3, minmax(0, 1fr))}
    }
    .stat{
      background: #0d132a; border:1px solid rgba(255,255,255,.06); border-radius:14px; padding:12px 12px;
    }
    .stat .k{color:var(--muted); font-size:12px}
    .stat .v{font-size:18px; font-weight:700}

    .panel-title{display:flex; justify-content:space-between; align-items:center; gap:8px}
    .badge{font-size:11px; padding:4px 8px; border-radius:999px; border:1px solid rgba(255,255,255,.18); color:var(--accent-2)}

    canvas{width:100%; height:260px; background:#0b1230; border-radius:12px; border:1px solid rgba(255,255,255,.06)}
    .svgwrap{width:100%; background:#0b1230; border-radius:12px; border:1px solid rgba(255,255,255,.06); padding:8px}

    .footer{margin-top:16px; color:var(--muted); font-size:12px}
    .sep{height:1px; background:linear-gradient(90deg, transparent, rgba(255,255,255,.12), transparent); margin:14px 0}
    .list{margin:0; padding-left:18px}
    .pill{display:inline-flex; align-items:center; gap:8px; padding:8px 10px; border-radius:999px; background:#0c1738; border:1px solid rgba(255,255,255,.1); font-size:12px}
  </style>
</head>
<body>
  <header>
    <h1>เครื่องมือคำนวณสถิติเชิงพรรณนา (Descriptive Statistics)</h1>
    <div class="sub">ใส่ข้อมูลตัวเลข → กดคำนวณ → ได้ผลลัพธ์, กราฟ, อินไซต์ และดาวน์โหลด/ส่งสรุป</div>
  </header>

  <div class="container grid">
    <!-- Left: Input -->
    <section class="card">
      <div class="body">
        <div class="panel-title">
          <h2>ข้อมูลนำเข้า</h2>
          <span class="badge" id="countBadge">ยังไม่มีข้อมูล</span>
        </div>
        <textarea id="dataInput" placeholder="พิมพ์ตัวเลขคั่นด้วย เครื่องหมายจุลภาค (,) หรือ เว้นบรรทัด เช่น\n12, 15, 19, 22\n18\n19\n...\n"></textarea>
        <div class="hint">รองรับไฟล์ .csv / .txt (ตัวเลขคอลัมน์เดียว หรือคอลัมน์แรก)</div>
        <div class="row" style="margin-top:8px">
          <input type="file" id="fileInput" accept=".csv,.txt" />
          <button class="btn ghost" id="demoBtn">ใส่ตัวอย่าง</button>
          <button class="btn danger" id="clearBtn">ล้างข้อมูล</button>
        </div>
        <div class="sep"></div>
        <div class="row">
          <label class="pill"><input type="radio" name="dtype" value="sample" checked style="accent-color:#6aa6ff"> ใช้สูตรแบบตัวอย่าง (Sample)</label>
          <label class="pill"><input type="radio" name="dtype" value="population" style="accent-color:#6aa6ff"> ใช้สูตรแบบประชากร (Population)</label>
        </div>
        <div class="toolbar" style="margin-top:10px">
          <button class="btn" id="calcBtn">คำนวณ</button>
          <button class="btn secondary" id="copySummaryBtn">คัดลอกสรุป</button>
          <button class="btn secondary" id="downloadCsvBtn">ดาวน์โหลดผลลัพธ์ (.csv)</button>
          <button class="btn secondary" id="downloadJsonBtn">ดาวน์โหลดผลลัพธ์ (.json)</button>
          <a class="btn secondary" id="mailtoLink" href="#">ส่งสรุปทางอีเมล</a>
        </div>
      </div>
    </section>

    <!-- Right: Output -->
    <section class="card">
      <div class="body">
        <div class="panel-title">
          <h2>ผลลัพธ์</h2>
          <span class="badge" id="skewBadge">–</span>
        </div>
        <div class="stats" id="statsGrid"></div>

        <div class="sep"></div>
        <div class="panel-title"><h2>Histogram</h2><span class="badge" id="binBadge"></span></div>
        <canvas id="histCanvas" width="900" height="300"></canvas>

        <div class="sep"></div>
        <div class="panel-title"><h2>Box Plot</h2><span class="badge" id="outlierBadge"></span></div>
        <div class="svgwrap">
          <svg id="boxSvg" width="900" height="140"></svg>
        </div>

        <div class="sep"></div>
        <h2>อินไซต์ (Insights)</h2>
        <ul class="list" id="insights"></ul>
        <div class="footer">หมายเหตุ: การประเมิน outlier ใช้เกณฑ์ 1.5×IQR</div>
      </div>
    </section>
  </div>

  <script>
    // ---------- Utilities ----------
    const clamp = (n, a, b) => Math.max(a, Math.min(b, n));
    const fmt = (x, d=4) => (Number.isFinite(x) ? Number(x).toFixed(d) : '–');

    function parseNumbers(text){
      if(!text) return [];
      // split by commas, newlines, tabs, spaces
      const raw = text.replace(/[^0-9eE+\-\.\,\s]/g, ' ').split(/[\,\s]+/).filter(Boolean);
      const nums = raw.map(Number).filter(v => Number.isFinite(v));
      return nums;
    }

    function quantile(sorted, q){
      const n = sorted.length; if(n===0) return NaN;
      const pos = (n - 1) * q;
      const base = Math.floor(pos);
      const rest = pos - base;
      return rest ? sorted[base] + rest * (sorted[base + 1] - sorted[base]) : sorted[base];
    }

    function sturges(n){ return Math.ceil(Math.log2(n) + 1); }

    function variance(arr, mean, sample=true){
      const n = arr.length; if(n<= (sample?1:0)) return NaN;
      const ss = arr.reduce((acc,x)=> acc + (x-mean)*(x-mean), 0);
      return ss / (n - (sample?1:0));
    }

    function skewness(arr, mean, sd){
      const n = arr.length; if(n<3 || !Number.isFinite(sd) || sd===0) return NaN;
      const m3 = arr.reduce((acc,x)=> acc + Math.pow(x-mean,3), 0) / n;
      return m3 / Math.pow(sd,3);
    }

    function kurtosisExcess(arr, mean, sd){
      const n = arr.length; if(n<4 || !Number.isFinite(sd) || sd===0) return NaN;
      const m4 = arr.reduce((acc,x)=> acc + Math.pow(x-mean,4), 0) / n;
      return m4 / Math.pow(sd,4) - 3; // excess kurtosis
    }

    function modes(arr){
      const freq = new Map();
      arr.forEach(v=> freq.set(v, (freq.get(v)||0)+1));
      let maxf = 0; freq.forEach(v=> maxf = Math.max(maxf, v));
      if(maxf<=1) return []; // no repeated values
      const m = [...freq.entries()].filter(([k,v])=> v===maxf).map(([k])=> Number(k));
      return m.sort((a,b)=>a-b);
    }

    function toCsv(obj){
      const rows = Object.entries(obj).map(([k,v])=> `${k},${Array.isArray(v)? JSON.stringify(v): v}`);
      return 'Metric,Value\n' + rows.join('\n');
    }

    // ---------- Drawing ----------
    function drawHistogram(canvas, data, bins){
      const ctx = canvas.getContext('2d');
      const w = canvas.width, h = canvas.height;
      ctx.clearRect(0,0,w,h);
      if(data.length===0) return;

      const min = Math.min(...data), max = Math.max(...data);
      const range = max - min || 1;
      const bw = range / bins;
      const counts = new Array(bins).fill(0);
      data.forEach(x=>{
        let idx = Math.floor((x - min) / bw);
        if(idx===bins) idx = bins-1; // include max in last bin
        counts[idx]++;
      });
      const maxCount = Math.max(...counts, 1);

      // axes margins
      const padL = 40, padR = 10, padT = 10, padB = 30;
      const chartW = w - padL - padR, chartH = h - padT - padB;

      // grid
      const steps = 4;
      ctx.globalAlpha = .6;
      ctx.strokeStyle = 'rgba(255,255,255,.15)';
      for(let i=0;i<=steps;i++){
        const y = padT + chartH - (i/steps)*chartH;
        ctx.beginPath(); ctx.moveTo(padL, y); ctx.lineTo(w-padR, y); ctx.stroke();
      }
      ctx.globalAlpha = 1;

      // bars
      const barW = chartW / bins - 6; // gap 6px
      counts.forEach((c, i)=>{
        const barH = (c / maxCount) * chartH;
        const x = padL + i * (chartW / bins) + 3;
        const y = padT + chartH - barH;
        const g = ctx.createLinearGradient(0, y, 0, y+barH);
        g.addColorStop(0, '#6aa6ff');
        g.addColorStop(1, '#6aa6ff22');
        ctx.fillStyle = g;
        ctx.fillRect(x, y, barW, barH);
      });

      // axes labels (min/max)
      ctx.fillStyle = 'rgba(233,238,251,.9)';
      ctx.font = '12px ui-sans-serif, system-ui';
      ctx.fillText(min.toFixed(2), padL, h-10);
      ctx.textAlign = 'right';
      ctx.fillText(max.toFixed(2), w-10, h-10);
      ctx.textAlign = 'left';

      // y-axis max count
      ctx.fillText(maxCount.toString(), 6, padT+10);
    }

    function drawBoxPlot(svg, data){
      const w = svg.viewBox.baseVal && svg.viewBox.baseVal.width ? svg.viewBox.baseVal.width : svg.getAttribute('width');
      const h = svg.viewBox.baseVal && svg.viewBox.baseVal.height ? svg.viewBox.baseVal.height : svg.getAttribute('height');
      while(svg.firstChild) svg.removeChild(svg.firstChild);
      if(data.length===0) return;

      const sorted = [...data].sort((a,b)=>a-b);
      const min = sorted[0], max = sorted[sorted.length-1];
      const q1 = quantile(sorted, 0.25);
      const q2 = quantile(sorted, 0.5);
      const q3 = quantile(sorted, 0.75);
      const iqr = q3 - q1;
      const lo = q1 - 1.5*iqr; const hi = q3 + 1.5*iqr;
      const inliers = sorted.filter(x=> x>=lo && x<=hi);
      const whiskerMin = Math.min(...inliers);
      const whiskerMax = Math.max(...inliers);
      const outliers = sorted.filter(x=> x<lo || x>hi);

      const padL=40, padR=20; const y = h/2;
      const scale = (x)=> padL + ( (x - min) / ((max-min)||1) ) * (w - padL - padR);

      function line(x1,y1,x2,y2, cls){
        const el = document.createElementNS('http://www.w3.org/2000/svg','line');
        el.setAttribute('x1',x1); el.setAttribute('y1',y1); el.setAttribute('x2',x2); el.setAttribute('y2',y2);
        el.setAttribute('stroke', cls||'#a7c4ff'); el.setAttribute('stroke-width','2');
        svg.appendChild(el);
      }
      function rect(x,y,wid,hei, cls){
        const el = document.createElementNS('http://www.w3.org/2000/svg','rect');
        el.setAttribute('x',x); el.setAttribute('y',y); el.setAttribute('width',wid); el.setAttribute('height',hei);
        el.setAttribute('fill', '#6aa6ff22'); el.setAttribute('stroke', cls||'#6aa6ff');
        el.setAttribute('rx','8'); svg.appendChild(el);
      }
      function circle(cx,cy,r,cls){
        const el = document.createElementNS('http://www.w3.org/2000/svg','circle');
        el.setAttribute('cx',cx); el.setAttribute('cy',cy); el.setAttribute('r',r);
        el.setAttribute('fill', cls||'#ffb3b3'); svg.appendChild(el);
      }
      function text(x,yy,txt){
        const el = document.createElementNS('http://www.w3.org/2000/svg','text');
        el.setAttribute('x',x); el.setAttribute('y',yy); el.setAttribute('fill','#cbd7ff'); el.setAttribute('font-size','12');
        el.textContent = txt; svg.appendChild(el);
      }

      // axis
      line(padL, y, w-padR, y, 'rgba(255,255,255,.3)');
      // whiskers
      line(scale(whiskerMin), y-18, scale(whiskerMin), y+18);
      line(scale(whiskerMax), y-18, scale(whiskerMax), y+18);
      line(scale(whiskerMin), y, scale(whiskerMax), y);
      // box
      rect(scale(q1), y-22, Math.max(12, scale(q3)-scale(q1)), 44);
      // median
      line(scale(q2), y-22, scale(q2), y+22, '#a9ffcb');

      // outliers
      outliers.forEach(v=> circle(scale(v), y, 3, '#ff8080'));

      // labels
      text(scale(min), y+36, `min ${min.toFixed(2)}`);
      text(scale(q1), y-30, `Q1 ${q1.toFixed(2)}`);
      text(scale(q2), y-30, `Median ${q2.toFixed(2)}`);
      text(scale(q3), y-30, `Q3 ${q3.toFixed(2)}`);
      text(scale(max)-40, y+36, `max ${max.toFixed(2)}`);

      // update badges
      document.getElementById('outlierBadge').textContent = outliers.length ? `${outliers.length} outlier(s)` : 'ไม่มี outlier';
    }

    function fillStats(stats){
      const grid = document.getElementById('statsGrid');
      grid.innerHTML = '';
      const entries = [
        ['จำนวนข้อมูล (n)', stats.n],
        ['ผลรวม (Σx)', fmt(stats.sum,2)],
        ['ค่าเฉลี่ย (Mean)', fmt(stats.mean)],
        ['มัธยฐาน (Median)', fmt(stats.median)],
        ['ฐานนิยม (Mode)', stats.modes.length? stats.modes.join(', ') : 'ไม่มี'],
        ['ค่าน้อยสุด (Min)', fmt(stats.min)],
        ['ค่ามากสุด (Max)', fmt(stats.max)],
        ['พิสัย (Range)', fmt(stats.range)],
        ['ควอไทล์ที่ 1 (Q1)', fmt(stats.q1)],
        ['ควอไทล์ที่ 3 (Q3)', fmt(stats.q3)],
        ['IQR', fmt(stats.iqr)],
        ['ความแปรปรวน (Variance)', fmt(stats.var)],
        ['ส่วนเบี่ยงเบนมาตรฐาน (SD)', fmt(stats.sd)],
        ['สัมประสิทธิ์ความแปรปรวน (CV%)', Number.isFinite(stats.cv)? stats.cv.toFixed(2)+'%' : '–'],
        ['Skewness', fmt(stats.skew)],
        ['Excess Kurtosis', fmt(stats.kurt)],
      ];
      for(const [k,v] of entries){
        const el = document.createElement('div'); el.className='stat';
        el.innerHTML = `<div class="k">${k}</div><div class="v">${v}</div>`;
        grid.appendChild(el);
      }
    }

    function summarizeInsights(stats){
      const out = [];
      if(!Number.isFinite(stats.mean)) return out;
      // Skewness
      if(Number.isFinite(stats.skew)){
        if(stats.skew > 0.5) out.push('การกระจายมีค่าเบ้ขวาค่อนข้างชัดเจน (ขวายาว)');
        else if(stats.skew < -0.5) out.push('การกระจายมีค่าเบ้ซ้ายค่อนข้างชัดเจน (ซ้ายยาว)');
        else out.push('การกระจายค่อนข้างสมมาตร');
      }
      // Outliers
      if(stats.outliers && stats.outliers.length){
        out.push(`ตรวจพบ outlier ${stats.outliers.length} ค่า โดยใช้เกณฑ์ 1.5×IQR`);
      } else {
        out.push('ไม่ตรวจพบ outlier ตามเกณฑ์ 1.5×IQR');
      }
      // Spread
      if(Number.isFinite(stats.cv)){
        if(stats.cv > 30) out.push('ความแปรปรวนค่อนข้างสูง (CV > 30%)');
        else if(stats.cv < 10) out.push('ข้อมูลค่อนข้างสม่ำเสมอ (CV < 10%)');
      }
      return out;
    }

    function buildMailto(subject, body){
      const s = encodeURIComponent(subject);
      const b = encodeURIComponent(body);
      return `mailto:?subject=${s}&body=${b}`;
    }

    function statsToText(stats){
      return [
        `n: ${stats.n}`,
        `Σx: ${fmt(stats.sum,2)}`,
        `Mean: ${fmt(stats.mean)}`,
        `Median: ${fmt(stats.median)}`,
        `Mode: ${stats.modes.length? stats.modes.join(', '): 'ไม่มี'}`,
        `Min: ${fmt(stats.min)}`,
        `Max: ${fmt(stats.max)}`,
        `Range: ${fmt(stats.range)}`,
        `Q1: ${fmt(stats.q1)}`,
        `Q3: ${fmt(stats.q3)}`,
        `IQR: ${fmt(stats.iqr)}`,
        `Variance: ${fmt(stats.var)}`,
        `SD: ${fmt(stats.sd)}`,
        `CV%: ${Number.isFinite(stats.cv)? stats.cv.toFixed(2): '–'}`,
        `Skewness: ${fmt(stats.skew)}`,
        `Excess Kurtosis: ${fmt(stats.kurt)}`,
        `Outliers: ${stats.outliers && stats.outliers.length? stats.outliers.join(', '): 'ไม่มี'}`
      ].join('\n');
    }

    // ---------- Main compute ----------
    function computeAll(values, isSample){
      const n = values.length; if(n===0) return null;
      const sorted = [...values].sort((a,b)=>a-b);
      const sum = values.reduce((a,b)=>a+b,0);
      const mean = sum / n;
      const median = quantile(sorted, 0.5);
      const min = sorted[0]; const max = sorted[n-1];
      const range = max - min;
      const q1 = quantile(sorted, 0.25);
      const q3 = quantile(sorted, 0.75);
      const iqr = q3 - q1;
      const lo = q1 - 1.5*iqr; const hi = q3 + 1.5*iqr;
      const outliers = sorted.filter(x=> x<lo || x>hi);
      const varr = variance(values, mean, isSample);
      const sd = Math.sqrt(varr);
      const cv = Number.isFinite(sd) && mean!==0 ? (sd/Math.abs(mean))*100 : NaN;
      const skew = skewness(values, mean, sd);
      const kurt = kurtosisExcess(values, mean, sd);
      const ms = modes(sorted);
      return { n, sum, mean, median, min, max, range, q1, q3, iqr, var: varr, sd, cv, skew, kurt, modes: ms, outliers, sorted };
    }

    // ---------- Wiring ----------
    const dataInput = document.getElementById('dataInput');
    const fileInput = document.getElementById('fileInput');
    const calcBtn = document.getElementById('calcBtn');
    const demoBtn = document.getElementById('demoBtn');
    const clearBtn = document.getElementById('clearBtn');
    const countBadge = document.getElementById('countBadge');
    const binBadge = document.getElementById('binBadge');
    const skewBadge = document.getElementById('skewBadge');
    const histCanvas = document.getElementById('histCanvas');
    const boxSvg = document.getElementById('boxSvg');
    const insights = document.getElementById('insights');
    const copySummaryBtn = document.getElementById('copySummaryBtn');
    const downloadCsvBtn = document.getElementById('downloadCsvBtn');
    const downloadJsonBtn = document.getElementById('downloadJsonBtn');
    const mailtoLink = document.getElementById('mailtoLink');

    function updateCountBadge(){
      const n = parseNumbers(dataInput.value).length;
      countBadge.textContent = n ? `${n} ค่า` : 'ยังไม่มีข้อมูล';
    }

    dataInput.addEventListener('input', updateCountBadge);

    fileInput.addEventListener('change', (e)=>{
      const file = e.target.files[0];
      if(!file) return;
      const reader = new FileReader();
      reader.onload = ()=>{
        const text = reader.result;
        // Try to parse first column if CSV
        const lines = text.split(/\r?\n/);
        let values=[];
        for(const ln of lines){
          const parts = ln.split(/[\,;\t]/);
          if(!parts.length) continue;
          const v = Number(parts[0].trim());
          if(Number.isFinite(v)) values.push(v);
        }
        dataInput.value = values.join(', ');
        updateCountBadge();
      };
      reader.readAsText(file);
    });

    demoBtn.addEventListener('click', ()=>{
      // Mixed distribution sample
      const demo = [12,14,15,17,18,19,21,22,22,23,24,24,25,26,26,27,28,29,30,31,33,34,35,36,38,40,42,80];
      dataInput.value = demo.join(', ');
      updateCountBadge();
    });

    clearBtn.addEventListener('click', ()=>{ dataInput.value=''; updateCountBadge(); document.getElementById('statsGrid').innerHTML='';
      const ctx = histCanvas.getContext('2d'); ctx.clearRect(0,0,histCanvas.width,histCanvas.height);
      while(boxSvg.firstChild) boxSvg.removeChild(boxSvg.firstChild);
      insights.innerHTML='';
      binBadge.textContent=''; skewBadge.textContent='–';
    });

    function currentIsSample(){
      const v = document.querySelector('input[name="dtype"]:checked').value;
      return v === 'sample';
    }

    calcBtn.addEventListener('click', ()=>{
      const arr = parseNumbers(dataInput.value);
      if(!arr.length){ alert('โปรดใส่ข้อมูลตัวเลขอย่างน้อย 1 ค่า'); return; }
      const stats = computeAll(arr, currentIsSample());
      fillStats(stats);

      // Histogram
      const bins = clamp(sturges(stats.n), 4, 24);
      drawHistogram(histCanvas, stats.sorted, bins);
      binBadge.textContent = `${bins} bins (Sturges)`;

      // Box plot
      drawBoxPlot(boxSvg, stats.sorted);

      // Skew badge
      if(Number.isFinite(stats.skew)){
        skewBadge.textContent = stats.skew>0? 'Right-skewed' : (stats.skew<0? 'Left-skewed':'~ Symmetric');
      } else skewBadge.textContent='–';

      // Insights
      insights.innerHTML = '';
      for(const tip of summarizeInsights(stats)){
        const li = document.createElement('li'); li.textContent = tip; insights.appendChild(li);
      }

      // Sharing/Export
      const summary = statsToText(stats);
      copySummaryBtn.onclick = async ()=>{
        try{ await navigator.clipboard.writeText(summary); copySummaryBtn.textContent='คัดลอกแล้ว'; setTimeout(()=> copySummaryBtn.textContent='คัดลอกสรุป', 1200);}catch(e){ alert('คัดลอกไม่สำเร็จ'); }
      };
      downloadCsvBtn.onclick = ()=>{
        const csv = toCsv({
          n: stats.n, sum: stats.sum, mean: stats.mean, median: stats.median,
          modes: stats.modes.join(' '), min: stats.min, max: stats.max, range: stats.range,
          q1: stats.q1, q3: stats.q3, iqr: stats.iqr, variance: stats.var, sd: stats.sd,
          cv_percent: Number.isFinite(stats.cv)? stats.cv.toFixed(4): '', skewness: stats.skew, excess_kurtosis: stats.kurt,
          outliers: stats.outliers.join(' ')
        });
        const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a'); a.href=url; a.download='descriptive_stats_results.csv'; a.click();
        setTimeout(()=> URL.revokeObjectURL(url), 5000);
      };
      downloadJsonBtn.onclick = ()=>{
        const json = JSON.stringify(stats, null, 2);
        const blob = new Blob([json], {type:'application/json'});
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a'); a.href=url; a.download='descriptive_stats_results.json'; a.click();
        setTimeout(()=> URL.revokeObjectURL(url), 5000);
      };
      mailtoLink.href = buildMailto('สรุปผลสถิติเชิงพรรณนา', summary);
    });

    // Initial
    updateCountBadge();
  </script>
</body>
</html>
