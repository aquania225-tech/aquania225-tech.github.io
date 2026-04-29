# aquania225-tech.github.io
 Monthly Budget Tracker A lightweight, mobile-friendly personal finance web app built with vanilla HTML, CSS, and JavaScript. Track your monthly allowance and expenses across 15 categories, with automatic carry-over of leftover balance to the next month. Features a live progress bar, status alerts, and a full-year overview
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#0f0f0f">
<title>Budget Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0f0f0f;
    --surface: #1a1a1a;
    --surface2: #242424;
    --surface3: #2e2e2e;
    --border: rgba(255,255,255,0.08);
    --border2: rgba(255,255,255,0.14);
    --text: #f0f0f0;
    --text2: #888;
    --text3: #555;
    --accent: #6ee7b7;
    --accent-dim: rgba(110,231,183,0.12);
    --red: #f87171;
    --red-dim: rgba(248,113,113,0.12);
    --amber: #fbbf24;
    --amber-dim: rgba(251,191,36,0.12);
    --blue: #60a5fa;
    --blue-dim: rgba(96,165,250,0.12);
    --radius: 16px;
    --radius-sm: 10px;
    --font: 'DM Sans', sans-serif;
    --mono: 'DM Mono', monospace;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  html, body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font);
    font-size: 15px;
    min-height: 100dvh;
    overflow-x: hidden;
  }

  .app {
    max-width: 480px;
    margin: 0 auto;
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
  }

  /* Header */
  .header {
    padding: 56px 20px 20px;
    background: linear-gradient(180deg, #141414 0%, var(--bg) 100%);
    position: sticky;
    top: 0;
    z-index: 10;
  }

  .header-top {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    margin-bottom: 20px;
  }

  .app-title {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: .12em;
    text-transform: uppercase;
    color: var(--text3);
    margin-bottom: 4px;
  }

  .month-name {
    font-size: 28px;
    font-weight: 600;
    color: var(--text);
    line-height: 1;
  }

  .view-toggle {
    display: flex;
    background: var(--surface);
    border-radius: var(--radius-sm);
    padding: 3px;
    gap: 2px;
    border: 1px solid var(--border);
  }

  .view-btn {
    padding: 6px 12px;
    border-radius: 8px;
    border: none;
    background: transparent;
    color: var(--text2);
    font-family: var(--font);
    font-size: 12px;
    font-weight: 500;
    cursor: pointer;
    transition: all .2s;
  }

  .view-btn.active {
    background: var(--surface3);
    color: var(--text);
  }

  /* Month tabs */
  .month-scroll {
    display: flex;
    gap: 6px;
    overflow-x: auto;
    padding-bottom: 2px;
    scrollbar-width: none;
  }
  .month-scroll::-webkit-scrollbar { display: none; }

  .month-tab {
    flex: 0 0 auto;
    padding: 6px 14px;
    border-radius: 99px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--text2);
    font-family: var(--font);
    font-size: 12px;
    font-weight: 500;
    cursor: pointer;
    transition: all .2s;
    white-space: nowrap;
  }

  .month-tab.active {
    background: var(--text);
    color: var(--bg);
    border-color: var(--text);
  }

  .month-tab.has-data { color: var(--accent); border-color: rgba(110,231,183,0.3); }
  .month-tab.has-data.active { background: var(--text); color: var(--bg); border-color: var(--text); }

  /* Main content */
  .content {
    flex: 1;
    padding: 16px 20px 100px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  /* Status banner */
  .banner {
    border-radius: var(--radius);
    padding: 14px 16px;
    display: flex;
    align-items: center;
    gap: 12px;
    border: 1px solid transparent;
    transition: all .3s;
  }

  .banner.neutral { background: var(--surface); border-color: var(--border); }
  .banner.good { background: var(--accent-dim); border-color: rgba(110,231,183,0.25); }
  .banner.warn { background: var(--amber-dim); border-color: rgba(251,191,36,0.25); }
  .banner.bad { background: var(--red-dim); border-color: rgba(248,113,113,0.25); }

  .banner-icon { font-size: 20px; line-height: 1; flex: 0 0 auto; }
  .banner-text { font-size: 13px; font-weight: 500; line-height: 1.4; }
  .banner.good .banner-text { color: var(--accent); }
  .banner.warn .banner-text { color: var(--amber); }
  .banner.bad .banner-text { color: var(--red); }
  .banner.neutral .banner-text { color: var(--text2); }

  /* Big stats */
  .big-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .big-stat {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px;
  }

  .big-stat.full { grid-column: 1 / -1; }

  .big-stat-label {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: .06em;
    text-transform: uppercase;
    color: var(--text3);
    margin-bottom: 6px;
  }

  .big-stat-val {
    font-family: var(--mono);
    font-size: 22px;
    font-weight: 500;
    color: var(--text);
  }

  .big-stat-val.green { color: var(--accent); }
  .big-stat-val.red { color: var(--red); }

  /* Progress bar */
  .prog-wrap { margin-top: 10px; }
  .prog-bg { height: 6px; background: var(--surface3); border-radius: 99px; overflow: hidden; }
  .prog-fill { height: 100%; border-radius: 99px; transition: width .5s cubic-bezier(.4,0,.2,1), background .3s; }
  .prog-labels { display: flex; justify-content: space-between; margin-top: 6px; }
  .prog-labels span { font-size: 11px; color: var(--text3); font-family: var(--mono); }

  /* Card */
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
  }

  .card-header {
    padding: 14px 16px 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid var(--border);
  }

  .card-title {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: .1em;
    text-transform: uppercase;
    color: var(--text3);
  }

  /* Budget inputs */
  .budget-rows { padding: 4px 0; }

  .budget-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    gap: 12px;
  }

  .budget-row:last-child { border-bottom: none; }

  .budget-row-label {
    font-size: 13px;
    color: var(--text2);
    flex: 1;
  }

  .budget-input {
    background: var(--surface2);
    border: 1px solid var(--border2);
    border-radius: var(--radius-sm);
    color: var(--text);
    font-family: var(--mono);
    font-size: 14px;
    font-weight: 500;
    padding: 8px 12px;
    width: 130px;
    text-align: right;
    outline: none;
    transition: border-color .2s;
    -moz-appearance: textfield;
  }

  .budget-input::-webkit-inner-spin-button,
  .budget-input::-webkit-outer-spin-button { -webkit-appearance: none; }
  .budget-input:focus { border-color: var(--accent); }

  .budget-computed {
    font-family: var(--mono);
    font-size: 14px;
    font-weight: 500;
    color: var(--text);
    width: 130px;
    text-align: right;
  }

  .budget-computed.carry { color: var(--accent); }

  .budget-row.total {
    background: var(--surface2);
    border-top: 1px solid var(--border);
  }

  .budget-row.total .budget-row-label { font-weight: 600; color: var(--text); }
  .budget-row.total .budget-computed { font-size: 16px; color: var(--text); }

  /* Expense list */
  .exp-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 16px;
    border-bottom: 1px solid var(--border);
    transition: background .15s;
  }

  .exp-item:last-child { border-bottom: none; }
  .exp-item:active { background: var(--surface2); }

  .exp-icon { font-size: 18px; width: 28px; text-align: center; flex: 0 0 auto; }
  .exp-name { flex: 1; font-size: 13px; color: var(--text2); }

  .exp-bar-track {
    width: 36px;
    height: 3px;
    background: var(--surface3);
    border-radius: 99px;
    overflow: hidden;
    flex: 0 0 auto;
  }

  .exp-bar-fill { height: 100%; border-radius: 99px; background: var(--accent); transition: width .3s; }

  .exp-input {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    color: var(--text);
    font-family: var(--mono);
    font-size: 13px;
    font-weight: 500;
    padding: 6px 10px;
    width: 100px;
    text-align: right;
    outline: none;
    transition: border-color .2s;
    flex: 0 0 auto;
    -moz-appearance: textfield;
  }

  .exp-input::-webkit-inner-spin-button,
  .exp-input::-webkit-outer-spin-button { -webkit-appearance: none; }
  .exp-input:focus { border-color: var(--accent); }
  .exp-input.has-val { color: var(--accent); border-color: rgba(110,231,183,0.3); }

  /* Year overview */
  .year-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }

  .year-cell {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    padding: 12px;
    cursor: pointer;
    transition: all .2s;
  }

  .year-cell:active { background: var(--surface2); }
  .year-cell.active { border-color: var(--accent); }

  .year-cell-month { font-size: 11px; color: var(--text3); font-weight: 500; letter-spacing: .05em; margin-bottom: 6px; text-transform: uppercase; }

  .year-dot {
    width: 6px; height: 6px; border-radius: 50%;
    display: inline-block; margin-right: 5px;
    background: var(--surface3);
  }

  .year-dot.ok { background: var(--accent); }
  .year-dot.over { background: var(--red); }

  .year-cell-val { font-family: var(--mono); font-size: 12px; font-weight: 500; }
  .year-cell-val.ok { color: var(--accent); }
  .year-cell-val.over { color: var(--red); }
  .year-cell-val.empty { color: var(--text3); }

  .year-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 8px; }

  .year-stat {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    padding: 12px;
  }

  .year-stat-label { font-size: 10px; font-weight: 600; letter-spacing: .08em; text-transform: uppercase; color: var(--text3); margin-bottom: 4px; }
  .year-stat-val { font-family: var(--mono); font-size: 13px; font-weight: 500; color: var(--text); }
  .year-stat-val.green { color: var(--accent); }
  .year-stat-val.red { color: var(--red); }
