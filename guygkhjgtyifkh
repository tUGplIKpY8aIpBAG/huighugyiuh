<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>HTML / CSS / JS Compiler</title>
<style>
  :root { --bg:#1e1e1e; --panel:#252526; --border:#3c3c3c; --text:#d4d4d4; --accent:#0e639c; }
  * { box-sizing:border-box; }
  html, body { height:100%; margin:0; }
  body { display:flex; flex-direction:column; background:var(--bg); color:var(--text);
         font:14px/1.5 system-ui, sans-serif; }

  header { display:flex; align-items:center; gap:8px; padding:8px 12px; flex-wrap:wrap;
           background:var(--panel); border-bottom:1px solid var(--border); }

  .tabs { display:flex; gap:4px; margin-right:auto; }
  .tab { background:transparent; border:1px solid transparent; border-radius:4px 4px 0 0;
         padding:5px 14px; font:600 13px/1 system-ui, sans-serif; letter-spacing:.4px;
         color:#9d9d9d; cursor:pointer; }
  .tab:hover { color:#fff; background:#2f3237; }
  .tab.active { background:var(--bg); color:#fff; border-color:var(--border); border-bottom-color:var(--bg); }

  button { background:#3a3d41; color:var(--text); border:1px solid var(--border);
           border-radius:4px; padding:5px 12px; font:inherit; cursor:pointer; }
  button:hover { background:#4b4f55; }
  button.primary { background:var(--accent); border-color:var(--accent); color:#fff; }
  button.primary:hover { background:#1177bb; }
  label.toggle { display:flex; align-items:center; gap:5px; cursor:pointer; user-select:none; }

  main { flex:1; display:grid; grid-template-columns:1fr 1fr; min-height:0; }
  @media (max-width:800px) { main { grid-template-columns:1fr; grid-template-rows:1fr 1fr; } }

  #editor { width:100%; height:100%; resize:none; border:0; outline:none; padding:12px;
            background:var(--bg); color:var(--text); font:13px/1.6 ui-monospace, Consolas, monospace;
            tab-size:2; white-space:pre; overflow:auto; }
  #preview { width:100%; height:100%; border:0; border-left:1px solid var(--border); background:#fff; }

  #status { padding:4px 12px; font:12px ui-monospace, monospace; background:var(--panel);
            border-top:1px solid var(--border); color:#9d9d9d; min-height:24px;
            white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  #status.error { color:#f48771; }
</style>
</head>
<body>

<header>
  <div class="tabs" role="tablist">
    <button class="tab active" data-lang="html" role="tab">HTML</button>
    <button class="tab" data-lang="css" role="tab">CSS</button>
    <button class="tab" data-lang="js" role="tab">JS</button>
  </div>
  <label class="toggle"><input type="checkbox" id="live" checked> Live</label>
  <button id="run" class="primary">Run (Ctrl+Enter)</button>
  <button id="download">Download site</button>
  <button id="share">Share URL</button>
  <button id="open">Create permanent URL</button>
  <button id="clear">Clear</button>
</header>

<main>
  <textarea id="editor" spellcheck="false" autocomplete="off"></textarea>
  <iframe id="preview" sandbox="allow-scripts allow-modals allow-forms allow-popups"></iframe>
</main>

<div id="status">Ready</div>

<script>
(async () => {
  const editor  = document.getElementById('editor');
  const preview = document.getElementById('preview');
  const status  = document.getElementById('status');
  const live    = document.getElementById('live');
  const tabs    = Array.from(document.querySelectorAll('.tab'));

  // Split tags so the outer <script> never terminates early.
  const SCR     = '<scr' + 'ipt>';
  const SCR_END = '</scr' + 'ipt>';

  const DEFAULTS = {
    html: `<h1>Hello, world!</h1>
<p>Edit the HTML, CSS and JS tabs — the preview updates as you type.</p>
<button id="greet">Click me</button>`,
    css: `body {
  font-family: system-ui, sans-serif;
  padding: 24px;
  background: #0f1115;
  color: #e6e6e6;
}
h1 { color: #4fc1ff; margin-top: 0; }
button {
  padding: 8px 16px;
  border: 0;
  border-radius: 6px;
  background: #0e639c;
  color: #fff;
  cursor: pointer;
}
button:hover { background: #1177bb; }`,
    js: `document.getElementById('greet').addEventListener('click', () => {
  alert('It works!');
});`
  };

  const code = Object.assign({}, DEFAULTS);

  function restoreSharedCode() {
    const match = location.hash.match(/^#site=(.*)$/);
    if (!match) return;
    try {
      const shared = JSON.parse(decodeURIComponent(match[1]));
      ['html', 'css', 'js'].forEach(lang => {
        if (typeof shared[lang] === 'string') code[lang] = shared[lang];
      });
    } catch (e) {
      setStatus('Invalid shared URL; loaded the default project', true);
    }
  }

  restoreSharedCode();

  async function restorePathProject() {
    const match = location.pathname.match(/^\/p\/([a-f0-9-]+)$/i);
    if (!match) return;
    try {
      const response = await fetch('/api/projects/' + encodeURIComponent(match[1]));
      const project = await response.json();
      if (!response.ok) throw new Error(project.error || 'Project not found');
      ['html', 'css', 'js'].forEach(lang => {
        if (typeof project[lang] === 'string') code[lang] = project[lang];
      });
    } catch (error) {
      setStatus('Could not load saved project: ' + error.message, true);
    }
  }

  let active = 'html';
  let timer  = null;

  // Injected into every build so runtime errors surface in the status bar.
  const REPORTER = SCR + `
(function () {
  function send(msg) {
    try { parent.postMessage({ type: 'htmlc-error', message: msg }, '*'); } catch (e) {}
  }
  window.addEventListener('error', function (e) {
    send((e.message || 'Script error') + (e.lineno ? ' (line ' + e.lineno + ')' : ''));
  });
  window.addEventListener('unhandledrejection', function (e) {
    var r = e.reason;
    send('Unhandled rejection: ' + ((r && r.message) || r));
  });
})();
` + SCR_END;

  function setStatus(msg, isError) {
    status.textContent = msg;
    status.classList.toggle('error', !!isError);
  }

  /* ---------- build a full standalone document ---------- */
  function buildDocument() {
    let doc = (code.html || '').trim();

    if (!/<html[\s>]/i.test(doc)) {
      doc = '<!DOCTYPE html>\n<html>\n<head>\n</head>\n<body>\n' + doc + '\n</body>\n</html>';
    }

    if (!/<meta[^>]+charset/i.test(doc)) {
      if (/<head[^>]*>/i.test(doc)) {
        doc = doc.replace(/<head[^>]*>/i, m => m + '\n<meta charset="utf-8">');
      } else {
        doc = doc.replace(/<html[^>]*>/i, m => m + '\n<head><meta charset="utf-8"></head>');
      }
    }

    const css = (code.css || '').trim();
    const js  = (code.js  || '').trim();

    const head = (css ? '<style>\n' + code.css + '\n</style>\n' : '') + REPORTER + '\n';
    const body = js ? SCR + '\n' + code.js + '\n' + SCR_END : '';

    if (/<\/head>/i.test(doc)) doc = doc.replace(/<\/head>/i, () => head + '</head>');
    else doc = head + doc;

    if (body) {
      if (/<\/body>/i.test(doc)) doc = doc.replace(/<\/body>/i, () => body + '\n</body>');
      else doc += '\n' + body;
    }

    return doc;
  }

  /* ---------- render ---------- */
  function compile() {
    code[active] = editor.value;
    preview.srcdoc = buildDocument();
    setStatus(active.toUpperCase() + ' · rendered ' + new Date().toLocaleTimeString());
  }

  function schedule() {
    if (!live.checked) return;
    clearTimeout(timer);
    timer = setTimeout(compile, 400);
  }

  function syncActive() {
    code[active] = editor.value;
  }

  /* ---------- tabs ---------- */
  function selectTab(lang) {
    syncActive();
    active = lang;
    tabs.forEach(t => t.classList.toggle('active', t.dataset.lang === lang));
    editor.value = code[lang];
    editor.focus();
    setStatus(lang.toUpperCase() + ' tab');
  }

  tabs.forEach(tab => tab.addEventListener('click', () => selectTab(tab.dataset.lang)));

  /* ---------- turn the code into a real website ---------- */
  function makeBlobUrl() {
    syncActive();
    const blob = new Blob([buildDocument()], { type: 'text/html' });
    return URL.createObjectURL(blob);
  }

  function shareUrl() {
    syncActive();
    const url = location.href.split('#')[0] + '#site=' + encodeURIComponent(JSON.stringify(code));
    window.prompt('Copy or type this shareable project URL:', url);
    setStatus('Share URL created — it contains your project in the address');
  }

  function downloadSite() {
    const url = makeBlobUrl();
    const a = document.createElement('a');
    a.href = url;
    a.download = 'index.html';
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 2000);
    setStatus('Downloaded index.html — open it in any browser');
  }

  async function openInTab() {
    syncActive();
    const defaultServer = location.protocol === 'http:' || location.protocol === 'https:'
      ? location.origin
      : '';
    const serverUrl = window.prompt(
      'Enter the public base URL of the project server:',
      defaultServer
    );
    if (serverUrl === null) return;

    let base;
    try {
      base = new URL(serverUrl.trim());
      if (base.protocol !== 'https:' && base.protocol !== 'http:') throw new Error();
    } catch (e) {
      setStatus('Enter a valid public HTTP or HTTPS server URL', true);
      return;
    }

    const win = window.open('about:blank', '_blank');
    try {
      setStatus('Saving project…');
      const response = await fetch(new URL('/api/projects', base), {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(code)
      });
      const result = await response.json();
      if (!response.ok) throw new Error(result.error || 'Server could not save the project');

      const permanentUrl = new URL('/p/' + encodeURIComponent(result.id), base);
      if (win) win.location.href = permanentUrl.href;
      else window.prompt('Your permanent project URL:', permanentUrl.href);
      setStatus('Permanent project URL created');
    } catch (error) {
      if (win) win.close();
      setStatus('Could not create URL: ' + error.message, true);
    }
  }

  /* ---------- wiring ---------- */
  document.getElementById('run').addEventListener('click', compile);
  document.getElementById('download').addEventListener('click', downloadSite);
  document.getElementById('share').addEventListener('click', shareUrl);
  document.getElementById('open').addEventListener('click', openInTab);

  document.getElementById('clear').addEventListener('click', () => {
    editor.value = '';
    code[active] = '';
    setStatus('Cleared ' + active.toUpperCase() + ' tab');
    if (live.checked) compile();
    editor.focus();
  });

  editor.addEventListener('input', () => { syncActive(); schedule(); });

  editor.addEventListener('keydown', e => {
    if ((e.ctrlKey || e.metaKey) && (e.key === 'Enter' || e.key === 's')) {
      e.preventDefault();
      compile();
    } else if (e.key === 'Tab') {
      e.preventDefault();
      const s = editor.selectionStart, en = editor.selectionEnd;
      editor.value = editor.value.slice(0, s) + '  ' + editor.value.slice(en);
      editor.selectionStart = editor.selectionEnd = s + 2;
      syncActive();
    }
  });

  window.addEventListener('message', e => {
    if (e.data && e.data.type === 'htmlc-error') {
      setStatus('Error: ' + e.data.message, true);
    }
  });

  await restorePathProject();
  editor.value = code.html;
  compile();
})();
</script>
</body>
</html>
