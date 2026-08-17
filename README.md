<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>PSM Flashcards</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: #0f1419;
    color: #e8eaed;
    min-height: 100vh;
    padding: 16px;
  }
  .app { max-width: 480px; margin: 0 auto; }
  h1 { font-size: 20px; font-weight: 600; margin-bottom: 4px; }
  .subtitle { color: #9aa0a6; font-size: 13px; margin-bottom: 20px; }

  .tabs { display: flex; gap: 8px; margin-bottom: 20px; }
  .tab {
    flex: 1; padding: 10px; text-align: center; border-radius: 10px;
    background: #1c2128; cursor: pointer; font-size: 14px; font-weight: 500;
    border: 1px solid #2d333b; color: #9aa0a6;
  }
  .tab.active { background: #2563eb; color: white; border-color: #2563eb; }

  .screen { display: none; }
  .screen.active { display: block; }

  .stats-row { display: flex; gap: 10px; margin-bottom: 20px; }
  .stat-card {
    flex: 1; background: #1c2128; border: 1px solid #2d333b;
    border-radius: 12px; padding: 14px; text-align: center;
  }
  .stat-num { font-size: 24px; font-weight: 700; }
  .stat-label { font-size: 11px; color: #9aa0a6; margin-top: 2px; }
  .due-num { color: #f59e0b; }
  .new-num { color: #3b82f6; }
  .total-num { color: #10b981; }

  .btn {
    display: block; width: 100%; padding: 14px; border: none; border-radius: 12px;
    font-size: 15px; font-weight: 600; cursor: pointer; margin-bottom: 10px;
  }
  .btn-primary { background: #2563eb; color: white; }
  .btn-secondary { background: #1c2128; color: #e8eaed; border: 1px solid #2d333b; }

  .card-list-item {
    background: #1c2128; border: 1px solid #2d333b; border-radius: 10px;
    padding: 12px 14px; margin-bottom: 8px; font-size: 14px;
  }
  .card-list-item .front { font-weight: 500; margin-bottom: 4px; }
  .card-list-item .meta { font-size: 11px; color: #6b7280; }
  .chip { display: inline-block; background: #2d333b; padding: 2px 8px; border-radius: 6px; font-size: 10px; margin-right: 6px; }

  textarea, input[type=text], select {
    width: 100%; background: #1c2128; border: 1px solid #2d333b; color: #e8eaed;
    border-radius: 10px; padding: 12px; font-size: 14px; margin-bottom: 10px; font-family: inherit;
  }
  textarea { min-height: 80px; resize: vertical; }
  label { font-size: 12px; color: #9aa0a6; display: block; margin-bottom: 4px; }

  /* Review card */
  .review-card {
    background: #1c2128; border: 1px solid #2d333b; border-radius: 16px;
    padding: 24px; min-height: 220px; display: flex; flex-direction: column;
    justify-content: center; margin-bottom: 16px; text-align: center;
  }
  .review-tag { font-size: 11px; color: #6b7280; margin-bottom: 12px; }
  .review-text { font-size: 18px; line-height: 1.5; white-space: pre-wrap; }
  .review-hint { font-size: 13px; color: #6b7280; margin-top: 20px; }
  .divider { height: 1px; background: #2d333b; margin: 16px 0; }

  .grade-row { display: flex; gap: 8px; }
  .grade-btn {
    flex: 1; padding: 12px 4px; border-radius: 10px; border: none;
    font-size: 12px; font-weight: 600; cursor: pointer; color: white;
  }
  .g-again { background: #dc2626; }
  .g-hard { background: #d97706; }
  .g-good { background: #16a34a; }
  .g-easy { background: #2563eb; }

  .empty-state { text-align: center; padding: 40px 20px; color: #6b7280; }
  .empty-state div:first-child { font-size: 40px; margin-bottom: 12px; }

  .toolbar { display: flex; gap: 8px; margin-bottom: 12px; }
  .toolbar select { margin-bottom: 0; }

  .top-actions { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .icon-btn { background: none; border: none; color: #9aa0a6; font-size: 20px; cursor: pointer; padding: 4px 8px; }
  .progress-text { font-size: 12px; color: #6b7280; text-align: center; margin-bottom: 8px; }
</style>
</head>
<body>
<div class="app">
  <h1>PSM Flashcards</h1>
  <div class="subtitle" id="subtitle">Loading...</div>

  <div class="tabs">
    <div class="tab active" data-tab="home">Home</div>
    <div class="tab" data-tab="add">Add Card</div>
    <div class="tab" data-tab="browse">Browse</div>
  </div>

  <!-- HOME -->
  <div class="screen active" id="screen-home">
    <div class="stats-row">
      <div class="stat-card"><div class="stat-num due-num" id="due-count">0</div><div class="stat-label">Due</div></div>
      <div class="stat-card"><div class="stat-num new-num" id="new-count">0</div><div class="stat-label">New</div></div>
      <div class="stat-card"><div class="stat-num total-num" id="total-count">0</div><div class="stat-label">Total</div></div>
    </div>
    <button class="btn btn-primary" id="start-review">Start Review</button>
    <button class="btn btn-secondary" id="goto-add">Add New Card</button>
  </div>

  <!-- ADD -->
  <div class="screen" id="screen-add">
    <div style="background:#1c2128;border:1px solid #2d333b;border-radius:12px;padding:14px;margin-bottom:16px;">
      <label style="margin-bottom:8px;">Import Anki Deck (.apkg)</label>
      <input type="file" id="apkg-input" accept=".apkg" style="width:100%;color:#e8eaed;font-size:13px;margin-bottom:6px;">
      <div id="import-status" style="font-size:12px;color:#9aa0a6;"></div>
    </div>
    <div style="text-align:center;color:#6b7280;font-size:12px;margin-bottom:16px;">— or add manually below —</div>
    <label>Chapter / Topic</label>
    <select id="add-chapter">
      <option value="General">General</option>
    </select>
    <input type="text" id="add-new-chapter" placeholder="Or type a new chapter name">
    <label>Front (Question)</label>
    <textarea id="add-front" placeholder="e.g. What is the primary prevention strategy for TB under NTEP?"></textarea>
    <label>Back (Answer)</label>
    <textarea id="add-back" placeholder="e.g. BCG vaccination, case detection via DOTS..."></textarea>
    <button class="btn btn-primary" id="save-card">Save Card</button>
    <div id="add-status" style="text-align:center;font-size:13px;color:#10b981;"></div>
  </div>

  <!-- BROWSE -->
  <div class="screen" id="screen-browse">
    <div class="toolbar">
      <select id="filter-chapter"><option value="all">All chapters</option></select>
    </div>
    <div id="browse-list"></div>
  </div>

  <!-- REVIEW -->
  <div class="screen" id="screen-review">
    <div class="top-actions">
      <button class="icon-btn" id="exit-review">← Back</button>
      <div class="progress-text" id="review-progress"></div>
      <span style="width:40px"></span>
    </div>
    <div class="review-card">
      <div class="review-tag" id="review-chapter"></div>
      <div class="review-text" id="review-text"></div>
      <div class="review-hint" id="review-hint">Tap to reveal answer</div>
    </div>
    <div id="grade-row" class="grade-row" style="display:none;">
      <button class="grade-btn g-again" data-grade="0">Again<br>&lt;1d</button>
      <button class="grade-btn g-hard" data-grade="1">Hard<br id="hard-int"></button>
      <button class="grade-btn g-good" data-grade="2">Good<br id="good-int"></button>
      <button class="grade-btn g-easy" data-grade="3">Easy<br id="easy-int"></button>
    </div>
    <button class="btn btn-secondary" id="show-answer-btn">Show Answer</button>
  </div>

</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.8.0/sql-wasm.js"></script>
<script>
// ---------- Data model ----------
// card: {id, chapter, front, back, ease, interval(days), reps, due(ISO date), lapses}
let cards = [];
let reviewQueue = [];
let currentCard = null;
let answerShown = false;

const STORAGE_KEY = 'psm-flashcards-data';

async function loadCards() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    cards = raw ? JSON.parse(raw) : [];
  } catch (e) {
    cards = [];
  }
}

async function saveCards() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(cards));
  } catch (e) {
    console.error('Save failed', e);
  }
}

function todayISO() {
  return new Date().toISOString().slice(0,10);
}

function daysFromNow(n) {
  const d = new Date();
  d.setDate(d.getDate() + n);
  return d.toISOString().slice(0,10);
}

// ---------- SM-2 style scheduling ----------
function scheduleCard(card, grade) {
  // grade: 0 again, 1 hard, 2 good, 3 easy
  card.reps = (card.reps || 0) + 1;
  if (card.ease === undefined) card.ease = 2.5;

  if (grade === 0) {
    card.lapses = (card.lapses || 0) + 1;
    card.interval = 0; // due again today (short relearn)
    card.ease = Math.max(1.3, card.ease - 0.2);
    card.due = todayISO();
    card.learning = true;
  } else {
    if (card.learning || !card.interval || card.interval === 0) {
      // graduating from learning
      card.interval = grade === 1 ? 1 : grade === 2 ? 1 : 4;
      card.learning = false;
    } else {
      let factor = grade === 1 ? 1.2 : grade === 2 ? card.ease : card.ease * 1.3;
      card.interval = Math.max(1, Math.round(card.interval * factor));
    }
    if (grade === 1) card.ease = Math.max(1.3, card.ease - 0.15);
    if (grade === 3) card.ease = card.ease + 0.15;
    card.due = daysFromNow(card.interval);
  }
}

function previewIntervals(card) {
  const ease = card && card.ease !== undefined ? card.ease : 2.5;
  const isNew = !card || card.learning || !card.interval;
  if (isNew) {
    return { hard: '1d', good: '1d', easy: '4d' };
  }
  const hard = Math.max(1, Math.round(card.interval * 1.2));
  const good = Math.max(1, Math.round(card.interval * ease));
  const easy = Math.max(1, Math.round(card.interval * ease * 1.3));
  return { hard: hard+'d', good: good+'d', easy: easy+'d' };
}

// ---------- Rendering ----------
function updateHomeStats() {
  const today = todayISO();
  const due = cards.filter(c => c.interval && c.due <= today).length;
  const relearn = cards.filter(c => c.learning && c.due <= today).length;
  const newCount = cards.filter(c => !c.reps).length;
  document.getElementById('due-count').textContent = due + relearn;
  document.getElementById('new-count').textContent = newCount;
  document.getElementById('total-count').textContent = cards.length;
  document.getElementById('subtitle').textContent = cards.length
    ? `${cards.length} card${cards.length!==1?'s':''} in your deck`
    : 'No cards yet — add your first one';
}

function getChapters() {
  const set = new Set(cards.map(c => c.chapter || 'General'));
  set.add('General');
  return Array.from(set).sort();
}

function refreshChapterDropdowns() {
  const chapters = getChapters();
  const addSel = document.getElementById('add-chapter');
  const filterSel = document.getElementById('filter-chapter');
  addSel.innerHTML = chapters.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
  filterSel.innerHTML = '<option value="all">All chapters</option>' + chapters.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
}

function escapeHtml(s) {
  return (s||'').replace(/[&<>"']/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
}

function renderBrowse() {
  const filter = document.getElementById('filter-chapter').value;
  const list = document.getElementById('browse-list');
  const filtered = filter === 'all' ? cards : cards.filter(c => (c.chapter||'General') === filter);
  if (!filtered.length) {
    list.innerHTML = '<div class="empty-state"><div>📭</div><div>No cards here yet</div></div>';
    return;
  }
  list.innerHTML = filtered.slice().reverse().map(c => `
    <div class="card-list-item">
      <div class="front">${escapeHtml(c.front)}</div>
      <div class="meta"><span class="chip">${escapeHtml(c.chapter||'General')}</span>${c.reps ? 'reviewed '+c.reps+'x' : 'new'}</div>
    </div>
  `).join('');
}

// ---------- Review flow ----------
function buildReviewQueue() {
  const today = todayISO();
  const due = cards.filter(c => c.due && c.due <= today);
  const fresh = cards.filter(c => !c.reps);
  // due cards first, then new cards (limit new to 20/session to avoid overload)
  reviewQueue = [...due, ...fresh.slice(0, 20)];
}

function nextReviewCard() {
  if (!reviewQueue.length) {
    showScreen('home');
    updateHomeStats();
    return;
  }
  currentCard = reviewQueue.shift();
  answerShown = false;
  document.getElementById('review-chapter').textContent = currentCard.chapter || 'General';
  document.getElementById('review-text').textContent = currentCard.front;
  document.getElementById('review-hint').style.display = 'block';
  document.getElementById('grade-row').style.display = 'none';
  document.getElementById('show-answer-btn').style.display = 'block';
  document.getElementById('review-progress').textContent = `${reviewQueue.length} remaining`;
}

function showAnswer() {
  answerShown = true;
  document.getElementById('review-text').textContent = currentCard.back;
  document.getElementById('review-hint').style.display = 'none';
  document.getElementById('show-answer-btn').style.display = 'none';
  const preview = previewIntervals(currentCard);
  document.getElementById('hard-int').textContent = preview.hard;
  document.getElementById('good-int').textContent = preview.good;
  document.getElementById('easy-int').textContent = preview.easy;
  document.getElementById('grade-row').style.display = 'flex';
}

async function gradeCurrentCard(grade) {
  scheduleCard(currentCard, grade);
  await saveCards();
  nextReviewCard();
}

// ---------- Navigation ----------
function showScreen(name) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('screen-' + name).classList.add('active');
  const tab = document.querySelector(`.tab[data-tab="${name}"]`);
  if (tab) tab.classList.add('active');
  if (name === 'browse') renderBrowse();
  if (name === 'home') updateHomeStats();
}

// ---------- Event wiring ----------
document.querySelectorAll('.tab').forEach(tab => {
  tab.addEventListener('click', () => showScreen(tab.dataset.tab));
});

document.getElementById('goto-add').addEventListener('click', () => showScreen('add'));

document.getElementById('save-card').addEventListener('click', async () => {
  const newChapterInput = document.getElementById('add-new-chapter').value.trim();
  const chapter = newChapterInput || document.getElementById('add-chapter').value || 'General';
  const front = document.getElementById('add-front').value.trim();
  const back = document.getElementById('add-back').value.trim();
  if (!front || !back) {
    document.getElementById('add-status').style.color = '#dc2626';
    document.getElementById('add-status').textContent = 'Please fill both front and back.';
    return;
  }
  cards.push({
    id: Date.now().toString(36) + Math.random().toString(36).slice(2,7),
    chapter, front, back,
    ease: 2.5, interval: 0, reps: 0, due: todayISO(), lapses: 0
  });
  await saveCards();
  document.getElementById('add-front').value = '';
  document.getElementById('add-back').value = '';
  document.getElementById('add-new-chapter').value = '';
  document.getElementById('add-status').style.color = '#10b981';
  document.getElementById('add-status').textContent = 'Card saved ✓';
  refreshChapterDropdowns();
  setTimeout(() => document.getElementById('add-status').textContent = '', 1500);
});

document.getElementById('start-review').addEventListener('click', () => {
  buildReviewQueue();
  if (!reviewQueue.length) {
    alert('No cards due right now. Add more cards or come back later!');
    return;
  }
  showScreen('review');
  nextReviewCard();
});

document.getElementById('exit-review').addEventListener('click', () => {
  showScreen('home');
});

document.getElementById('show-answer-btn').addEventListener('click', showAnswer);
document.getElementById('review-text').addEventListener('click', () => { if (!answerShown) showAnswer(); });

document.querySelectorAll('.grade-btn').forEach(btn => {
  btn.addEventListener('click', () => gradeCurrentCard(parseInt(btn.dataset.grade)));
});

document.getElementById('filter-chapter').addEventListener('change', renderBrowse);

// ---------- Anki .apkg import ----------
let SQL = null;
async function ensureSqlJs() {
  if (SQL) return SQL;
  SQL = await initSqlJs({ locateFile: f => `https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.8.0/${f}` });
  return SQL;
}

function htmlToText(html) {
  const div = document.createElement('div');
  div.innerHTML = html;
  return div.textContent || div.innerText || '';
}

async function importApkgFile(file) {
  const statusEl = document.getElementById('import-status');
  statusEl.style.color = '#9aa0a6';
  statusEl.textContent = 'Reading file...';
  try {
    const buf = await file.arrayBuffer();
    const zip = await JSZip.loadAsync(buf);
    // Prefer the legacy collection.anki2 (always JSON-compatible). Fall back to anki21.
    const dbFile = zip.file('collection.anki2') || zip.file('collection.anki21');
    if (!dbFile) {
      if (zip.file('collection.anki21b')) {
        throw new Error("This file uses Anki's newer compressed export format. In Anki, re-export with Export > 'Support older Anki versions' checked, then try again.");
      }
      throw new Error('No collection database found inside this .apkg');
    }

    statusEl.textContent = 'Parsing deck...';
    const dbBuf = await dbFile.async('uint8array');
    const SQLmod = await ensureSqlJs();
    const db = new SQLmod.Database(dbBuf);

    // Decks can live as a JSON blob in col.decks (legacy schema) or as rows in
    // a relational 'decks' table (newer schema). Try both and merge.
    let decksMap = {};
    try {
      const colRes = db.exec("SELECT decks FROM col");
      if (colRes.length && colRes[0].values[0][0]) {
        decksMap = JSON.parse(colRes[0].values[0][0]);
      }
    } catch (e) { /* fall through to relational table */ }
    try {
      const relDecks = db.exec("SELECT id, name FROM decks");
      if (relDecks.length) {
        for (const r of relDecks[0].values) decksMap[r[0]] = { name: r[1] };
      }
    } catch (e) { /* table doesn't exist in this schema, that's fine */ }

    // notes contain the actual field text, separated by \x1f
    const notesById = {};
    const notesRes = db.exec("SELECT id, flds FROM notes");
    if (notesRes.length) {
      for (const r of notesRes[0].values) notesById[r[0]] = r[1];
    }

    // cards map each note to a deck id
    const noteDeck = {};
    const cardsRes = db.exec("SELECT nid, did FROM cards");
    if (cardsRes.length) {
      for (const r of cardsRes[0].values) {
        if (!(r[0] in noteDeck)) noteDeck[r[0]] = r[1];
      }
    }

    let imported = 0;
    for (const nid in notesById) {
      const rawFields = notesById[nid].split('\x1f').map(htmlToText).map(s => s.trim());
      if (!rawFields.length || !rawFields[0]) continue;
      const front = rawFields[0];
      const back = rawFields.slice(1).filter(Boolean).join('\n\n') || '(no back field)';
      const did = noteDeck[nid];
      let chapter = 'Imported';
      if (did && decksMap[did] && decksMap[did].name) {
        chapter = decksMap[did].name.replace(/::/g, ' — ');
      }
      cards.push({
        id: 'ank_' + nid + '_' + Date.now().toString(36),
        chapter, front, back,
        ease: 2.5, interval: 0, reps: 0, due: todayISO(), lapses: 0
      });
      imported++;
    }
    db.close();
    await saveCards();
    refreshChapterDropdowns();
    updateHomeStats();
    statusEl.style.color = '#10b981';
    statusEl.textContent = imported
      ? `Imported ${imported} card${imported!==1?'s':''} ✓`
      : 'No cards found in this file.';
  } catch (err) {
    console.error(err);
    statusEl.style.color = '#dc2626';
    statusEl.textContent = 'Import failed — ' + (err.message || 'invalid or unsupported .apkg file');
  }
}

document.getElementById('apkg-input').addEventListener('change', (e) => {
  const file = e.target.files[0];
  if (file) importApkgFile(file);
  e.target.value = '';
});

// ---------- Init ----------
(async function init() {
  await loadCards();
  refreshChapterDropdowns();
  updateHomeStats();
})();
</script>
</body>
</html>