</style>
</head>
<body>

<div class="app">
  <div class="header">
    <div class="header-top">
      <div>
        <div class="app-title">Budget tracker</div>
        <div class="month-name" id="month-display">January</div>
      </div>
      <div class="view-toggle">
        <button class="view-btn active" id="btn-month" onclick="setView('month')">Monthly</button>
        <button class="view-btn" id="btn-year" onclick="setView('year')">Overview</button>
      </div>
    </div>
    <div class="month-scroll" id="month-tabs"></div>
  </div>

  <div class="content" id="view-month">
    <div class="banner neutral" id="banner">
      <span class="banner-icon">💡</span>
      <span class="banner-text" id="banner-text">Enter your budget to get started.</span>
    </div>

    <div class="big-stats">
      <div class="big-stat">
        <div class="big-stat-label">Budget</div>
        <div class="big-stat-val" id="s-budget">₱0</div>
      </div>
      <div class="big-stat">
        <div class="big-stat-label">Spent</div>
        <div class="big-stat-val" id="s-spent">₱0</div>
      </div>
      <div class="big-stat full">
        <div class="big-stat-label">Remaining</div>
        <div class="big-stat-val" id="s-remain">₱0</div>
        <div class="prog-wrap">
          <div class="prog-bg"><div class="prog-fill" id="prog" style="width:0%;background:var(--accent)"></div></div>
          <div class="prog-labels"><span id="prog-pct">0%</span><span id="prog-left">₱0 left</span></div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header"><span class="card-title">Budget setup</span></div>
      <div class="budget-rows">
        <div class="budget-row">
          <span class="budget-row-label">New allowance (₱)</span>
          <input class="budget-input" type="number" id="inp-allowance" min="0" placeholder="0.00" oninput="onAllowance()">
        </div>
        <div class="budget-row">
          <span class="budget-row-label">Carry-over from last month</span>
          <span class="budget-computed carry" id="carry-val">₱0.00</span>
        </div>
        <div class="budget-row total">
          <span class="budget-row-label">Total starting budget</span>
          <span class="budget-computed" id="total-val">₱0.00</span>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header"><span class="card-title">Expenses</span></div>
      <div id="exp-list"></div>
    </div>
  </div>

  <div class="content" id="view-year" style="display:none">
    <div class="year-grid" id="year-grid"></div>
    <div class="year-stats">
      <div class="year-stat"><div class="year-stat-label">Budgeted</div><div class="year-stat-val" id="y-budget">₱0</div></div>
      <div class="year-stat"><div class="year-stat-label">Spent</div><div class="year-stat-val" id="y-spent">₱0</div></div>
      <div class="year-stat"><div class="year-stat-label">Net</div><div class="year-stat-val" id="y-net">₱0</div></div>
    </div>
  </div>
