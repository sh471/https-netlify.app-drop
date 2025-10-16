<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Calculator</title>
  <style>
    :root {
      --bg: #0f172a;        /* slate-900 */
      --panel: #111827;     /* gray-900 */
      --display: #0b1220;   /* deep panel */
      --text: #e5e7eb;      /* gray-200 */
      --muted: #94a3b8;     /* slate-400 */
      --accent: #22c55e;    /* green-500 */
      --danger: #ef4444;    /* red-500 */
      --warning: #f59e0b;   /* amber-500 */
      --btn: #1f2937;       /* gray-800 */
      --btn-hover: #374151; /* gray-700 */
    }
    * { box-sizing: border-box; }
    html, body { height: 100%; }
    body {
      margin: 0;
      background: radial-gradient(1200px 800px at 80% 10%, #1f2937 0%, #0b1220 45%, var(--bg) 100%);
      color: var(--text);
      font: 16px/1.4 system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial, "Apple Color Emoji", "Segoe UI Emoji";
      display: grid;
      place-items: center;
      padding: 24px;
    }
    .wrap {
      width: min(420px, 94vw);
      background: linear-gradient(180deg, #0b1220 0%, #0d1324 100%);
      border: 1px solid #1f2a44;
      border-radius: 18px;
      box-shadow: 0 20px 60px rgba(0,0,0,.45), inset 0 1px 0 rgba(255,255,255,.03);
      overflow: hidden;
    }
    .topbar { display:flex; align-items:center; justify-content:space-between; padding: 10px 14px; border-bottom:1px solid #17203a; background:#0a1020; }
    .topbar .brand { font-weight: 600; letter-spacing:.4px; color:#cbd5e1; }
    .topbar .hint { font-size: 12px; color: var(--muted); }

    .display {
      min-height: 92px;
      padding: 18px 16px;
      background: var(--display);
      text-align: right;
      font-weight: 600;
      font-size: clamp(28px, 6vw, 40px);
      letter-spacing: .5px;
      border-bottom: 1px solid #17203a;
      user-select: none;
    }

    .keys {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      padding: 14px;
      background: var(--panel);
    }
    .btn {
      appearance: none; border: 0; outline: 0; cursor: pointer;
      background: var(--btn);
      color: var(--text);
      padding: 16px 14px;
      border-radius: 12px;
      font-size: 18px; font-weight: 600;
      box-shadow: inset 0 0 0 1px #263247, 0 6px 16px rgba(0,0,0,.25);
      transition: transform .05s ease, background .15s ease, box-shadow .15s ease;
      will-change: transform;
    }
    .btn:active { transform: translateY(1px); }
    .btn:hover { background: var(--btn-hover); }
    .btn.op { color: #a5b4fc; }
    .btn.eq { background: linear-gradient(180deg, #2563eb, #1d4ed8); box-shadow: inset 0 0 0 1px rgba(255,255,255,.06), 0 12px 30px rgba(29,78,216,.35); }
    .btn.eq:hover { filter: brightness(1.03); }
    .btn.danger { color: #fecaca; background: linear-gradient(180deg, #7f1d1d, #991b1b); }
    .btn.warn { color: #fffbeb; background: linear-gradient(180deg, #854d0e, #92400e); }

    .row-span-2 { grid-row: span 2; }
    .col-span-2 { grid-column: span 2; }

    .footer { padding: 10px 14px 16px; color: var(--muted); font-size: 12px; background: var(--panel); }
    kbd { background:#111827; border:1px solid #1f2937; padding:2px 6px; border-radius:6px; font-size:11px; color:#cbd5e1 }
  </style>
</head>
<body>
  <main class="wrap" aria-label="Calculator">
    <header class="topbar">
      <div class="brand">Calculator</div>
      <div class="hint">Keyboard: <kbd>0–9</kbd> <kbd>+</kbd> <kbd>-</kbd> <kbd>*</kbd> <kbd>/</kbd> <kbd>.</kbd> <kbd>Enter</kbd> <kbd>Esc</kbd></div>
    </header>

    <div id="display" class="display" aria-live="polite" aria-atomic="true">0</div>

    <section class="keys" role="group" aria-label="Keypad">
      <!-- Row 1 -->
      <button class="btn danger" data-action="clear" aria-label="Clear">C</button>
      <button class="btn warn" data-action="delete" aria-label="Delete last">⌫</button>
      <button class="btn op" data-value="(">(</button>
      <button class="btn op" data-value=")">)</button>

      <!-- Row 2 -->
      <button class="btn" data-value="7">7</button>
      <button class="btn" data-value="8">8</button>
      <button class="btn" data-value="9">9</button>
      <button class="btn op" data-value="÷">÷</button>

      <!-- Row 3 -->
      <button class="btn" data-value="4">4</button>
      <button class="btn" data-value="5">5</button>
      <button class="btn" data-value="6">6</button>
      <button class="btn op" data-value="×">×</button>

      <!-- Row 4 -->
      <button class="btn" data-value="1">1</button>
      <button class="btn" data-value="2">2</button>
      <button class="btn" data-value="3">3</button>
      <button class="btn op" data-value="-">−</button>

      <!-- Row 5 -->
      <button class="btn col-span-2" data-value="0">0</button>
      <button class="btn" data-value=".">.</button>
      <button class="btn op" data-value="+">+</button>

      <!-- Row 6 (equals spanning two rows visually if desired) -->
      <button class="btn eq col-span-2" data-action="equals" aria-label="Equals">=</button>
    </section>

    <div class="footer">Tip: You can type directly. Try: <kbd>(</kbd><kbd>12</kbd><kbd>+</kbd><kbd>7</kbd><kbd>)</kbd><kbd>*</kbd><kbd>3</kbd> → <kbd>Enter</kbd></div>
  </main>

  <script>
  // --- Calculator logic (from your uploaded script) ---
  (() => {
    const display = document.getElementById('display');
    const buttons = document.querySelectorAll('.btn');

    let current = '';
    let lastType = null; // "digit" | "operator" | "decimal" | "paren" | null

    function updateDisplay(tempText) {
      display.textContent = (typeof tempText === 'string') ? tempText : (current === '' ? '0' : current);
    }

    function isOperatorChar(ch) {
      return ['+', '-', '×', '÷', '*', '/'].includes(ch);
    }

    function append(value) {
      if (!value) return;
      if (value === '*') value = '×';
      if (value === '/') value = '÷';

      if (current === '0' && value === '0') return; // prevent 00

      if (current === '0' && /^[0-9]$/.test(value)) {
        current = value; lastType = 'digit'; updateDisplay(); return;
      }

      if (isOperatorChar(value)) {
        if (current === '' && value !== '-') return; // don't start with + × ÷
        if (lastType === 'operator') {
          if (value === '-' && current.slice(-1) !== '-') {
            current += value; lastType = 'operator'; updateDisplay(); return;
          }
          current = current.replace(/[+×÷\-/*]+$/, '') + value;
          lastType = 'operator'; updateDisplay(); return;
        }
        current += value; lastType = 'operator'; updateDisplay(); return;
      }

      if (value === '.') {
        const tokens = current.split(/[\+×÷\-\*\/\(\)]/);
        const lastToken = tokens[tokens.length - 1];
        if (lastToken && lastToken.includes('.')) return;
        if (lastType === 'operator' || current === '' || /[\(]$/.test(current)) {
          current += '0.';
        } else {
          current += '.';
        }
        lastType = 'decimal'; updateDisplay(); return;
      }

      if (value === '(' || value === ')') {
        current += value; lastType = 'paren'; updateDisplay(); return;
      }

      if (/^[0-9]$/.test(value)) {
        current += value; lastType = 'digit'; updateDisplay(); return;
      }

      current += value; updateDisplay();
    }

    function clearAll() { current = ''; lastType = null; updateDisplay(); }

    function deleteLast() {
      if (!current) return;
      current = current.slice(0, -1);
      const last = current.slice(-1);
      if (!last) lastType = null;
      else if (/[0-9]/.test(last)) lastType = 'digit';
      else if (last === '.') lastType = 'decimal';
      else if (isOperatorChar(last)) lastType = 'operator';
      else lastType = 'paren';
      updateDisplay();
    }

    function safeEvaluate(expr) {
      if (!expr) return '';
      const normalized = expr.replace(/×/g, '*').replace(/÷/g, '/');
      if (!/^[0-9+\-*/().\s]*$/.test(normalized)) throw new Error('Invalid characters');
      if (normalized.length > 200) throw new Error('Expression too long');
      if (/[*/]{2,}|[+]{2,}|-{2,}|\.{2,}/.test(normalized)) throw new Error('Malformed expression');
      const result = Function('"use strict"; return (' + normalized + ')')();
      if (result === Infinity || result === -Infinity || Number.isNaN(result)) throw new Error('Math error');
      if (Number.isFinite(result) && Number.isInteger(result)) return String(result);
      if (Number.isFinite(result)) return String(Number.parseFloat(result.toPrecision(12)));
      return String(result);
    }

    function evaluateExpression() {
      try {
        const result = safeEvaluate(current);
        current = result; lastType = 'digit'; updateDisplay();
      } catch (err) {
        updateDisplay('Error');
        setTimeout(() => updateDisplay(), 900);
      }
    }

    buttons.forEach(btn => {
      btn.addEventListener('click', () => {
        const val = btn.dataset.value; const action = btn.dataset.action;
        if (action === 'clear') { clearAll(); return; }
        if (action === 'delete') { deleteLast(); return; }
        if (action === 'equals') { evaluateExpression(); return; }
        append(val);
      });
    });

    window.addEventListener('keydown', (e) => {
      const key = e.key;
      if (/^[0-9]$/.test(key)) { append(key); e.preventDefault(); return; }
      if (key === '.') { append('.'); e.preventDefault(); return; }
      if (key === '+' || key === '-' || key === '*' || key === '/') {
        append(key === '*' ? '×' : key === '/' ? '÷' : key);
        e.preventDefault(); return;
      }
      if (key === 'Enter' || key === '=') { evaluateExpression(); e.preventDefault(); return; }
      if (key === 'Backspace') { deleteLast(); e.preventDefault(); return; }
      if (key === 'Escape') { clearAll(); e.preventDefault(); return; }
      if (key === '(' || key === ')') { append(key); e.preventDefault(); return; }
    });

    updateDisplay();
  })();
  </script>
</body>
</html>
