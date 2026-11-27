<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Presentation Intelligence System</title>
<style>
  body{font-family:Inter,Segoe UI,Arial,sans-serif;background:#0B1B34;color:#fff;margin:0;
       min-height:100vh;display:flex;align-items:center;justify-content:center}
  .card{background:#fff;color:#0B1B34;border-radius:16px;padding:36px;max-width:640px;width:92%;
        box-shadow:0 20px 60px rgba(0,0,0,.35)}
  h1{margin:0 0 6px;font-size:26px}p.sub{margin:0 0 24px;color:#6B7280}
  label{display:block;margin:14px 0 6px;font-weight:600;font-size:14px}
  input,select{width:100%;padding:10px 12px;border:1px solid #D1D5DB;border-radius:8px;
               font-size:15px;box-sizing:border-box}
  button{margin-top:22px;width:100%;padding:14px;border:0;border-radius:10px;
         background:#0F62FE;color:#fff;font-size:16px;font-weight:600;cursor:pointer}
  button:disabled{opacity:.6;cursor:progress}
  .status{margin-top:16px;font-size:14px;color:#6B7280;text-align:center}
  .dl{display:flex;gap:12px;margin-top:16px}
  .dl a{flex:1;text-align:center;padding:12px;border-radius:10px;background:#0B1B34;
        color:#fff;text-decoration:none;font-weight:600}
</style>
</head>
<body>
  <div class="card">
    <h1>Presentation Intelligence System</h1>
    <p class="sub">Upload any document → get a professional deck.</p>

    <form id="f">
      <label>Document (PDF, DOCX, PPTX, XLSX, HTML, MD, TXT)</label>
      <input type="file" name="file" required>

      <label>Audience</label>
      <select name="audience">
        <option>executive</option><option>technical</option>
        <option>educational</option><option>marketing</option>
      </select>

      <label>Tone</label>
      <select name="tone">
        <option>executive</option><option>formal</option>
        <option>persuasive</option><option>neutral</option>
      </select>

      <button id="go" type="submit">Generate presentation</button>
    </form>

    <div class="status" id="status"></div>
    <div class="dl" id="dl"></div>
  </div>

<script>
const f = document.getElementById('f');
const status = document.getElementById('status');
const dl = document.getElementById('dl');
const go = document.getElementById('go');

f.addEventListener('submit', async (e) => {
  e.preventDefault();
  go.disabled = true;
  dl.innerHTML = '';
  status.textContent = 'Processing… this can take up to a minute.';

  try {
    const res = await fetch('/api/convert', { method: 'POST', body: new FormData(f) });
    const data = await res.json();
    if (!res.ok) throw new Error(data.detail || 'Conversion failed');
    status.textContent = `✔ ${data.deck.slides.length} slides generated`;
    dl.innerHTML =
      `<a href="${data.pptx_url}">Download PPTX</a>` +
      `<a href="${data.html_url}">Open HTML preview</a>`;
  } catch (err) {
    status.textContent = '✖ ' + err.message;
  } finally {
    go.disabled = false;
  }
});
</script>
</body>
</html>
