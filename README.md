<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>বার্ষিক রিপোর্ট ২০২৬</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Serif+Bengali:wght@400;600;700&display=swap">
<style>
:root{--bg:#e9eeea;--paper:#fff;--ink:#17211b;--line:#6d7c71;--head:#e3efe6;--accent:#17603f;--on-accent:#fff;--field:#fbfdfb;--focus:#fff6c9;
--font:"Noto Serif Bengali","SutonnyOMJ",serif}
@media (prefers-color-scheme:dark){:root{--bg:#0f1411;--paper:#18201b;--ink:#e6eee8;--line:#59685e;--head:#22322a;--accent:#7fd0a6;--on-accent:#0c1a12;--field:#141b17;--focus:#3a361c;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--font);font-size:15px;line-height:1.5}
.wrap{max-width:900px;margin:auto;padding:16px 16px 96px}
.sheet{background:var(--paper);border-radius:6px;padding:20px clamp(10px,3vw,28px) 24px;box-shadow:0 1px 8px #0002}
footer{text-align:center;font-size:.75rem;margin-top:12px;opacity:.75}
header{text-align:center}
header p{margin:0;font-size:.9rem}
h1{margin:4px 0 16px;font-size:clamp(1.15rem,4.6vw,1.6rem)}
.meta{display:grid;grid-template-columns:repeat(3,1fr);gap:10px 18px;margin-bottom:16px}
.meta label{display:flex;align-items:baseline;gap:6px;font-weight:600;white-space:nowrap;min-width:0}
.meta input{flex:1;min-width:0;border:0;border-bottom:1px dotted var(--line);background:transparent;color:var(--ink);font:400 16px var(--font);padding:4px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;align-items:start}
table{width:100%;border-collapse:collapse;table-layout:fixed}
caption{border:1px solid var(--line);border-bottom:0;background:var(--head);font-weight:700;font-size:1.02rem;padding:4px;min-height:2em}
td{border:1px solid var(--line);text-align:center;padding:0;height:42px;font-size:.85rem;overflow-wrap:anywhere;vertical-align:middle}
td.l{padding:3px 2px}
td input{display:block;width:100%;height:42px;border:0;border-radius:0;background:var(--field);color:var(--ink);font:400 16px var(--font);text-align:center;padding:2px}
input:focus{outline:2px solid var(--accent);outline-offset:-2px;background:var(--focus)}
.bar{position:fixed;left:0;right:0;bottom:0;background:var(--paper);border-top:1px solid var(--line);padding:10px 16px;display:flex;flex-wrap:wrap;gap:8px 12px;justify-content:center;align-items:center}
button{font:600 15px var(--font);border-radius:6px;padding:8px 18px;cursor:pointer;border:1px solid var(--accent)}
#dl{background:var(--accent);color:var(--on-accent)}
#clear{background:transparent;color:var(--accent)}
button:disabled{opacity:.6;cursor:wait}
#msg{width:100%;text-align:center;font-size:.8rem}
#msg:empty{display:none}
@media (max-width:680px){.grid{grid-template-columns:minmax(0,1fr)}.meta{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="wrap">
  <main class="sheet">
    <header><p>বিসমিল্লাহির রাহমানির রাহিম</p><h1>একনজরে ব্যক্তিগত বার্ষিক রিপোর্ট ২০২৬ইং</h1></header>
    <div class="meta" id="meta"></div>
    <div class="grid" id="grid"></div>
  </main>
  <footer>Created by : Muzahidul Islam Nishat</footer>
</div>
<div class="bar">
  <button id="dl" type="button">PDF ডাউনলোড করুন</button>
  <button id="clear" type="button">সব মুছুন</button>
  <div id="msg" role="status"></div>
</div>

<script>
"use strict";
// "" = লেখার ঘর, "-" = স্থির ড্যাশ, বাকি সব লেবেল
const std = (t, a, b, c, dash = "-") => ({ t, rows: [["বিবরণ", a, b, c], ["মোট দিন", "", "", ""], ["গড়", "", "", dash]] });
const SECTIONS = [
  std("কুরআন", "তিলাওয়াত", "অধ্যয়ন", "করা হয়নি"),
  std("হাদিস", "তিলাওয়াত", "অধ্যয়ন", "করা হয়নি"),
  std("সাহিত্য", "ইসলামী", "অন্যান্য", "করা হয়নি"),
  std("পাঠ্যপুস্তক ও ক্লাস", "পাঠ্যপুস্তক পাঠ", "ক্লাস", "করা হয়নি"),
  std("নামাজ", "জামায়াত", "কাজা", "পড়া হয়নি", ""),
  std("দাওয়াতি ও সাংগঠনিক কাজ", "দাওয়াতি কাজ", "সাংগঠনিক কাজ", "করা হয়নি"),
  { t: "বৃদ্ধি সমূহ", rows: [["সদস্য", "", "কর্মী", ""], ["সদস্যপ্রার্থী", "", "সমর্থক", ""], ["সাথী", "", "বন্ধু", ""], ["সাথীপ্রার্থী", "", "শুভাকাঙ্খী", ""]] },
  { t: "বিবিধ", rows: [["বিবরণ", "মোট দিন", "বিবরণ", "সোশ্যাল মিডিয়া"], ["আত্মসমালোচনা", "", "মোট দিন", ""], ["শরীরচর্চা", "", "গড় ঘন্টা", ""], ["পত্রিকা পাঠ", "", "", ""]] },
  { t: "অন্যান্য", rows: [["বিবরণ", "সদস্য স্ট্যাডি ক্লাস", "সদস্য কুরআন ক্লাস", "সদস্য বৈঠক"], ["মোট উপস্থিত", "", "", ""], ["অনুপস্থিত", "", "", ""]] },
  { t: "", rows: [["বায়তুলমাল", "", "সম্মেলন", ""], ["মাস", "", "ওয়াদা", ""], ["পরিশোধ", "", "পরিশোধ", ""]] }
];
const META = [["name", "নাম:"], ["thana", "থানা:"], ["days", "মোট দিনঃ"]];
const KEY = "annual-report-2026";
let data = {};
try { data = JSON.parse(localStorage.getItem(KEY)) || {}; } catch (e) {}
const $ = id => document.getElementById(id);
const save = () => { try { localStorage.setItem(KEY, JSON.stringify(data)); } catch (e) {} };

function field(id, label) {
  const i = document.createElement("input");
  i.id = id; i.type = "text"; i.autocomplete = "off"; i.maxLength = 60;
  i.setAttribute("aria-label", label);
  i.value = data[id] || "";
  i.addEventListener("input", () => { data[id] = i.value; save(); });
  return i;
}
for (const [id, text] of META) {
  const l = document.createElement("label");
  l.append(text, field(id, text));
  $("meta").append(l);
}
SECTIONS.forEach((s, n) => {
  const table = document.createElement("table");
  const cap = table.createCaption();
  cap.textContent = s.t || "\u00a0";
  s.rows.forEach((row, r) => {
    const tr = table.insertRow();
    row.forEach((v, c) => {
      const td = tr.insertCell();
      if (v === "") {
        const colHead = s.rows[0][c] || "";
        td.append(field(`s${n}r${r}c${c}`, [s.t || row[0], row[c - 1] || row[0], colHead].filter(Boolean).join(" ")));
      } else { td.className = "l"; td.textContent = v; }
    });
  });
  $("grid").append(table);
});

// ---- PDF: A4 মাপে ক্যানভাসে আঁকা ----
const W = 595.4, H = 842, SCALE = 4;
const FONT = '"Noto Serif Bengali","SutonnyOMJ",serif';
// [x, y, কলামের প্রস্থ, সারির উচ্চতা (প্রথমটি শিরোনাম)]
const L = 30.6, R = 297.1;
const BOXES = [
  [L, 57.6, [63.4, 50.4, 54.7, 85], [16, 14, 15.4, 15.4]],
  [R, 57.6, [85, 61, 61, 61.1], [16, 14, 15.4, 15.4]],
  [L, 123.2, [63.4, 50.4, 54.7, 85], [16, 14, 15.4, 15.4]],
  [R, 123.2, [85, 64, 58, 61.1], [16, 14, 15.4, 15.4]],
  [L, 188.8, [63.4, 50.4, 54.7, 85], [16, 14, 15.4, 15.4]],
  [R, 188.8, [85, 61, 66, 56.1], [16, 14, 15.4, 15.4]],
  [L, 254.5, [63.4, 59, 59, 72.1], [16.4, 15, 15, 15, 15.2]],
  [R, 254.5, [85, 61, 52, 70.1], [16.4, 15, 15, 15, 15.2]],
  [L, 335.9, [60, 68, 67, 58.5], [17, 31, 26, 18.4]],
  [R, 335.9, [76, 58, 76, 58.1], [17, 25, 25, 25.4]]
];
function text(g, str, x, y, maxW, size, weight = 400, align = "center") {
  if (!str) return;
  g.font = `${weight} ${size}px ${FONT}`;
  const w = g.measureText(str).width;
  if (w > maxW) g.font = `${weight} ${size * maxW / w}px ${FONT}`;
  g.textAlign = align;
  g.fillText(str, x, y);
}
function wrap(g, str, maxW, size) {
  g.font = `400 ${size}px ${FONT}`;
  if (g.measureText(str).width <= maxW) return [str];
  const words = str.split(" ");
  if (words.length < 2) return [str];
  const k = Math.ceil(words.length / 2);
  return [words.slice(0, k).join(" "), words.slice(k).join(" ")];
}
function draw() {
  const cv = document.createElement("canvas");
  cv.width = Math.round(W * SCALE); cv.height = Math.round(H * SCALE);
  const g = cv.getContext("2d");
  g.scale(SCALE, SCALE);
  g.fillStyle = "#fff"; g.fillRect(0, 0, W, H);
  g.fillStyle = "#000"; g.strokeStyle = "#000"; g.lineWidth = 0.6; g.textBaseline = "middle";
  text(g, "বিসমিল্লাহির রাহমানির রাহিম", W / 2, 15, 500, 9.5);
  text(g, "একনজরে ব্যক্তিগত বার্ষিক রিপোর্ট ২০২৬ইং", W / 2, 32, 500, 13);
  [[36, 150], [245, 140], [412, 150]].forEach(([x, w], i) => {
    const [id, label] = META[i];
    g.font = `600 11px ${FONT}`;
    const lw = g.measureText(label).width + 5;
    text(g, label, x, 49.5, w, 11, 600, "left");
    text(g, data[id], x + lw, 49.5, w - lw + 12, 10.5, 400, "left");
  });
  SECTIONS.forEach((s, n) => {
    const [x0, y0, cols, heights] = BOXES[n];
    const total = cols.reduce((a, b) => a + b, 0);
    let y = y0;
    g.strokeRect(x0, y, total, heights[0]);
    text(g, s.t, x0 + total / 2, y + heights[0] / 2, total - 6, 11, 700);
    y += heights[0];
    s.rows.forEach((row, r) => {
      const h = heights[r + 1];
      let x = x0;
      row.forEach((v, c) => {
        const w = cols[c];
        g.strokeRect(x, y, w, h);
        const str = v === "" ? data[`s${n}r${r}c${c}`] : v;
        if (str) {
          const size = n === 9 ? 11 : 8.8;
          const lines = h > 22 && n !== 9 ? wrap(g, str, w - 5, size) : [str];
          lines.forEach((t, i) => text(g, t, x + w / 2, y + h / 2 + (i - (lines.length - 1) / 2) * 11.5, w - 5, size));
        }
        x += w;
      });
      y += h;
    });
  });
  text(g, "Created by : Muzahidul Islam Nishat", W / 2, H - 14, 500, 7.5);
  return cv;
}
function toPdf(jpeg, iw, ih) {
  const enc = new TextEncoder(), parts = [], offs = [];
  let len = 0;
  const add = p => { const b = typeof p === "string" ? enc.encode(p) : p; parts.push(b); len += b.length; };
  const obj = (...body) => { offs.push(len); add(`${offs.length} 0 obj\n`); body.forEach(add); add("\nendobj\n"); };
  const content = `q ${W} 0 0 ${H} 0 0 cm /I Do Q`;
  add("%PDF-1.4\n");
  obj("<</Type/Catalog/Pages 2 0 R>>");
  obj("<</Type/Pages/Kids[3 0 R]/Count 1>>");
  obj(`<</Type/Page/Parent 2 0 R/MediaBox[0 0 ${W} ${H}]/Resources<</XObject<</I 4 0 R>>>>/Contents 5 0 R>>`);
  obj(`<</Type/XObject/Subtype/Image/Width ${iw}/Height ${ih}/ColorSpace/DeviceRGB/BitsPerComponent 8/Filter/DCTDecode/Length ${jpeg.length}>>\nstream\n`, jpeg, "\nendstream");
  obj(`<</Length ${content.length}>>\nstream\n${content}\nendstream`);
  const xref = len;
  add(`xref\n0 ${offs.length + 1}\n0000000000 65535 f \n`);
  offs.forEach(o => add(String(o).padStart(10, "0") + " 00000 n \n"));
  add(`trailer\n<</Size ${offs.length + 1}/Root 1 0 R>>\nstartxref\n${xref}\n%%EOF`);
  return new Blob(parts, { type: "application/pdf" });
}

$("dl").addEventListener("click", async () => {
  const btn = $("dl"), msg = $("msg");
  btn.disabled = true; msg.textContent = "PDF তৈরি হচ্ছে…";
  try {
    const sample = "বাংলা ০১২ abc";
    await Promise.race([
      Promise.all([400, 600, 700].map(w => document.fonts.load(`${w} 12px "Noto Serif Bengali"`, sample))).catch(() => {}),
      new Promise(r => setTimeout(r, 4000))
    ]);
    const cv = draw();
    const bin = atob(cv.toDataURL("image/jpeg", 0.92).split(",")[1]);
    const blob = toPdf(Uint8Array.from(bin, c => c.charCodeAt(0)), cv.width, cv.height);
    const person = (data.name || "").trim().replace(/[\\/:*?"<>|.]+/g, "").slice(0, 40);
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = `report-2026${person ? "-" + person : ""}.pdf`;
    document.body.append(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(a.href), 60000);
    msg.textContent = "PDF তৈরি হয়েছে।";
  } catch (e) {
    msg.textContent = "ডাউনলোড হয়নি। আবার বোতামটি চাপুন।";
  } finally { btn.disabled = false; }
});

let armed;
$("clear").addEventListener("click", () => {
  const b = $("clear");
  const reset = () => { clearTimeout(armed); armed = null; b.textContent = "সব মুছুন"; };
  if (!armed) { b.textContent = "নিশ্চিত? আবার চাপুন"; armed = setTimeout(reset, 4000); return; }
  reset(); data = {}; save();
  document.querySelectorAll("input").forEach(i => (i.value = ""));
  $("msg").textContent = "সব ঘর খালি করা হয়েছে।";
});
</script>
</body>
</html>