</div>

<script>
const MONTHS = ["January","February","March","April","May","June","July","August","September","October","November","December"];
const CATS = [
  {icon:"🍔",name:"Food & dining"},
  {icon:"🚌",name:"Transportation"},
  {icon:"🏠",name:"Rent / housing"},
  {icon:"💡",name:"Utilities"},
  {icon:"📱",name:"Phone / internet"},
  {icon:"🎓",name:"Education"},
  {icon:"🏥",name:"Health & medical"},
  {icon:"👗",name:"Clothing"},
  {icon:"🎬",name:"Entertainment"},
  {icon:"🛒",name:"Groceries"},
  {icon:"💳",name:"Subscriptions"},
  {icon:"🎁",name:"Gifts / donations"},
  {icon:"✈️",name:"Travel"},
  {icon:"🔧",name:"Repairs / maintenance"},
  {icon:"📦",name:"Other"},
];

let data = {};
try { data = JSON.parse(localStorage.getItem('budgetTracker2026') || '{}'); } catch(e) {}
MONTHS.forEach(m => { if (!data[m]) data[m] = {allowance: 0, expenses: {}}; });

let curMonth = new Date().getMonth();

function save() { try { localStorage.setItem('budgetTracker2026', JSON.stringify(data)); } catch(e) {} }

