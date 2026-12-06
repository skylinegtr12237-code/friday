<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>FRIDAY</title>
<style>
  *{box-sizing:border-box}
  body{margin:0;height:100dvh;display:flex;flex-direction:column;background:#0b0f19;color:#e6edf3;font-family:system-ui,sans-serif}
  header{padding:12px 16px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #1f2a44}
  h1{margin:0;font-size:18px;letter-spacing:3px;color:#4cc9f0}
  #chat{flex:1;overflow-y:auto;padding:12px;display:flex;flex-direction:column;gap:8px}
  .msg{max-width:85%;padding:10px 12px;border-radius:12px;white-space:pre-wrap;line-height:1.4}
  .user{align-self:flex-end;background:#1d4ed8}
  .bot{align-self:flex-start;background:#161d2f}
  form{display:flex;gap:8px;padding:10px;border-top:1px solid #1f2a44}
  input,button{font-size:16px}
  #text{flex:1;padding:10px;border-radius:8px;border:1px solid #1f2a44;background:#0f1626;color:inherit}
  button{padding:10px 14px;border:0;border-radius:8px;background:#4cc9f0;color:#06101c;font-weight:600}
  #gear{background:none;color:#e6edf3;padding:4px 8px;font-size:20px}
</style>
</head>
<body>
<header>
  <h1>F.R.I.D.A.Y.</h1>
  <button id="gear" onclick="settings()">⚙</button>
</header>
<div id="chat"></div>
<form onsubmit="send(event)">
  <input id="text" placeholder="Talk to FRIDAY..." autocomplete="off">
  <button type="submit">Send</button>
</form>

<script>
const chat = document.getElementById('chat');
let history = [];

function add(text, cls) {
  const d = document.createElement('div');
  d.className = 'msg ' + cls;
  d.textContent = text;
  chat.appendChild(d);
  chat.scrollTop = chat.scrollHeight;
  return d;
}

function settings() {
  const k = prompt('Paste your Gemini API key:', localStorage.getItem('key') || '');
  if (k !== null) localStorage.setItem('key', k.trim());
  const m = prompt('Model name:', localStorage.getItem('model') || 'gemini-3.5-flash-lite');
  if (m !== null) localStorage.setItem('model', m.trim());
}

async function send(e) {
  e.preventDefault();
  const box = document.getElementById('text');
  const q = box.value.trim();
  if (!q) return;

  let key = localStorage.getItem('key');
  if (!key) { settings(); key = localStorage.getItem('key'); if (!key) return; }
  const model = localStorage.getItem('model') || 'gemini-3.5-flash-lite';

  box.value = '';
  add(q, 'user');
  history.push({ role: 'user', parts: [{ text: q }] });
  const wait = add('...', 'bot');

  try {
    const r = await fetch(
      `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent`,
      {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'x-goog-api-key': key },
        body: JSON.stringify({
          system_instruction: { parts: [{ text: 'You are FRIDAY, a helpful, concise personal AI assistant.' }] },
          contents: history
        })
      }
    );
    const data = await r.json();
    if (!r.ok) throw new Error((data.error && data.error.message) || r.status);
    const a = data.candidates[0].content.parts.map(p => p.text || '').join('');
    wait.textContent = a;
    history.push({ role: 'model', parts: [{ text: a }] });
  } catch (err) {
    wait.textContent = 'Error: ' + err.message;
    history.pop();
  }
}
</script>
</body>
</html># friday
index.html
