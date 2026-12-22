<!DOCTYPE html>
<html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>무엇이든 물어보세요</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/pretendard@1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Gowun+Batang:wght@400;700&family=IBM+Plex+Sans+KR:wght@400;600;700&family=Nanum+Myeongjo:wght@400;700;800&display=swap">
<style>
:root{--bg:#000;--fg:#fff;--paper:#fff;--pink:#000;--fold:#c9c9c9;--hot:#ff1e1e;--hotink:#fff;--font:"Pretendard Variable",Pretendard,"Apple SD Gothic Neo","Noto Sans KR",sans-serif;--w:600;--track:-.05em;--lead:1.25;--at:72px;--aq:26px;--bt:64px;--bq:30px;--bn:16px;--cw:300px;--dim:color-mix(in srgb,var(--fg) 64%,var(--bg));--line:color-mix(in srgb,var(--fg) 22%,var(--bg));--red:#f2553d;--ease:cubic-bezier(.7,0,.2,1);color-scheme:dark}
*{box-sizing:border-box;min-width:0}[hidden]{display:none!important}
body{margin:0;min-height:100vh;background:var(--bg);color:var(--fg);font:500 16px/1.5 var(--font);letter-spacing:-.02em;word-break:keep-all;overflow-wrap:anywhere;overflow-x:clip}
h1,h2{margin:0;font-weight:var(--w);line-height:calc(var(--lead)*.86);letter-spacing:var(--track);text-wrap:balance}p{margin:0}
button,input,textarea{font:inherit;letter-spacing:inherit;color:inherit}
button{min-height:44px;padding:0;border:0;background:none;cursor:pointer;font-weight:600}button:disabled{opacity:.4;cursor:default}
:focus-visible{outline:2px solid currentColor;outline-offset:4px}
.err{color:var(--red)}
.paper{background:var(--paper);color:var(--pink);transition:clip-path .7s var(--ease)}
.plane{position:relative;background:var(--paper);clip-path:polygon(38% 50%,50% 0,62% 50%,100% 100%,58% 88%,50% 100%,42% 88%,0 100%)}
.plane::after{content:"";position:absolute;inset:0 0 0 50%;background:var(--fold)}
.field{width:100%;min-height:44px;border:0;border-bottom:2px solid currentColor;background:none;border-radius:0;padding:8px 0}
::placeholder{color:color-mix(in srgb,currentColor 55%,transparent);opacity:1}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style></head><body>

<style>
#ask{max-width:560px;margin:auto;padding:28px 20px 56px}
#ask h1{font-size:min(var(--at),15vw)}#ask header p{margin:16px 0 0;white-space:pre-line;color:var(--dim)}
.sheet{margin:20px -20px 0;padding:64px 44px 60px;min-height:430px;display:flex;flex-direction:column}
.sheet textarea{flex:1;min-height:220px;width:100%;resize:none;border:0;background:none;padding:0;font-size:var(--aq);font-weight:var(--w);line-height:var(--lead);letter-spacing:var(--track);outline-offset:8px}
.row{display:flex;gap:16px;align-items:center;justify-content:space-between}
#count{flex:none;white-space:nowrap;font-size:14px;font-variant-numeric:tabular-nums}
#send{display:flex;justify-content:space-between;align-items:center;gap:16px;width:100%;min-height:72px;font-size:34px;font-weight:var(--w);letter-spacing:var(--track);text-align:left}
#send i{flex:none;width:40px;height:46px;transform:rotate(48deg)}
#fold{height:430px;margin:20px -20px 0}
#fold.go .plane{height:100%;animation:origami 1.9s var(--ease) both}#fold.go .plane::after{animation:flap 1.9s linear both}
@keyframes origami{0%{clip-path:polygon(0 0,50% 0,100% 0,100% 50%,100% 100%,50% 100%,0 100%,0 50%);transform:none}
28%{clip-path:polygon(0 38%,50% 0,100% 38%,100% 55%,100% 100%,50% 100%,0 100%,0 55%);transform:none}
58%{clip-path:polygon(38% 50%,50% 0,62% 50%,100% 100%,58% 88%,50% 100%,42% 88%,0 100%);transform:none}
74%{clip-path:polygon(38% 50%,50% 0,62% 50%,100% 100%,58% 88%,50% 100%,42% 88%,0 100%);transform:translate(-8%,8%) rotate(48deg) scale(.7)}
100%{clip-path:polygon(38% 50%,50% 0,62% 50%,100% 100%,58% 88%,50% 100%,42% 88%,0 100%);transform:translate(130%,-110%) rotate(48deg) scale(.5)}}
@keyframes flap{0%,30%{opacity:0}50%,100%{opacity:1}}
#done{position:relative;padding-top:300px}#done .plane{position:absolute;top:0;right:-10px;width:240px;height:275px;transform:rotate(48deg)}
#done h2{font-size:min(var(--at),15vw);outline:0}#done p{margin-top:14px;color:var(--dim)}#done button{font-size:22px;margin-top:20px;text-decoration:underline;text-underline-offset:6px}
#closed{padding-top:80px}#closed h2{font-size:40px}
#mine{margin-top:48px}#mine h2{font-size:14px;letter-spacing:-.02em;margin-bottom:8px}#mine p{padding:9px 0;border-top:1px solid var(--line);font-weight:600;white-space:pre-wrap;line-height:1.35}
</style>
<main id="ask" hidden>
  <header><h1 data-t="title"></h1><p data-t="intro"></p></header>
  <form id="form">
    <div class="sheet paper" id="sheet">
      <textarea id="text" maxlength="500" aria-label="질문" placeholder="여기에 질문을 적어 주세요"></textarea>
      <div class="row"><input class="field" id="name" maxlength="20" autocomplete="nickname" aria-label="이름 (선택)" placeholder="이름 (선택)"><span id="count">0/500</span></div>
    </div>
    <p class="err" id="askErr" role="alert"></p>
    <button id="send"><span id="sendT">접어서 보내기</span><i class="plane" aria-hidden="true"></i></button>
  </form>
  <div id="fold" hidden aria-hidden="true"><div class="plane"></div></div>
  <section id="done" hidden><div class="plane" aria-hidden="true"></div><h2 tabindex="-1" id="doneT">질문이 도착했어요</h2><p>보내 주셔서 고맙습니다.</p><button id="again" type="button">하나 더 묻기</button></section>
  <section id="closed" hidden><h2>지금은 질문을 받지 않아요</h2></section>
  <section id="mine" hidden><h2>내가 보낸 질문</h2><div></div></section>
</main>

<style>
#board{min-height:100vh;padding:clamp(16px,3vw,40px)}
#bHead{display:flex;justify-content:space-between;align-items:start;gap:24px;margin-bottom:clamp(20px,3vw,40px)}
#bTitle{font-size:min(var(--bt),11vw)}#bCount{margin-top:10px;font-size:14px;font-weight:600;color:var(--dim)}
#bQr{flex:none;display:flex;gap:12px;align-items:end;font-size:14px;font-weight:600;line-height:1.3;text-align:right}
#bQrBox{width:clamp(76px,9vw,128px);background:#fff;padding:4px}#bQrBox svg{display:block;width:100%;height:auto}
#cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,var(--cw)),1fr));gap:20px;align-items:start}
.card{display:flex;flex-direction:column;justify-content:space-between;gap:24px;width:100%;min-height:calc(var(--cw)*.72);padding:60px 52px 56px;text-align:left;background:var(--paper);color:var(--pink);transition:clip-path .6s var(--ease),background .35s,color .35s,transform .6s var(--ease)}
.card .q{font-size:var(--bq);font-weight:var(--w);line-height:var(--lead);letter-spacing:var(--track);white-space:pre-wrap}
.card .n{font-size:var(--bn);font-weight:600;line-height:1.3}
.card.on{background:var(--hot);color:var(--hotink);transform:rotate(-1.5deg)}
.card:focus-visible{outline-offset:-6px}
.empty{grid-column:1/-1;padding:12vh 0;display:grid;gap:12px}.empty h2{font-size:min(calc(var(--bt)*.8),10vw)}.empty p{color:var(--dim)}
</style>
<main id="board" hidden>
  <header id="bHead"><div><h1 id="bTitle" data-t="boardTitle"></h1><p id="bCount" aria-live="polite"></p></div><div id="bQr"><p>QR로<br>질문하기</p><div id="bQrBox"></div></div></header>
  <div id="cards"></div>
</main>

<script>window.BOOT = null</script>
<script>window.DESIGN = {"title":"무엇이든 물어보세요","intro":"궁금한 점을 적어 보내 주세요. 이름은 비워 두어도 됩니다.","boardTitle":"지금 들어온 질문","open":true,"font":"pretendard","w":600,"track":-5,"lead":125,"bg":"#000000","paper":"#ffffff","fold":"#c9c9c9","hot":"#ff1e1e","k":50,"at":72,"aq":26,"bt":64,"bq":30,"bn":16,"cw":300,"showName":true,"qr":true}</script>
<script>window.API = "https://script.google.com/macros/s/AKfycbxD6OuodoVo4FyLHa_PiZvyC_8f_UmhdMG_MWGdHxwX5aZIA4-h1RbsOF6x6pJfaBztuw/exec"</script>
<script src="https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.js"></script>
<script>
{
const $ = i => document.getElementById(i);
const API = window.API, live = !!(window.BOOT || API);
const role = window.BOOT ? BOOT.view : API ? (new URLSearchParams(location.search).has('board') ? 'board' : 'ask') : (location.hash.slice(1) || 'ask');
const store = { get(k, d) { try { return JSON.parse(localStorage.getItem(k)) ?? d } catch { return d } }, set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)) } catch {} } };
const el = (t, c, s) => { const e = document.createElement(t); if (c) e.className = c; if (s != null) e.textContent = s; return e };
const msg = e => String(e && e.message || e).replace(/^(Error|ScriptError|Exception): /, '');