function fmt(n) {
  return '₱' + Math.abs(Number(n)).toLocaleString('en-PH', {minimumFractionDigits: 2, maximumFractionDigits: 2});
}

function getCarry(mIdx) {
  if (mIdx === 0) return 0;
  const prev = MONTHS[mIdx - 1];
  const pd = data[prev];
  const prevCarry = getCarry(mIdx - 1);
  const prevBudget = (pd.allowance || 0) + prevCarry;
  const prevSpent = Object.values(pd.expenses || {}).reduce((a, b) => a + (+b || 0), 0);
  return Math.max(0, prevBudget - prevSpent);
}

function getTotalBudget(mIdx) { return (data[MONTHS[mIdx]].allowance || 0) + getCarry(mIdx); }
function getSpent(mIdx) { return Object.values(data[MONTHS[mIdx]].expenses || {}).reduce((a, b) => a + (+b || 0), 0); }
function getBalance(mIdx) { return getTotalBudget(mIdx) - getSpent(mIdx); }

function buildTabs() {
  const el = document.getElementById('month-tabs');
  el.innerHTML = '';
  MONTHS.forEach((m, i) => {
    const d = data[m];
    const hasData = d.allowance > 0 || Object.values(d.expenses).some(v => v > 0);
    const btn = document.createElement('button');
    btn.className = 'month-tab' + (i === curMonth ? ' active' : '') + (hasData ? ' has-data' : '');
    btn.textContent = m.slice(0, 3);
    btn.onclick = () => { curMonth = i; render(); };
    el.appendChild(btn);
  });
  document.getElementById('month-display').textContent = MONTHS[curMonth];
  setTimeout(() => {
    const tabs = el.querySelectorAll('.month-tab');
    if (tabs[curMonth]) tabs[curMonth].scrollIntoView({behavior: 'smooth', block: 'nearest', inline: 'center'});
  }, 50);
}

function buildExpenses() {
  const el = document.getElementById('exp-list');
  const month = MONTHS[curMonth];
  const budget = getTotalBudget(curMonth);
  el.innerHTML = '';
  CATS.forEach(cat => {
    const val = data[month].expenses[cat.name] || 0;
    const pct = budget > 0 ? Math.min(100, (val / budget) * 100) : 0;
    const row = document.createElement('div');
    row.className = 'exp-item';
    row.innerHTML = `
      <span class="exp-icon">${cat.icon}</span>
      <span class="exp-name">${cat.name}</span>
      <div class="exp-bar-track"><div class="exp-bar-fill" style="width:${pct.toFixed(1)}%"></div></div>
      <input class="exp-input${val > 0 ? ' has-val' : ''}" type="number" min="0" placeholder="0" value="${val > 0 ? val : ''}" data-cat="${cat.name}" oninput="onExpense(this)">
    `;
    el.appendChild(row);
  });
}

