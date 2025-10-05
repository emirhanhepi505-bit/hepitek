	# H 
	  
	<!doctype html>  
<html lang="tr">  
<head>  
  <meta charset="utf-8" />  
  <meta name="viewport" content="width=device-width,initial-scale=1" />  
  <title>HepiTek — hepitek.hepi.site (demo)</title>  
  <meta name="description" content="HepiTek - Telefon karşılaştırma (Samsung, iPhone, Xiaomi) demo" />  
  <style>  
    :root{  
      --bg:#0a0f16; --card:#0f1720; --muted:#8da0b3; --accent:#1ea7fd; --success:#22c55e; --danger:#ff6b6b; --text:#e6eef8;  
    }  
    *{box-sizing:border-box}  
    body{margin:0;font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;background:linear-gradient(180deg,#050609 0%, #08121a 100%);color:var(--text);-webkit-font-smoothing:antialiased}  
    .wrap{max-width:1100px;margin:28px auto;padding:20px}  
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}  
    .brand{display:flex;gap:12px;align-items:center}  
    .logo{width:52px;height:52px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#6ef);box-shadow:0 6px 18px rgba(30,167,253,0.15)}  
    h1{margin:0;font-size:1.4rem}  
    .sub{color:var(--muted);font-size:.9rem}  
    nav{display:flex;gap:12px;align-items:center}  
    nav button{background:transparent;border:1px solid rgba(255,255,255,0.04);padding:8px 12px;border-radius:8px;color:var(--text);cursor:pointer}  
    .main{display:grid;grid-template-columns:1fr 420px;gap:20px;margin-top:18px}  
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:18px;border-radius:12px;box-shadow:0 8px 30px rgba(2,6,23,0.6)}  
    .controls{display:flex;gap:12px;flex-wrap:wrap}  
    select,input{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px;border-radius:8px;color:var(--text);min-width:160px}  
    button.primary{background:var(--accent);border:none;padding:10px 14px;border-radius:8px;color:#042033;font-weight:700;cursor:pointer}  
    .list{margin-top:12px;max-height:360px;overflow:auto}  
    .model-row{display:flex;justify-content:space-between;padding:10px;border-radius:8px;margin-bottom:8px;background:rgba(255,255,255,0.01);align-items:center}  
    .muted{color:var(--muted);font-size:.9rem}  
    .compare-area{margin-top:12px}  
    table{width:100%;border-collapse:collapse}  
    th,td{padding:10px;border-bottom:1px solid rgba(255,255,255,0.03);text-align:left}  
    th{color:var(--muted);font-size:.9rem}  
    @media (max-width:980px){  
      .main{grid-template-columns:1fr; padding-bottom:40px}  
    }  
    .chip{padding:6px 8px;border-radius:999px;background:rgba(255,255,255,0.02);font-weight:600}  
    footer{margin-top:16px;color:var(--muted);font-size:.85rem;text-align:center}  
    .highlight{color:var(--accent);font-weight:700}  
    .yes{color:var(--success);font-weight:700}  
    .no{color:var(--danger);font-weight:700}  
  </style>  
</head>  
<body>  
  <div class="wrap">  
    <header>  
      <div class="brand">  
        <div class="logo" aria-hidden="true"></div>  
        <div>  
          <h1>HepiTek <span class="sub">— Telefon Karşılaştırma (demo)</span></h1>  
          <div class="muted">hepitek.hepi.site (görsel demo)</div>  
        </div>  
      </div>  
      <nav>  
        <button id="btnRefresh">Verileri Yenile</button>  
        <button id="btnHelp">Yardım</button>  
      </nav>  
    </header>  
  
    <div class="main">  
      <!-- Sol: Ara & Liste -->  
      <section class="card">  
        <div style="display:flex;justify-content:space-between;align-items:center">  
          <div>  
            <div class="chip">Koyu Tema</div>  
            <div style="margin-top:8px;font-weight:700">Marka / Model Seç</div>  
            <div class="muted" style="margin-top:4px">Samsung, iPhone, Xiaomi modelleri örnek veri ile yüklü.</div>  
          </div>  
          <div style="text-align:right">  
            <div class="muted">v1 — demo</div>  
            <div style="font-size:.85rem;margin-top:6px;color:var(--muted)">Not: Veri örnek JSON ile gömülü; istediğin gibi genişlet.</div>  
          </div>  
        </div>  
  
        <div style="margin-top:12px" class="controls">  
          <select id="brandFilter">  
            <option value="">Tüm Markalar</option>  
          </select>  
          <input id="modelSearch" placeholder="Model ara (ör: S24, 15 Pro, Redmi Note 12)"/>  
          <button class="primary" id="btnFilter">Filtrele</button>  
        </div>  
  
        <div class="list" id="modelList" style="margin-top:12px">  
          <!-- Modeller JS ile gelecek -->  
        </div>  
      </section>  
  
      <!-- Sağ: Karşılaştırma -->  
      <aside class="card">  
        <div style="display:flex;align-items:center;gap:12px;justify-content:space-between">  
          <div>  
            <div style="font-weight:700">Karşılaştır</div>  
            <div class="muted" style="margin-top:6px">İki modeli seçip özelliklerini karşılaştır.</div>  
          </div>  
          <div>  
            <div class="muted">Seçim: <span id="countSelected">0</span>/2</div>  
          </div>  
        </div>  
  
        <div style="margin-top:12px" class="controls">  
          <select id="selA"><option value="">Model A</option></select>  
          <select id="selB"><option value="">Model B</option></select>  
        </div>  
  
        <div style="margin-top:10px">  
          <button class="primary" id="btnCompare">Karşılaştır</button>  
        </div>  
  
        <div class="compare-area" id="compareArea" style="margin-top:12px">  
          <!-- Karşılaştırma tablosu gelecek -->  
        </div>  
  
        <div style="margin-top:12px;font-size:.85rem;color:var(--muted)">  
          Veri kaynağı: demo JSON (el ile girildi). Geliştirmede Google Sheets/JSON API bağlayabiliriz.  
        </div>  
      </aside>  
    </div>  
  
    <footer>  
      © <span id="year"></span> HepiTek — Demo. Gerçek subdomain sahibi değilsen "hepitek.hepi.site" sadece görsel gösterimdir.  
    </footer>  
  </div>  
  
  <script>  
    // ---------- Örnek veri (Samsung, Apple, Xiaomi) - genişletilebilir JSON ----------  
    const DATA = [  
      // Apple / iPhone örnekleri  
      {id:"iphone-15-pro", brand:"iPhone", model:"iPhone 15 Pro", release:"2023-09", screen:"6.3\" OLED", ram:"8 GB", storage:"128/256/512/1TB", camera:"48 MP (ana)", battery:"3279 mAh", os:"iOS", price:"~$999"},  
      {id:"iphone-15", brand:"iPhone", model:"iPhone 15", release:"2023-09", screen:"6.1\" OLED", ram:"6 GB", storage:"128/256/512", camera:"48 MP", battery:"3349 mAh", os:"iOS", price:"~$799"},  
      {id:"iphone-14-pro", brand:"iPhone", model:"iPhone 14 Pro", release:"2022-09", screen:"6.1\" OLED", ram:"6 GB", storage:"128/256/512/1TB", camera:"48 MP", battery:"3200 mAh", os:"iOS", price:"~$899"},  
      {id:"iphone-se-2022", brand:"iPhone", model:"iPhone SE (2022)", release:"2022-03", screen:"4.7\" LCD", ram:"4 GB", storage:"64/128/256", camera:"12 MP", battery:"2018 mAh", os:"iOS", price:"~$429"},  
      {id:"iphone-13", brand:"iPhone", model:"iPhone 13", release:"2021-09", screen:"6.1\" OLED", ram:"4 GB", storage:"128/256/512", camera:"12+12 MP", battery:"3240 mAh", os:"iOS", price:"~$699"},  
  
      // Samsung örnekleri  
      {id:"samsung-s24-ultra", brand:"Samsung", model:"Galaxy S24 Ultra", release:"2024-02", screen:"6.8\" AMOLED", ram:"12/16 GB", storage:"256/512/1TB", camera:"200 MP (ana)", battery:"5000 mAh", os:"Android (One UI)", price:"~$1199"},  
      {id:"samsung-s24", brand:"Samsung", model:"Galaxy S24", release:"2024-02", screen:"6.2\" AMOLED", ram:"8 GB", storage:"128/256/512", camera:"50 MP", battery:"3900 mAh", os:"Android (One UI)", price:"~$799"},  
      {id:"samsung-s23-ultra", brand:"Samsung", model:"Galaxy S23 Ultra", release:"2023-02", screen:"6.8\" AMOLED", ram:"12 GB", storage:"256/512/1TB", camera:"200 MP", battery:"5000 mAh", os:"Android (One UI)", price:"~$1199"},  
      {id:"samsung-a54", brand:"Samsung", model:"Galaxy A54", release:"2023-03", screen:"6.4\" AMOLED", ram:"6/8 GB", storage:"128/256", camera:"50 MP", battery:"5000 mAh", os:"Android (One UI)", price:"~$449"},  
      {id:"samsung-note20", brand:"Samsung", model:"Galaxy Note20", release:"2020-08", screen:"6.7\" AMOLED", ram:"8 GB", storage:"128/256", camera:"12+64+12 MP", battery:"4300 mAh", os:"Android", price:"~$999"},  
  
      // Xiaomi örnekleri  
      {id:"xiaomi-14-pro", brand:"Xiaomi", model:"Xiaomi 14 Pro", release:"2024-01", screen:"6.7\" AMOLED", ram:"12/16 GB", storage:"256/512/1TB", camera:"50 MP (lüks ortak)", battery:"4900 mAh", os:"Android (MIUI)", price:"~$999"},  
      {id:"xiaomi-13-pro", brand:"Xiaomi", model:"Xiaomi 13 Pro", release:"2023-12", screen:"6.73\" AMOLED", ram:"12 GB", storage:"256/512", camera:"50 MP", battery:"4820 mAh", os:"Android (MIUI)", price:"~$899"},  
      {id:"xiaomi-redmi-note-12", brand:"Xiaomi", model:"Redmi Note 12", release:"2023-02", screen:"6.67\" AMOLED", ram:"4/6/8 GB", storage:"64/128/256", camera:"48 MP", battery:"5000 mAh", os:"Android (MIUI)", price:"~$249"},  
      {id:"xiaomi-12t", brand:"Xiaomi", model:"Xiaomi 12T", release:"2022-10", screen:"6.67\" AMOLED", ram:"8 GB", storage:"128/256", camera:"108 MP", battery:"5000 mAh", os:"Android (MIUI)", price:"~$549"},  
      {id:"xiaomi-redmi-11", brand:"Xiaomi", model:"Redmi 11", release:"2023-04", screen:"6.5\" LCD", ram:"4 GB", storage:"64/128", camera:"50 MP", battery:"5000 mAh", os:"Android (MIUI)", price:"~$149"},  
  
      // Ek örnek (eski/orta seviye)  
      {id:"samsung-m32", brand:"Samsung", model:"Galaxy M32", release:"2021-06", screen:"6.4\" Super AMOLED", ram:"4/6 GB", storage:"64/128", camera:"64 MP", battery:"6000 mAh", os:"Android", price:"~$199"},  
      {id:"iphone-12", brand:"iPhone", model:"iPhone 12", release:"2020-10", screen:"6.1\" OLED", ram:"4 GB", storage:"64/128/256", camera:"12+12 MP", battery:"2815 mAh", os:"iOS", price:"~$599"},  
      {id:"xiaomi-note-11-pro", brand:"Xiaomi", model:"Redmi Note 11 Pro", release:"2022-03", screen:"6.67\" AMOLED", ram:"6/8 GB", storage:"64/128/256", camera:"108 MP", battery:"5000 mAh", os:"Android", price:"~$279"}  
    ];  
  
    // ---------- Uygulama Mantığı ----------  
    const brandFilter = document.getElementById('brandFilter');  
    const modelList = document.getElementById('modelList');  
    const modelSearch = document.getElementById('modelSearch');  
    const btnFilter = document.getElementById('btnFilter');  
    const selA = document.getElementById('selA'), selB = document.getElementById('selB');  
    const btnCompare = document.getElementById('btnCompare');  
    const compareArea = document.getElementById('compareArea');  
    const countSelected = document.getElementById('countSelected');  
  
    // Init year  
    document.getElementById('year').textContent = new Date().getFullYear();  
  
    // Marka listesini çıkart  
    const brands = [...new Set(DATA.map(d => d.brand))].sort();  
    brands.forEach(b => {  
      const o = document.createElement('option'); o.value = b; o.textContent = b; brandFilter.appendChild(o);  
    });  
  
    function renderList(filterBrand = "", q = "") {  
      modelList.innerHTML = "";  
      const qLow = q.trim().toLowerCase();  
      const items = DATA.filter(d => {  
        if (filterBrand && d.brand !== filterBrand) return false;  
        if (!qLow) return true;  
        return (d.model + " " + d.brand).toLowerCase().includes(qLow);  
      }).sort((a,b)=> a.brand.localeCompare(b.brand) || a.model.localeCompare(b.model));  
  
      if(items.length === 0){  
        modelList.innerHTML = '<div class="muted" style="padding:10px">Aramaya uygun model bulunamadı.</div>';  
        return;  
      }  
  
      items.forEach(d => {  
        const row = document.createElement('div'); row.className = 'model-row';  
        row.innerHTML = `<div><div style="font-weight:700">${d.model}</div><div class="muted">${d.brand} • ${d.release} • ${d.screen}</div></div>  
                         <div style="display:flex;gap:8px;align-items:center">  
                            <div class="muted" style="min-width:90px;text-align:right">${d.price}</div>  
                            <button data-id="${d.id}" class="selBtn">Seç</button>  
                         </div>`;  
        modelList.appendChild(row);  
      });  
  
      // Seç butonlarına event  
      document.querySelectorAll('.selBtn').forEach(btn=>{  
        btn.addEventListener('click', e=>{  
          const id = e.currentTarget.dataset.id;  
          toggleSelection(id);  
        });  
      });  
    }  
  
    // Seçim yönetimi (2 model seçilebilsin)  
    let selected = [];  
    function toggleSelection(id){  
      const idx = selected.indexOf(id);  
      if(idx !== -1){  
        selected.splice(idx,1);  
      } else {  
        if(selected.length >= 2){ alert('En fazla 2 model seçebilirsin.'); return; }  
        selected.push(id);  
      }  
      updateSelectedUI();  
    }  
  
    function updateSelectedUI(){  
      countSelected.textContent = selected.length;  
      // Doldur selects  
      [selA, selB].forEach(s => {  
        s.innerHTML = '<option value="">Model seç</option>';  
      });  
      DATA.forEach(d=>{  
        const optA = document.createElement('option'); optA.value = d.id; optA.textContent = d.brand + " " + d.model;  
        const optB = optA.cloneNode(true);  
        selA.appendChild(optA); selB.appendChild(optB);  
      });  
      if(selected[0]) selA.value = selected[0];  
      if(selected[1]) selB.value = selected[1];  
    }  
  
    // Karşılaştırma fonksiyonu  
    function compareModels(idA, idB){  
      compareArea.innerHTML = '';  
      if(!idA || !idB || idA === idB){  
        compareArea.innerHTML = '<div class="muted">Lütfen farklı iki model seçin.</div>';  
        return;  
      }  
      const A = DATA.find(d=>d.id===idA);  
      const B = DATA.find(d=>d.id===idB);  
      if(!A || !B) { compareArea.innerHTML = '<div class="muted">Seçilen model bulunamadı.</div>'; return; }  
  
      const rows = [  
        ['Marka', A.brand, B.brand],  
        ['Model', A.model, B.model],  
        ['Çıkış', A.release || '-', B.release || '-'],  
        ['Ekran', A.screen || '-', B.screen || '-'],  
        ['RAM', A.ram || '-', B.ram || '-'],  
        ['Depolama', A.storage || '-', B.storage || '-'],  
        ['Kamera (ana)', A.camera || '-', B.camera || '-'],  
        ['Pil', A.battery || '-', B.battery || '-'],  
        ['İşletim Sistemi', A.os || '-', B.os || '-'],  
        ['Fiyat (Yaklaşık)', A.price || '-', B.price || '-']  
      ];  
  
      let html = '<table><thead><tr><th></th><th>'+A.brand+' '+A.model+'</th><th>'+B.brand+' '+B.model+'</th></tr></thead><tbody>';  
      rows.forEach(r=>{  
        html += `<tr><th>${r[0]}</th><td>${r[1]}</td><td>${r[2]}</td></tr>`;  
      });  
      html += '</tbody></table>';  
      compareArea.innerHTML = html;  
    }  
  
    // Events  
    btnFilter.addEventListener('click', ()=> {  
      renderList(brandFilter.value, modelSearch.value);  
    });  
  
    document.getElementById('btnCompare').addEventListener('click', ()=>{  
      const a = selA.value, b = selB.value;  
      compareModels(a,b);  
    });  
  
    // Dropdown ile manuel seçersin, seçme butonu da seçiyor  
    selA.addEventListener('change', e=>{  
      const id = e.target.value;  
      if(!id){ selected = selected.filter(x => x !== id); updateSelectedUI(); return; }  
      if(!selected.includes(id)){  
        if(selected.length >= 2){  
          alert('En fazla 2 model seçebilirsin.');  
          e.target.value = '';  
          return;  
        }  
        selected.push(id);  
      }  
      updateSelectedUI();  
    });  
    selB.addEventListener('change', e=>{  
      const id = e.target.value;  
      if(!id){ selected = selected.filter(x => x !== id); updateSelectedUI(); return; }  
      if(!selected.includes(id)){  
        if(selected.length >= 2){  
          alert('En fazla 2 model seçebilirsin.');  
          e.target.value = '';  
          return;  
        }  
        selected.push(id);  
      }  
      updateSelectedUI();  
    });  
  
    // Başlangıç render  
    renderList();  
    updateSelectedUI();  
  
    // Yardım / Refresh (örnek)  
    document.getElementById('btnHelp').addEventListener('click', ()=>{  
      alert('Demo: Listedeki modeller örnek amaçlıdır. Yeni model eklemek için index.html içindeki DATA dizisine model objesi ekleyebilirsin. Detaylar için adımları oku.');  
    });  
    document.getElementById('btnRefresh').addEventListener('click', ()=> renderList(brandFilter.value, modelSearch.value));  
  </script>  
</body>  
</html>  
