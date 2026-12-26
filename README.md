<div align="center">

<!-- АНИМИРОВАННЫЙ ТЕРМИНАЛЬНЫЙ ЗАГОЛОВОК (SVG с печатью текста и курсором) -->
<svg xmlns="http://www.w3.org/2000/svg" width="820" height="125" viewBox="0 0 820 125">
  <defs>
    <linearGradient id="blueGlow" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38bdf8" />
      <stop offset="50%" stop-color="#60a5fa" />
      <stop offset="100%" stop-color="#818cf8" />
    </linearGradient>
    <filter id="glow" x="-15%" y="-15%" width="130%" height="130%">
      <feGaussianBlur stdDeviation="3" result="blur" />
      <feMerge>
        <feMergeNode in="blur" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
  </defs>

  <style>
    .term-bg {
      fill: #070d19;
      stroke: #1e3a8a;
      stroke-width: 1.5;
    }
    .term-header {
      fill: #0d1930;
    }
    .prompt {
      font-family: 'Fira Code', 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 14px;
      fill: #38bdf8;
    }
    .cmd-text {
      font-family: 'Fira Code', 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 20px;
      font-weight: 700;
      fill: url(#blueGlow);
      filter: url(#glow);
    }
    .sub-text {
      font-family: 'Fira Code', 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 13px;
      fill: #93c5fd;
      opacity: 0;
      animation: fadeSub 0.6s ease forwards 1.4s;
    }
    .cursor {
      fill: #38bdf8;
      animation: blink 0.85s steps(1) infinite;
    }
    .line-mask {
      animation: revealLine 1.4s steps(32, end) forwards;
    }
    @keyframes revealLine {
      from { width: 0px; }
      to { width: 520px; }
    }
    @keyframes fadeSub {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0px); }
    }
    @keyframes blink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }
  </style>

  <!-- Рамка терминала -->
  <rect class="term-bg" x="1" y="1" width="818" height="123" rx="10" />
  <path class="term-header" d="M1 11 C1 5.477 5.477 1 11 1 L809 1 C814.523 1 819 5.477 819 11 L819 30 L1 30 Z" />
  <circle cx="20" cy="15.5" r="5" fill="#ef4444" opacity="0.85" />
  <circle cx="36" cy="15.5" r="5" fill="#f59e0b" opacity="0.85" />
  <circle cx="52" cy="15.5" r="5" fill="#22c55e" opacity="0.85" />
  <text x="410" y="20" text-anchor="middle" fill="#64748b" font-family="ui-monospace, monospace" font-size="11">
    coliseum@github:~/profile — zsh
  </text>

  <!-- Печатающийся заголовок -->
  <clipPath id="typeClip">
    <rect class="line-mask" x="52" y="42" width="0" height="34" />
  </clipPath>

  <text class="prompt" x="24" y="65">❯</text>
  <g clip-path="url(#typeClip)">
    <text class="cmd-text" x="52" y="66">Building fast, keeping it clean</text>
  </g>
  <rect class="cursor" x="455" y="48" width="9" height="22" rx="1.5" />

  <!-- Подзаголовок -->
  <text class="sub-text" x="52" y="98">
    Full-stack developer · AI/ML tooling · Bots, extensions &amp; web apps
  </text>
</svg>

<br />

<!-- ТВОЙ БАННЕР -->
<img width="960" height="384" alt="Coliseum-GitHub" src="https://github.com/user-attachments/assets/14fc1258-6ad1-482c-ba1d-41bea195e512" />

<br /><br />