function updateSummary() {
  const budget = getTotalBudget(curMonth);
  const spent = getSpent(curMonth);
  const remain = budget - spent;
  const pct = budget > 0 ? Math.min(100, (spent / budget) * 100) : 0;

  document.getElementById('s-budget').textContent = fmt(budget);
  document.getElementById('s-spent').textContent = fmt(spent);
  const remEl = document.getElementById('s-remain');
  remEl.textContent = (remain < 0 ? '-' : '') + fmt(remain);
  remEl.className = 'big-stat-val' + (remain < 0 ? ' red' : remain > 0 ? ' green' : '');

  const prog = document.getElementById('prog');
  prog.style.width = pct.toFixed(1) + '%';
  prog.style.background = pct >= 100 ? 'var(--red)' : pct >= 80 ? 'var(--amber)' : 'var(--accent)';
  document.getElementById('prog-pct').textContent = pct.toFixed(0) + '% spent';
  document.getElementById('prog-left').textContent = fmt(Math.max(0, remain)) + ' left';

  const banner = document.getElementById('banner');
  const txt = document.getElementById('banner-text');
  if (budget === 0) {
    banner.className = 'banner neutral';
    banner.querySelector('.banner-icon').textContent = '💡';
    txt.textContent = 'Enter your allowance above to get started.';
  } else if (remain < 0) {
    banner.className = 'banner bad';
    banner.querySelector('.banner-icon').textContent = '⚠️';
    txt.textContent = `Over budget by ${fmt(Math.abs(remain))}. Review your expenses.`;
  } else if (pct >= 80) {
    banner.className = 'banner warn';
    banner.querySelector('.banner-icon').textContent = '⚡';
    txt.textContent = `${pct.toFixed(0)}% used — ${fmt(remain)} remaining this month.`;
  } else {
    banner.className = 'banner good';
    banner.querySelector('.banner-icon').textContent = '✅';
    txt.textContent = `On track! ${fmt(remain)} left for ${MONTHS[curMonth]}.`;
  }
}

function updateBudgetSection() {
  const allowance = data[MONTHS[curMonth]].allowance || 0;
  const carry = getCarry(curMonth);
  const total = allowance + carry;
  const inp = document.getElementById('inp-allowance');
  if (document.activeElement !== inp) inp.value = allowance > 0 ? allowance : '';
  document.getElementById('carry-val').textContent = fmt(carry);
  document.getElementById('carry-val').style.color = carry > 0 ? 'var(--accent)' : 'var(--text3)';
  document.getElementById('total-val').textContent = fmt(total);
}

function buildYearView() {
  const grid = document.getElementById('year-grid');
  grid.innerHTML = '';
  let yBudget = 0, ySpent = 0;
  MONTHS.forEach((m, i) => {
    const budget = getTotalBudget(i);
    const spent = getSpent(i);
    const bal = budget - spent;
    const hasData = data[m].allowance > 0;
    yBudget += data[m].allowance || 0;
    ySpent += spent;
    const cell = document.createElement('div');
    cell.className = 'year-cell' + (i === curMonth ? ' active' : '');
    const status = !hasData ? 'empty' : bal >= 0 ? 'ok' : 'over';
    cell.innerHTML = `
      <div class="year-cell-month">${m.slice(0, 3)}</div>
      <div style="display:flex;align-items:center">
        <span class="year-dot ${status}"></span>
        <span class="year-cell-val ${status}">${hasData ? (bal < 0 ? '-' : '') + fmt(bal) : '—'}</span>
      </div>
    `;
    cell.onclick = () => { curMonth = i; setView('month'); };
    grid.appendChild(cell);
  });
  const net = yBudget - ySpent;
  document.getElementById('y-budget').textContent = fmt(yBudget);
  document.getElementById('y-spent').textContent = fmt(ySpent);
  const netEl = document.getElementById('y-net');
  netEl.textContent = (net < 0 ? '-' : '') + fmt(net);
  netEl.className = 'year-stat-val' + (net < 0 ? ' red' : ' green');
}

function onAllowance() {
  const v = parseFloat(document.getElementById('inp-allowance').value) || 0;
  data[MONTHS[curMonth]].allowance = v;
  save();
  updateBudgetSection();
  updateSummary();
  buildTabs();
}

function onExpense(input) {
  const v = parseFloat(input.value) || 0;
  data[MONTHS[curMonth]].expenses[input.dataset.cat] = v;
  input.className = 'exp-input' + (v > 0 ? ' has-val' : '');
  save();
  updateSummary();
  buildTabs();
  const budget = getTotalBudget(curMonth);
  const pct = budget > 0 ? Math.min(100, (v / budget) * 100) : 0;
  const bar = input.closest('.exp-item').querySelector('.exp-bar-fill');
  if (bar) bar.style.width = pct.toFixed(1) + '%';
}

function setView(v) {
  document.getElementById('view-month').style.display = v === 'month' ? 'flex' : 'none';
  document.getElementById('view-year').style.display = v === 'year' ? 'flex' : 'none';
  document.getElementById('btn-month').classList.toggle('active', v === 'month');
  document.getElementById('btn-year').classList.toggle('active', v === 'year');
  if (v === 'year') buildYearView();
}

function render() {
  buildTabs();
  updateBudgetSection();
  buildExpenses();
  updateSummary();
}

render();
</script>
</body>
</html>
