<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>ตัวคำนวณภาษีรายปี (ไทย)</title>
  <style>
    :root{--gap:14px;--radius:14px}
    *{box-sizing:border-box;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue","Noto Sans Thai",sans-serif}
    body{margin:0;background:#0f172a;color:#e5e7eb}
    header{padding:24px 20px;border-bottom:1px solid #1f2937;position:sticky;top:0;background:#0f172a}
    header h1{margin:0;font-size:1.4rem}
    .wrap{display:grid;grid-template-columns:1fr 1fr;gap:var(--gap);padding:20px;max-width:1200px;margin:auto}
    .card{background:#111827;border:1px solid #1f2937;border-radius:var(--radius);padding:18px}
    .card h2{margin:0 0 10px;font-size:1.05rem;color:#f3f4f6}
    label{display:block;margin:12px 0 6px}
    input,select{width:100%;padding:12px;border-radius:10px;border:1px solid #374151;background:#0b1220;color:#e5e7eb}
    .row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    .muted{opacity:.8;font-size:.9rem}
    .btn{display:inline-block;margin-top:12px;padding:12px 14px;border-radius:12px;border:1px solid #374151;background:#1f2937;color:#e5e7eb;cursor:pointer}
    .btn.primary{background:#3b82f6;border-color:#3b82f6;color:white}
    .total{font-size:1.6rem;margin:8px 0 0}
    table{width:100%;border-collapse:collapse;margin-top:10px}
    th,td{border-bottom:1px solid #1f2937;padding:10px;text-align:right}
    th:first-child,td:first-child{text-align:left}
    .badge{display:inline-block;padding:4px 8px;border-radius:999px;background:#1f2937;border:1px solid #374151;font-size:.8rem}
    details{border-top:1px dashed #374151;margin-top:12px;padding-top:10px}
    footer{padding:20px;color:#cbd5e1;font-size:.9rem;max-width:1200px;margin:10px auto 40px}
    @media (max-width:900px){.wrap{grid-template-columns:1fr}}
  </style>
</head>
<body>
<header>
  <h1>🧮 ตัวคำนวณภาษีเงินได้บุคคลธรรมดา (ไทย) — รายปี</h1>
  <div class="muted">ปรับค่าลดหย่อน/ขั้นภาษีได้เอง • ค่าเริ่มต้นตามเกณฑ์ปัจจุบัน</div>
</header>

<div class="wrap">
  <section class="card">
    <h2>1) ข้อมูลรายได้ & ค่าลดหย่อน</h2>

    <label>ประเภทเงินได้หลัก</label>
    <select id="incomeType">
      <option value="employment">เงินเดือน/ค่าจ้าง (มาตรา 40(1))</option>
      <option value="other">อื่นๆ (คำนวณจาก “เงินได้พึงประเมินหลังหักค่าใช้จ่าย” โดยตรง)</option>
    </select>

    <div class="row">
      <div>
        <label>เงินได้ทั้งปี (บาท)</label>
        <input id="annualIncome" type="number" min="0" step="100" value="600000" />
      </div>
      <div>
        <label>เงินได้สุทธิจากประเภทอื่น (ถ้ามี, หลังหักค่าใช้จ่ายแล้ว) (บาท)</label>
        <input id="otherNetIncome" type="number" min="0" step="100" value="0" />
      </div>
    </div>

    <details>
      <summary>ตัวเลือกค่าใช้จ่าย/สวัสดิการสำหรับเงินเดือน</summary>
      <div class="row">
        <div>
          <label>ใช้ “ค่าใช้จ่าย” เงินเดือน 50% (เพดาน 100,000)</label>
          <select id="useEmploymentExpense">
            <option value="yes">ใช่ (ค่าเริ่มต้น)</option>
            <option value="no">ไม่ใช้</option>
          </select>
        </div>
        <div>
          <label>ประกันสังคม (ทั้งปี, เพดาน 9,000)</label>
          <input id="ssf" type="number" min="0" step="1" value="9000" />
        </div>
      </div>
    </details>

    <details open>
      <summary>ค่าลดหย่อนส่วนบุคคล/ครอบครัว</summary>
      <div class="row">
        <div>
          <label>ผู้มีเงินได้ (ปกติ 60,000)</label>
          <input id="personalAllowance" type="number" min="0" step="100" value="60000" />
        </div>
        <div>
          <label>คู่สมรส (ถ้าเงื่อนไขเข้าเกณฑ์, 60,000)</label>
          <input id="spouseAllowance" type="number" min="0" step="100" value="0" />
        </div>
      </div>
      <div class="row">
        <div>
          <label>จำนวนบุตรที่ขอหัก (ต่อคน 30,000)</label>
          <input id="numChildren" type="number" min="0" step="1" value="0" />
        </div>
        <div>
          <label>ค่าลดหย่อนบุตรรวม (คำนวณอัตโนมัติ)</label>
          <input id="childAllowance" type="number" min="0" step="100" value="0" disabled />
        </div>
      </div>
    </details>

    <details>
      <summary>การออม/ประกัน/บริจาค & อื่นๆ</summary>
      <div class="row">
        <div>
          <label>กองทุนสำรองเลี้ยงชีพ/กบข./RMF/กองทุนรวมเพื่อการเลี้ยงชีพ (รวม) *</label>
          <input id="pf" type="number" min="0" step="100" value="0" />
        </div>
        <div>
          <label>เบี้ยประกันชีวิต (ทั่วไป) *</label>
          <input id="lifeIns" type="number" min="0" step="100" value="0" />
        </div>
      </div>
      <div class="row">
        <div>
          <label>บริจาค (หักได้ตามเกณฑ์แต่ไม่เกินเพดานที่กฎหมายกำหนด) *</label>
          <input id="donation" type="number" min="0" step="100" value="0" />
        </div>
        <div>
          <label>อื่นๆ (หักได้) *</label>
          <input id="otherDeduct" type="number" min="0" step="100" value="0" />
        </div>
      </div>
      <div class="muted">* เครื่องมือนี้ไม่ตรวจเพดานยิบย่อยอัตโนมัติทุกกรณี—ใส่เป็นจำนวนที่ “เข้าเกณฑ์แล้ว” เพื่อความแม่นยำ</div>
    </details>

    <details>
      <summary>ปรับขั้นภาษี (ถ้าต้องการ)</summary>
      <div id="brackets"></div>
      <button class="btn" id="addBracket">+ เพิ่มขั้น</button>
    </details>

    <button class="btn primary" id="calcBtn">คำนวณภาษี</button>
  </section>

  <section class="card">
    <h2>2) ผลลัพธ์</h2>
    <div class="muted">สรุปภาพรวม</div>
    <div id="summary"></div>

    <h2 style="margin-top:18px">3) แตกยอดภาษีรายขั้น</h2>
    <div id="tableWrap"></div>

    <details>
      <summary>สูตร/วิธีคิดโดยย่อ</summary>
      <ol class="muted">
        <li>ถ้าเลือก “เงินเดือน”: หัก <span class="badge">ค่าใช้จ่าย 50% (เพดาน 100,000)</span> จากเงินเดือนทั้งปี</li>
        <li>รวมเงินได้สุทธิประเภทอื่น (ถ้ามี)</li>
        <li>หักค่าลดหย่อนทั้งหมด → ได้ “เงินได้สุทธิ”</li>
        <li>คำนวณภาษีแบบขั้นก้าวหน้าตามตารางขั้นภาษีด้านบน</li>
      </ol>
    </details>
  </section>
</div>

<footer>
  <div><strong>หมายเหตุสำคัญ:</strong> อัตราภาษีและเพดานลดหย่อนอาจมีการปรับเปลี่ยนในแต่ละปี โปรดตรวจสอบประกาศ/คำอธิบายของกรมสรรพากรก่อนยื่นจริง เครื่องมือนี้มีไว้ช่วยคำนวณเบื้องต้นและให้คุณปรับตัวเลขได้เอง</div>
  <div style="margin-top:8px" class="muted">
    อ้างอิงอัตราก้าวหน้าและ “ค่าใช้จ่าย 50% (เพดาน 100,000)” จากสรุปภาษีที่อัปเดตล่าสุดโดย PwC/Forvis Mazars ณ ปี 2024–2025.  [oai_citation:2‡taxsummaries.pwc.com](https://taxsummaries.pwc.com/thailand/individual/taxes-on-personal-income?utm_source=chatgpt.com) [oai_citation:3‡forvismazars.com](https://www.forvismazars.com/th/en/insights/doing-business-in-thailand/payroll/personal-income-tax?utm_source=chatgpt.com)
  </div>
</footer>

<script>
  // --- default Thai PIT brackets (สามารถแก้ได้ใน UI) ---
  // รูปแบบ: [{upTo: จำนวนบาท, rate: อัตราเป็นทศนิยม}]
  let defaultBrackets = [
    { upTo: 150000, rate: 0.00 },
    { upTo: 300000, rate: 0.05 },
    { upTo: 500000, rate: 0.10 },
    { upTo: 750000, rate: 0.15 },
    { upTo: 1000000, rate: 0.20 },
    { upTo: 2000000, rate: 0.25 },
    { upTo: 5000000, rate: 0.30 },
    { upTo: Infinity, rate: 0.35 },
  ];

  // --- helpers ---
  const fmt = n => n.toLocaleString('th-TH', {maximumFractionDigits:0});
  const el = id => document.getElementById(id);

  // render brackets editor
  function renderBrackets() {
    const holder = el('brackets');
    holder.innerHTML = '';
    defaultBrackets.forEach((b, i) => {
      const row = document.createElement('div');
      row.className = 'row';
      const u = document.createElement('div');
      const r = document.createElement('div');
      u.innerHTML = `<label>เพดานขั้นที่ ${i+1} (บาท, ใช้ Infinity เป็น "ไม่จำกัด")</label>
        <input data-idx="${i}" data-k="upTo" type="text" value="${b.upTo === Infinity ? 'Infinity' : b.upTo}" />`;
      r.innerHTML = `<label>อัตรา (%) ขั้นที่ ${i+1}</label>
        <input data-idx="${i}" data-k="rate" type="number" min="0" max="100" step="0.01" value="${(b.rate*100).toFixed(2)}" />`;
      row.appendChild(u); row.appendChild(r);
      holder.appendChild(row);
    });
    holder.querySelectorAll('input').forEach(inp=>{
      inp.addEventListener('input', e=>{
        const idx = +e.target.dataset.idx;
        const k = e.target.dataset.k;
        let v = e.target.value.trim();
        if (k==='upTo') defaultBrackets[idx].upTo = (v.toLowerCase()==='infinity') ? Infinity : Number(v||0);
        if (k==='rate') defaultBrackets[idx].rate = Number(v||0)/100;
      });
    });
  }

  function calcTax(taxable, brackets){
    let remain = taxable;
    let prev = 0;
    const lines = [];
    let total = 0;
    for (const b of brackets){
      const cap = b.upTo;
      const inBand = Math.max(0, Math.min(remain, (cap===Infinity? remain : cap - prev)));
      const tax = inBand * b.rate;
      lines.push({
        band: `${prev===0?0:prev+1}–${cap===Infinity? '∞' : fmt(cap)}`,
        base: inBand,
        rate: b.rate,
        tax
      });
      total += tax;
      remain -= inBand;
      prev = (cap===Infinity)? prev+inBand : cap;
      if (remain<=0) break;
    }
    return {total, lines};
  }

  function recalc(){
    // Inputs
    const type = el('incomeType').value;
    const annualIncome = Number(el('annualIncome').value||0);
    const otherNet = Number(el('otherNetIncome').value||0);
    const useExp = el('useEmploymentExpense').value === 'yes';
    const ssf = Math.min(9000, Math.max(0, Number(el('ssf').value||0)));

    const personal = Number(el('personalAllowance').value||0);
    const spouse = Number(el('spouseAllowance').value||0);
    const numChildren = Math.max(0, Number(el('numChildren').value||0));
    const child = numChildren * 30000;
    el('childAllowance').value = child.toFixed(0);

    const pf = Number(el('pf').value||0);
    const lifeIns = Number(el('lifeIns').value||0);
    const donation = Number(el('donation').value||0);
    const otherDed = Number(el('otherDed').value||0);

    // Assessable income
    let assessEmployment = (type==='employment') ? annualIncome : 0;
    let employmentExpense = 0;
    if (type==='employment' && useExp){
      employmentExpense = Math.min(100000, assessEmployment * 0.5);
    }
    const assessAfterExpense = assessEmployment - employmentExpense;

    const assessable = Math.max(0, assessAfterExpense) + otherNet;

    // Deductions (user-responsible caps aside from SSF/expense above)
    let deductions = personal + spouse + child + ssf + pf + lifeIns + donation + otherDed;

    // Taxable income
    let taxable = Math.max(0, assessable - deductions);

    // Calculate tax by brackets
    const { total, lines } = calcTax(taxable, defaultBrackets);

    // Effective rate
    const effective = (assessable>0) ? (total/assessable) : 0;

    // Render summary
    el('summary').innerHTML = `
      <div class="row">
        <div class="card" style="background:#0b1220;border-color:#1e293b">
          <div class="muted">เงินได้หลังหักค่าใช้จ่าย</div>
          <div class="total">${fmt(assessAfterExpense)}</div>
        </div>
        <div class="card" style="background:#0b1220;border-color:#1e293b">
          <div class="muted">เงินได้พึงประเมินรวม</div>
          <div class="total">${fmt(assessable)}</div>
        </div>
      </div>
      <div class="row">
        <div class="card" style="background:#0b1220;border-color:#1e293b">
          <div class="muted">ค่าลดหย่อนรวม</div>
          <div class="total">− ${fmt(deductions)}</div>
        </div>
        <div class="card" style="background:#0b1220;border-color:#1e293b">
          <div class="muted">เงินได้สุทธิ (ใช้คำนวณภาษี)</div>
          <div class="total">${fmt(taxable)}</div>
        </div>
      </div>
      <div class="card" style="background:#0b1220;border-color:#1e293b">
        <div class="muted">ภาษีที่ต้องชำระ (ก่อนเครดิต/ภาษีหัก ณ ที่จ่าย)</div>
        <div class="total">= <strong>${fmt(Math.round(total))} บาท</strong> <span class="badge">อัตราเฉลี่ย ~ ${(effective*100).toFixed(2)}%</span></div>
      </div>
    `;

    // Render table
    const tbl = document.createElement('table');
    tbl.innerHTML = `
      <thead>
        <tr><th>ช่วงเงินได้สุทธิ (บาท)</th><th>เงินได้ในช่วง</th><th>อัตรา</th><th>ภาษีในช่วง</th></tr>
      </thead>
      <tbody>
        ${lines.map(l=>`
          <tr>
            <td>${l.band}</td>
            <td>${fmt(Math.round(l.base))}</td>
            <td>${(l.rate*100).toFixed(2)}%</td>
            <td>${fmt(Math.round(l.tax))}</td>
          </tr>
        `).join('')}
        <tr><td colspan="3"><strong>รวมภาษี</strong></td><td><strong>${fmt(Math.round(total))}</strong></td></tr>
      </tbody>
    `;
    const wrap = el('tableWrap');
    wrap.innerHTML = '';
    wrap.appendChild(tbl);
  }

  el('calcBtn').addEventListener('click', recalc);
  el('addBracket').addEventListener('click', ()=>{
    defaultBrackets.splice(defaultBrackets.length-1, 0, {upTo: 7000000, rate: 0.35});
    renderBrackets();
  });

  // initial render
  renderBrackets();
  recalc();
</script>
</body>
</html>