/* ---- 디자인 (Claude 페이지의 편집기에서 정한 값이 window.DESIGN에 들어옵니다) ---- */
const DEF = { title: '무엇이든 물어보세요', intro: '궁금한 점을 적어 보내 주세요. 이름은 비워 두어도 됩니다.', boardTitle: '지금 들어온 질문', open: true,
  font: 'pretendard', w: 600, track: -5, lead: 125, bg: '#000000', paper: '#ffffff', fold: '#c9c9c9', hot: '#ff1e1e', k: 50,
  at: 72, aq: 26, bt: 64, bq: 30, bn: 16, cw: 300, showName: true, qr: true };
const FONTS = { pretendard: '"Pretendard Variable",Pretendard,"Apple SD Gothic Neo","Noto Sans KR",sans-serif', plex: '"IBM Plex Sans KR","Apple SD Gothic Neo",sans-serif', gowun: '"Gowun Batang",serif', nanum: '"Nanum Myeongjo",serif' };
const lum = h => { const n = parseInt(String(h).slice(1), 16); return [n >> 16, n >> 8 & 255, n & 255].map(v => (v /= 255) <= .03928 ? v / 12.92 : ((v + .055) / 1.055) ** 2.4).reduce((a, v, i) => a + v * [.2126, .7152, .0722][i], 0) };
const on = h => lum(h) > .2 ? '#111111' : '#ffffff';
let D = { ...DEF };
const setD = d => {
  D = { ...DEF, ...(d || {}) };
  for (const k of ['bg', 'paper', 'fold', 'hot']) if (!/^#[0-9a-f]{6}$/i.test(D[k])) D[k] = DEF[k];
  for (const k of Object.keys(DEF)) if (typeof DEF[k] === 'number' && !isFinite(D[k] = Number(D[k]))) D[k] = DEF[k];
  const s = document.documentElement.style, set = (k, v) => s.setProperty(k, v);
  set('--bg', D.bg); set('--fg', on(D.bg)); set('--paper', D.paper); set('--pink', on(D.paper)); set('--fold', D.fold); set('--hot', D.hot); set('--hotink', lum(D.hot) > .45 ? '#111111' : '#ffffff');
  set('--font', FONTS[D.font] || FONTS.pretendard); set('--w', D.w); set('--track', D.track / 100 + 'em'); set('--lead', D.lead / 100);
  for (const k of ['at', 'aq', 'bt', 'bq', 'bn', 'cw']) set('--' + k, D[k] + 'px');
  s.colorScheme = lum(D.bg) > .2 ? 'light' : 'dark';
  document.querySelectorAll('[data-t]').forEach(e => e.textContent = D[e.dataset.t]);
};
setD(window.DESIGN);
/* 접힌 종이의 윤곽: 여덟 꼭짓점이 n에 따라 달라지고, 접힘 정도가 0이면 반듯한 사각형입니다. */
const hash = t => [...String(t)].reduce((h, c) => (h * 31 + c.charCodeAt(0)) % 9973, 7);
const shape = (n, h, v) => {
  const z = D.k / 50, f = i => { const k = Math.sin(n * 12.9898 + i * 78.233) * 43758.5453; return k - Math.floor(k) };
  const a = i => Math.round(f(i) * h * z) + 'px', c = i => Math.round(f(i) * v * z) + 'px', m = i => Math.round(25 + f(i) * 50) + '%', far = p => 'calc(100% - ' + p + ')';
  return 'polygon(' + [a(1) + ' ' + c(2), m(3) + ' ' + c(4), far(a(5)) + ' ' + c(6), far(a(7)) + ' ' + m(8), far(a(9)) + ' ' + far(c(10)), m(11) + ' ' + far(c(12)), a(13) + ' ' + far(c(14)), a(15) + ' ' + m(16)].join(',') + ')';
};

/* 미리보기용 예시 질문: 배포하면 쓰이지 않습니다. */
const ago = m => Date.now() - m * 60000;
let demo = [
  { id: 'd', time: ago(2), name: '도현', text: '의견이 다른 클라이언트를 설득했던 경험이 궁금합니다.' },
  { id: 'c', time: ago(6), name: '', text: '종이는 어떻게 고르세요?' },
  { id: 'b', time: ago(9), name: '하윤', text: '레퍼런스를 많이 볼수록 제 작업이 비슷해지는 것 같아요. 어디까지 참고하고 어디서부터 멈춰야 할까요?' },
  { id: 'a', time: ago(14), name: '', text: '작업을 시작할 때 가장 먼저 하는 일은 무엇인가요?' }];
const mock = {
  submitQuestion(name, text) { parent !== window && parent.postMessage({ qnaNew: { id: 'n' + Date.now(), time: Date.now(), name, text } }, '*'); return true },
  getBoard() { return structuredClone(demo) } };
/* GitHub Pages에서는 구글 웹 앱 주소(API)로 질문을 보내고 받아 옵니다. */
const api = async (fn, ...a) => {
  const r = fn === 'getBoard' ? await fetch(API + '?action=list&t=' + Date.now())
    : await fetch(API, { method: 'POST', headers: { 'Content-Type': 'text/plain;charset=utf-8' }, body: JSON.stringify({ name: a[0], text: a[1] }) });
  const j = await r.json(); if (j.error) throw new Error(j.error); return j.data;
};
const call = (fn, ...a) => API ? api(fn, ...a) : window.BOOT
  ? new Promise((ok, no) => google.script.run.withSuccessHandler(ok).withFailureHandler(no)[fn](...a))
  : Promise.resolve().then(() => mock[fn](...a));

/* ---- 질문 쓰기 ---- */
let sending = false;
const mine = () => { const m = live ? store.get('qna-mine', []) : mine.demo; $('mine').hidden = !m.length; $('mine').lastElementChild.replaceChildren(...m.map(t => el('p', '', t))) };
mine.demo = [];
const count = () => { $('count').textContent = $('text').value.length + '/500'; $('send').disabled = sending || !$('text').value.trim(); $('sheet').style.clipPath = shape(2 + Math.floor($('text').value.length / 5), 30, 46) };
const askView = v => { for (const i of ['form', 'fold', 'done', 'closed']) $(i).hidden = i !== v };
const startAsk = () => { $('ask').hidden = false; askView(D.open ? 'form' : 'closed'); if (live) $('text').value = store.get('qna-draft', ''); count(); mine() };
$('text').oninput = () => { count(); if (live) store.set('qna-draft', $('text').value) };
$('form').onsubmit = async e => {
  e.preventDefault(); const t = $('text').value.trim(); if (!t || sending) return;
  sending = true; count(); $('sendT').textContent = '보내는 중'; $('askErr').textContent = '';
  try {
    await call('submitQuestion', $('name').value.trim(), t);
    if (live) { store.set('qna-draft', ''); store.set('qna-mine', [t, ...store.get('qna-mine', [])].slice(0, 20)) } else mine.demo.unshift(t);
    $('text').value = ''; askView('fold'); $('fold').className = 'go';
    setTimeout(() => { askView('done'); mine(); $('doneT').focus() }, matchMedia('(prefers-reduced-motion:reduce)').matches ? 0 : 1850);
  } catch (x) { $('askErr').textContent = '보내지 못했어요. 적은 글은 그대로 있으니 다시 눌러 주세요. (' + msg(x) + ')' }
  sending = false; $('sendT').textContent = '접어서 보내기'; count();
};
$('again').onclick = () => { askView(D.open ? 'form' : 'closed'); $('text').focus() };

/* ---- 질문 카드 ---- */
const askUrl = API ? location.origin + location.pathname : window.BOOT ? BOOT.url : 'https://example.com/question';
let items = [], picked = new Set(store.get('qna-picked', []));
const qr = () => { $('bQr').hidden = !D.qr; if (!D.qr || $('bQrBox').dataset.u === askUrl) return;
  try { const q = qrcode(0, 'M'); q.addData(askUrl); q.make(); const n = q.getModuleCount(); let d = ''; for (let r = 0; r < n; r++) for (let c = 0; c < n; c++) if (q.isDark(r, c)) d += 'M' + (c + 4) + ' ' + (r + 4) + 'h1v1h-1z';
    $('bQrBox').innerHTML = '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ' + (n + 8) + ' ' + (n + 8) + '" shape-rendering="crispEdges" role="img" aria-label="질문 페이지 QR 코드"><path fill="#fff" d="M0 0h' + (n + 8) + 'v' + (n + 8) + 'H0z"/><path d="' + d + '"/></svg>'; $('bQrBox').dataset.u = askUrl }
  catch { $('bQr').hidden = true } };
const paintCard = (b, x) => { const o = picked.has(x.id); b.classList.toggle('on', o); b.setAttribute('aria-pressed', o); b.style.clipPath = o ? shape(hash(x.id) + 517, 46, 58) : shape(hash(x.id), 30, 40) };
const drawCards = () => {
  qr(); $('bCount').textContent = items.length ? '질문 ' + items.length + '개' : '';
  const box = $('cards'), old = new Map([...box.querySelectorAll('.card')].map(b => [b.dataset.id, b]));
  if (!items.length) { const d = el('div', 'empty'); d.append(el('h2', '', '아직 질문이 없어요'), el('p', '', 'QR로 질문을 보내 주세요.')); box.replaceChildren(d); return }
  box.replaceChildren(...items.map(x => {
    let b = old.get(x.id);
    if (!b) { b = el('button', 'card'); b.type = 'button'; b.dataset.id = x.id; b.onclick = () => { picked.has(x.id) ? picked.delete(x.id) : picked.add(x.id); store.set('qna-picked', [...picked]); paintCard(b, x) } }
    b.replaceChildren(el('p', 'q', x.text), ...(D.showName && x.name ? [el('p', 'n', x.name)] : []));
    paintCard(b, x); return b }));
};
const startBoard = () => {
  $('board').hidden = false; drawCards();
  const loop = async () => { if (!document.hidden) try { const r = await call('getBoard'); if (JSON.stringify(r) !== JSON.stringify(items)) { items = r; drawCards() } } catch { $('bCount').textContent = '연결이 끊겼어요. 다시 시도하는 중입니다.' } setTimeout(loop, live ? 5000 : 1000) };
  loop();
};

/* 미리보기: 편집기의 디자인과 새 질문을 받습니다. */
if (!live) addEventListener('message', e => {
  if (e.source !== parent) return;
  if (e.data?.design) { setD(e.data.design); if (role === 'board') drawCards(); else { if (!sending && $('fold').hidden && $('done').hidden) askView(D.open ? 'form' : 'closed'); count() } }
  if (e.data?.qnaNew) demo.unshift(e.data.qnaNew);
});
role === 'board' ? startBoard() : startAsk();
}
</script></body></html>