<!-- АНИМИРОВАННЫЙ ТЕРМИНАЛ СО СТАКОМ (ПОЯВЛЯЕТСЯ СТРОКА ЗА СТРОКОЙ) -->
<svg xmlns="http://www.w3.org/2000/svg" width="860" height="470" viewBox="0 0 860 470">
  <defs>
    <linearGradient id="termHeaderGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#0f172a" />
      <stop offset="50%" stop-color="#172554" />
      <stop offset="100%" stop-color="#0f172a" />
    </linearGradient>
    <linearGradient id="neonCyan" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38bdf8" />
      <stop offset="100%" stop-color="#818cf8" />
    </linearGradient>
  </defs>

  <style>
    .box {
      fill: #060b14;
      stroke: #1d4ed8;
      stroke-width: 1.5;
    }
    .bar {
      fill: url(#termHeaderGrad);
    }
    .title-txt {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 12px;
      fill: #7dd3fc;
    }
    .cmd {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 14px;
      font-weight: 700;
      fill: #38bdf8;
    }
    .key {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 13px;
      font-weight: 700;
      fill: #60a5fa;
    }
    .val {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 13px;
      fill: #e2e8f0;
    }
    .accent {
      fill: #38bdf8;
      font-weight: 600;
    }
    .row {
      opacity: 0;
      transform: translateX(-10px);
    }
    .r1 { animation: showRow 0.35s ease-out forwards 0.2s; }
    .r2 { animation: showRow 0.35s ease-out forwards 0.55s; }
    .r3 { animation: showRow 0.35s ease-out forwards 0.9s; }
    .r4 { animation: showRow 0.35s ease-out forwards 1.25s; }
    .r5 { animation: showRow 0.35s ease-out forwards 1.6s; }
    .r6 { animation: showRow 0.35s ease-out forwards 1.95s; }
    .r7 { animation: showRow 0.35s ease-out forwards 2.3s; }
    .r8 { animation: showRow 0.35s ease-out forwards 2.65s; }
    .r9 { animation: showRow 0.35s ease-out forwards 3.0s; }
    .r10 { animation: showRow 0.35s ease-out forwards 3.35s; }

    @keyframes showRow {
      from {
        opacity: 0;
        transform: translateX(-12px);
      }
      to {
        opacity: 1;
        transform: translateX(0px);
      }
    }
  </style>

  <rect class="box" x="1" y="1" width="858" height="468" rx="12" />
  <path class="bar" d="M1 13 C1 6.373 6.373 1 13 1 L847 1 C853.627 1 859 6.373 859 13 L859 34 L1 34 Z" />

  <circle cx="22" cy="17.5" r="5" fill="#3b82f6" />
  <circle cx="38" cy="17.5" r="5" fill="#06b6d4" />
  <circle cx="54" cy="17.5" r="5" fill="#6366f1" />
  <text class="title-txt" x="430" y="22" text-anchor="middle">
    cat ~/stack/full-profile.sh
  </text>

  <g class="row r1">
    <text class="cmd" x="24" y="62">$ echo "=== FULL-STACK &amp; AI/ML ARSENAL ==="</text>
  </g>

  <g class="row r2">
    <text class="key" x="24" y="96">[frontend]</text>
    <text class="val" x="135" y="96">TypeScript, JavaScript, React, Vite, HTML5, CSS3 / SCSS, Tailwind</text>
  </g>

  <g class="row r3">
    <text class="key" x="24" y="128">[state &amp; ui]</text>
    <text class="val" x="135" y="128">REST APIs, WebSockets, SPA architecture, responsive UI, component kits</text>
  </g>

  <g class="row r4">
    <text class="key" x="24" y="160">[backend]</text>
    <text class="val" x="135" y="160">Node.js, Python (aiogram, telethon, asyncio), API services, auth &amp; webhooks</text>
  </g>

  <g class="row r5">
    <text class="key" x="24" y="192">[databases]</text>
    <text class="val" x="135" y="192">PostgreSQL, SQLite, schema design, SQL queries, migrations, caching</text>
  </g>

  <g class="row r6">
    <text class="key" x="24" y="224">[ai / ml]</text>
    <text class="val" x="135" y="224">Local LLMs (Ollama), speech-to-text (faster-whisper), pipelines &amp; agents</text>
  </g>

  <g class="row r7">
    <text class="key" x="24" y="256">[bots &amp; ext]</text>
    <text class="val" x="135" y="256">Telegram bots &amp; userbots, Discord bots, browser extensions, automation</text>
  </g>

  <g class="row r8">
    <text class="key" x="24" y="288">[devops]</text>
    <text class="val" x="135" y="288">Docker, Linux (CLI, systemd, bash), Git / GitHub workflows, VPS deploy</text>
  </g>

  <g class="row r9">
    <text class="key" x="24" y="320">[focus]</text>
    <text class="val" x="135" y="320">Clean code, fast prototyping, reliable tools, real-world utility</text>
  </g>

  <g class="row r10">
    <line x1="24" y1="350" x2="836" y2="350" stroke="#1e3a8a" stroke-dasharray="4 4" />
    <text class="key" x="24" y="382">[status]</text>
    <text class="val" x="135" y="382">
      <tspan class="accent">ONLINE</tspan> — building web apps, bots, AI tools &amp; clean systems
    </text>
    <text class="cmd" x="24" y="424">❯ _</text>
  </g>
</svg>

</div>
