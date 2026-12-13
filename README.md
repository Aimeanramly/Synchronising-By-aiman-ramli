# Synchronising-By-Aiman-Ramli
For study only
<!DOCTYPE html>
<html lang="ms" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Industrial MSB & Dual Generator Synchronising Simulator</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            panel: '#111317',
            panelBorder: '#1f242d',
            bgDark: '#0a0b0d',
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #0a0b0d;
      color: #e2e8f0;
      font-family: 'Inter', sans-serif;
    }

    /* Digital LED Glow Effects */
    .led-green {
      box-shadow: 0 0 10px rgba(16, 185, 129, 0.75), inset 0 0 4px rgba(255, 255, 255, 0.5);
    }
    .led-red {
      box-shadow: 0 0 10px rgba(239, 68, 68, 0.85), inset 0 0 4px rgba(255, 255, 255, 0.5);
    }
    .led-amber {
      box-shadow: 0 0 10px rgba(245, 158, 11, 0.8), inset 0 0 4px rgba(255, 255, 255, 0.5);
    }
    .led-cyan {
      box-shadow: 0 0 10px rgba(6, 182, 212, 0.8), inset 0 0 4px rgba(255, 255, 255, 0.5);
    }

    /* Heavy-duty industrial push buttons */
    .btn-industrial {
      transition: all 0.12s ease;
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.12), 0 2px 4px rgba(0,0,0,0.6);
    }
    .btn-industrial:active:not(:disabled) {
      transform: translateY(1px);
      box-shadow: inset 0 2px 4px rgba(0,0,0,0.7);
    }
    .btn-industrial:disabled {
      opacity: 0.4;
      cursor: not-allowed;
    }

    /* Busbar Live Energized Glow */
    .busbar-live {
      stroke: #10b981;
      filter: drop-shadow(0 0 6px rgba(16, 185, 129, 0.75));
      transition: stroke 0.3s ease, filter 0.3s ease;
    }
    .busbar-dead {
      stroke: #334155;
      transition: stroke 0.3s ease;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0a0b0d;
    }
    ::-webkit-scrollbar-thumb {
      background: #1e293b;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #334155;
    }

    @keyframes blink-alarm {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.35; }
    }
    .alarm-blink {
      animation: blink-alarm 0.8s infinite;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#0a0b0d] text-slate-200 selection:bg-emerald-500/30">

  <!-- TOP CONTROL HEADER -->
  <header class="sticky top-0 z-30 bg-[#0f1115]/95 backdrop-blur border-b border-[#1f242d] px-3 sm:px-5 py-2.5">
    <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-3">
      <!-- Brand & Title -->
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-lg bg-emerald-500/10 border border-emerald-500/40 flex items-center justify-center text-emerald-400 font-mono font-bold text-sm">
          MSB
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="text-sm sm:text-base font-bold tracking-wide text-white uppercase">
              Industrial MSB &amp; Dual Gen Synchronising Sim
            </h1>
            <span id="access-badge" class="px-2 py-0.5 text-[10px] font-mono font-bold uppercase rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">
              FULL ACCESS UNLOCKED
            </span>
          </div>
          <p class="text-[11px] text-slate-400 font-mono">
            415V 3-Phase 50Hz • 2×500kVA Diesel Gensets + TNB Grid Incomer • SCADA HMI
          </p>
        </div>
      </div>

      <!-- Global Actions & Mode Toggle -->
      <div class="flex items-center gap-2 flex-wrap">
        <!-- Alarm Status & Reset -->
        <button id="btn-reset-alarms" onclick="resetAllAlarms()" class="btn-industrial px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-mono font-semibold flex items-center gap-2 text-slate-200">
          <span id="global-alarm-led" class="w-2.5 h-2.5 rounded-full bg-emerald-500 led-green"></span>
          <span id="global-alarm-text">SYSTEM NORMAL</span>
        </button>

        <!-- Sound Toggle -->
        <button id="btn-sound" onclick="toggleSound()" class="btn-industrial px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-mono text-slate-300" title="Toggle Audio Tone">
          🔊 AUDIO: ON
        </button>

        <!-- Toggle Demo / Full Access Mode -->
        <button id="btn-toggle-access" onclick="toggleAccessMode()" class="btn-industrial px-3 py-1.5 rounded-lg bg-indigo-950/70 hover:bg-indigo-900/70 border border-indigo-500/40 text-xs font-mono text-indigo-200">
          Mode: Full Access (Switch to Demo)
        </button>
      </div>
    </div>
  </header>

  <!-- GUIDED SCENARIO / STAGE SELECTOR BAR -->
  <section class="bg-[#0d0f13] border-b border-[#1f242d] px-3 sm:px-5 py-2.5">
    <div class="max-w-[1600px] mx-auto flex flex-col lg:flex-row lg:items-center justify-between gap-2.5">
      <div class="flex items-center gap-1.5 overflow-x-auto pb-1 lg:pb-0" id="stage-buttons-container">
        <!-- Populated dynamically by JS -->
      </div>
      <div id="stage-objective-box" class="flex-1 lg:max-w-2xl bg-[#13161c] border border-slate-800 rounded-lg px-3 py-1.5 text-xs text-slate-300 flex items-center justify-between gap-2">
        <span id="stage-objective-text" class="leading-snug">
          <strong class="text-emerald-400 font-mono">STAGE 1:</strong> Operasi Grid Normal. Pantau beban MSB (Chiller, Lift, Essential) dibekalkan oleh TNB Incomer (ACB 1).
        </span>
        <button onclick="applyStagePreset(currentStage)" class="shrink-0 px-2.5 py-1 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 text-[11px] font-mono text-cyan-300">
          Muat Preset
        </button>
      </div>
    </div>
  </section>

  <!-- MAIN CONTROL ROOM WORKSPACE -->
  <main class="flex-1 max-w-[1600px] w-full mx-auto p-3 sm:p-4 grid grid-cols-1 xl:grid-cols-12 gap-4">

    <!-- LEFT COLUMN: GENERATOR 1 CONTROL PANEL (3 cols on xl) -->
    <section class="xl:col-span-3 bg-[#111317] border border-[#1f242d] rounded-xl p-3.5 flex flex-col justify-between gap-3 shadow-lg">
      <div>
        <!-- Panel Header -->
        <div class="flex items-center justify-between pb-2.5 border-b border-slate-800">
          <div class="flex items-center gap-2">
            <span id="g1-status-led" class="w-3 h-3 rounded-full bg-slate-600"></span>
            <h2 class="font-bold text-sm tracking-wider uppercase text-white">Generator 1 (500 kVA)</h2>
          </div>
          <span id="g1-state-badge" class="px-2 py-0.5 text-[10px] font-mono font-bold rounded bg-slate-800 text-slate-400 border border-slate-700">
            STANDBY / OFF
          </span>
        </div>

        <!-- Telemetry Digital Readouts Grid -->
        <div class="grid grid-cols-3 gap-2 mt-3">
          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2">
            <div class="text-[10px] font-mono text-slate-400">RPM</div>
            <div id="g1-rpm" class="text-base sm:text-lg font-mono font-bold text-emerald-400 mt-0.5">0</div>
            <div class="w-full bg-slate-800 h-1 rounded-full mt-1 overflow-hidden">
              <div id="g1-rpm-bar" class="bg-emerald-500 h-full transition-all duration-150" style="width: 0%"></div>
            </div>
          </div>

          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2">
            <div class="text-[10px] font-mono text-slate-400">OIL PRS</div>
            <div class="text-base sm:text-lg font-mono font-bold text-cyan-400 mt-0.5">
              <span id="g1-oil">0.0</span><span class="text-[10px] text-slate-500 ml-0.5">Bar</span>
            </div>
            <div class="w-full bg-slate-800 h-1 rounded-full mt-1 overflow-hidden">
              <div id="g1-oil-bar" class="bg-cyan-500 h-full transition-all duration-150" style="width: 0%"></div>
            </div>
          </div>

          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2">
            <div class="text-[10px] font-mono text-slate-400">COOLANT</div>
            <div class="text-base sm:text-lg font-mono font-bold text-amber-400 mt-0.5">
              <span id="g1-temp">32</span><span class="text-[10px] text-slate-500 ml-0.5">°C</span>
            </div>
            <div class="w-full bg-slate-800 h-1 rounded-full mt-1 overflow-hidden">
              <div id="g1-temp-bar" class="bg-amber-500 h-full transition-all duration-150" style="width: 28%"></div>
            </div>
          </div>
        </div>

        <!-- Electrical Output Meters -->
        <div class="grid grid-cols-2 gap-2 mt-2.5">
          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2.5 flex justify-between items-center">
            <div>
              <div class="text-[10px] font-mono text-slate-400">VOLTS (L-L)</div>
              <div class="text-lg font-mono font-bold text-white"><span id="g1-volt">0.0</span> <span class="text-xs text-slate-500">V</span></div>
            </div>
            <div class="text-right">
              <div class="text-[10px] font-mono text-slate-400">FREQ</div>
              <div class="text-lg font-mono font-bold text-emerald-400"><span id="g1-freq">0.00</span> <span class="text-xs text-slate-500">Hz</span></div>
            </div>
          </div>

          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2.5 flex justify-between items-center">
            <div>
              <div class="text-[10px] font-mono text-slate-400">ACTIVE PWR</div>
              <div class="text-lg font-mono font-bold text-cyan-300"><span id="g1-kw">0</span> <span class="text-xs text-slate-500">kW</span></div>
            </div>
            <div class="text-right">
              <div class="text-[10px] font-mono text-slate-400">CURRENT</div>
              <div class="text-lg font-mono font-bold text-slate-200"><span id="g1-amp">0</span> <span class="text-xs text-slate-500">A</span></div>
            </div>
          </div>
        </div>

        <!-- Engine Start / Stop Controls -->
        <div class="mt-3 pt-3 border-t border-slate-800/80">
          <div class="text-[11px] font-mono text-slate-400 uppercase mb-1.5">Engine Control (Enjin)</div>
          <div class="grid grid-cols-2 gap-2">
            <button id="g1-btn-start" onclick="startGenerator(1)" class="btn-industrial py-2 px-3 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-mono font-bold text-xs uppercase tracking-wider">
              ▶ START GEN 1
            </button>
            <button id="g1-btn-stop" onclick="stopGenerator(1)" class="btn-industrial py-2 px-3 rounded-lg bg-rose-700 hover:bg-rose-600 text-white font-mono font-bold text-xs uppercase tracking-wider">
              ■ STOP GEN 1
            </button>
          </div>
        </div>

        <!-- Governor Speed (Hz / kW Droop) & AVR Voltage Trim -->
        <div class="mt-3 space-y-2.5">
          <div class="bg-[#0d0f13] border border-slate-800 rounded-lg p-2.5">
            <div class="flex justify-between text-[11px] font-mono mb-1.5">
              <span class="text-slate-400">GOVERNOR SPEED / kW</span>
              <span id="g1-gov-offset" class="text-emerald-400">+0.00 Hz</span>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="adjustGovernor(1, -0.15)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                - LOWER (Hz/kW)
              </button>
              <button onclick="adjustGovernor(1, 0.15)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                + RAISE (Hz/kW)
              </button>
            </div>
          </div>

          <div class="bg-[#0d0f13] border border-slate-800 rounded-lg p-2.5">
            <div class="flex justify-between text-[11px] font-mono mb-1.5">
              <span class="text-slate-400">AVR EXCITATION (VOLTS)</span>
              <span id="g1-avr-offset" class="text-cyan-400">415.0 V</span>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="adjustAVR(1, -1.5)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                - VOLT TRIM
              </button>
              <button onclick="adjustAVR(1, 1.5)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                + VOLT TRIM
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- GCB 1 Breaker Control -->
      <div class="pt-3 border-t border-slate-800">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-mono font-bold text-slate-300">GCB 1 BREAKER</span>
          <span id="gcb1-badge" class="px-2 py-0.5 rounded text-[11px] font-mono font-bold bg-emerald-950 text-emerald-400 border border-emerald-700/60">
            OPEN (OFF)
          </span>
        </div>
        <div class="grid grid-cols-2 gap-2">
          <button onclick="toggleBreaker('gcb1', true)" class="btn-industrial py-2 rounded-lg bg-red-600 hover:bg-red-500 text-white font-mono font-bold text-xs">
            CLOSE GCB 1
          </button>
          <button onclick="toggleBreaker('gcb1', false)" class="btn-industrial py-2 rounded-lg bg-emerald-700 hover:bg-emerald-600 text-white font-mono font-bold text-xs">
            OPEN GCB 1
          </button>
        </div>
      </div>
    </section>

    <!-- CENTER COLUMN: MSB SINGLE-LINE DIAGRAM + SYNCHROSCOPE PANEL (6 cols on xl) -->
    <section class="xl:col-span-6 flex flex-col gap-4">

      <!-- MSB SINGLE-LINE DIAGRAM (SLD) & BUSBAR MIMIC -->
      <div class="bg-[#111317] border border-[#1f242d] rounded-xl p-3.5 shadow-lg">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-slate-800">
          <div>
            <h2 class="font-bold text-sm tracking-wider uppercase text-white">Main Switchboard (MSB) — Single Line Diagram</h2>
            <p class="text-[11px] text-slate-400 font-mono">Klik pemutus litar (ACB / GCB / Coupler / Feeders) atau kawal melalui panel</p>
          </div>

          <!-- TNB Mains Grid Controls -->
          <div class="flex items-center gap-2">
            <button id="btn-tnb-fail" onclick="toggleTnbMains()" class="btn-industrial px-2.5 py-1.5 rounded-lg bg-amber-600/20 hover:bg-amber-600/30 border border-amber-500/50 text-amber-300 font-mono text-xs font-semibold">
              ⚡ SIMULATE TNB BLACKOUT
            </button>
            <button onclick="toggleBreaker('acb1')" class="btn-industrial px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 font-mono text-xs font-semibold">
              ACB 1 (GRID)
            </button>
          </div>
        </div>

        <!-- Busbar Telemetry Strip -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 my-3">
          <div class="bg-[#090a0d] border border-slate-800 rounded-lg px-2.5 py-1.5">
            <div class="text-[10px] font-mono text-slate-400">BUSBAR VOLTS</div>
            <div class="text-sm font-mono font-bold text-emerald-400"><span id="bus-volt">415.0</span> V</div>
          </div>
          <div class="bg-[#090a0d] border border-slate-800 rounded-lg px-2.5 py-1.5">
            <div class="text-[10px] font-mono text-slate-400">BUSBAR FREQ</div>
            <div class="text-sm font-mono font-bold text-emerald-400"><span id="bus-freq">50.00</span> Hz</div>
          </div>
          <div class="bg-[#090a0d] border border-slate-800 rounded-lg px-2.5 py-1.5">
            <div class="text-[10px] font-mono text-slate-400">TOTAL MSB LOAD</div>
            <div class="text-sm font-mono font-bold text-cyan-400"><span id="total-load-kw">320</span> kW</div>
          </div>
          <div class="bg-[#090a0d] border border-slate-800 rounded-lg px-2.5 py-1.5">
            <div class="text-[10px] font-mono text-slate-400">ACTIVE SOURCE</div>
            <div id="active-source-label" class="text-xs font-mono font-bold text-amber-300 truncate mt-0.5">TNB GRID (ACB 1)</div>
          </div>
        </div>

        <!-- Interactive SVG Mimic Busbar Diagram -->
        <div class="bg-[#08090c] border border-slate-800/90 rounded-xl p-2 overflow-x-auto">
          <svg viewBox="0 0 760 320" class="w-full h-auto min-w-[560px] select-none font-mono">
            <!-- Grid / Sources Top Labels -->
            <!-- TNB INCOMER (Left-Center) -->
            <g transform="translate(150, 14)">
              <rect x="-65" y="0" width="130" height="34" rx="6" fill="#111827" stroke="#334155" />
              <text x="0" y="14" text-anchor="middle" fill="#94a3b8" font-size="9">TNB 11kV/415V TX</text>
              <text id="svg-tnb-status" x="0" y="27" text-anchor="middle" fill="#10b981" font-size="10" font-weight="bold">415V • 50.00Hz</text>
            </g>

            <!-- GEN 1 SOURCE (Far Left) -->
            <g transform="translate(55, 14)">
              <circle cx="0" cy="17" r="16" fill="#111827" stroke="#475569" stroke-width="2" />
              <text x="0" y="21" text-anchor="middle" fill="#e2e8f0" font-size="11" font-weight="bold">G1</text>
            </g>

            <!-- GEN 2 SOURCE (Right) -->
            <g transform="translate(655, 14)">
              <circle cx="0" cy="17" r="16" fill="#111827" stroke="#475569" stroke-width="2" />
              <text x="0" y="21" text-anchor="middle" fill="#e2e8f0" font-size="11" font-weight="bold">G2</text>
            </g>

            <!-- Vertical Feed Lines from Sources to Breakers -->
            <line id="line-g1-top" x1="55" y1="47" x2="55" y2="78" stroke="#334155" stroke-width="3" />
            <line id="line-tnb-top" x1="150" y1="48" x2="150" y2="78" stroke="#10b981" stroke-width="3" />
            <line id="line-g2-top" x1="655" y1="47" x2="655" y2="78" stroke="#334155" stroke-width="3" />

            <!-- BREAKER: GCB 1 -->
            <g id="svg-gcb1" onclick="toggleBreaker('gcb1')" class="cursor-pointer">
              <rect x="35" y="78" width="40" height="32" rx="4" fill="#0f172a" stroke="#64748b" stroke-width="1.5" />
              <line id="svg-gcb1-blade" x1="55" y1="83" x2="43" y2="105" stroke="#10b981" stroke-width="2.5" />
              <text x="55" y="122" text-anchor="middle" fill="#cbd5e1" font-size="9" font-weight="bold">GCB 1</text>
            </g>

            <!-- BREAKER: ACB 1 (TNB INCOMER) -->
            <g id="svg-acb1" onclick="toggleBreaker('acb1')" class="cursor-pointer">
              <rect x="130" y="78" width="40" height="32" rx="4" fill="#0f172a" stroke="#64748b" stroke-width="1.5" />
              <line id="svg-acb1-blade" x1="150" y1="83" x2="150" y2="105" stroke="#ef4444" stroke-width="2.5" />
              <text x="150" y="122" text-anchor="middle" fill="#cbd5e1" font-size="9" font-weight="bold">ACB 1</text>
            </g>

            <!-- BREAKER: GCB 2 -->
            <g id="svg-gcb2" onclick="toggleBreaker('gcb2')" class="cursor-pointer">
              <rect x="635" y="78" width="40" height="32" rx="4" fill="#0f172a" stroke="#64748b" stroke-width="1.5" />
              <line id="svg-gcb2-blade" x1="655" y1="83" x2="643" y2="105" stroke="#10b981" stroke-width="2.5" />
              <text x="655" y="122" text-anchor="middle" fill="#cbd5e1" font-size="9" font-weight="bold">GCB 2</text>
            </g>

            <!-- Vertical Lines from Breakers to Main Busbars -->
            <line id="line-g1-bot" x1="55" y1="110" x2="55" y2="155" stroke="#334155" stroke-width="3" />
            <line id="line-tnb-bot" x1="150" y1="110" x2="150" y2="155" stroke="#10b981" stroke-width="3" />
            <line id="line-g2-bot" x1="655" y1="110" x2="655" y2="155" stroke="#334155" stroke-width="3" />

            <!-- MAIN BUSBAR SECTION 1 (Left) -->
            <line id="busbar-sec1" x1="25" y1="155" x2="345" y2="155" class="busbar-live" stroke-width="6" stroke-linecap="round" />
            <text x="28" y="146" fill="#94a3b8" font-size="9" font-weight="bold">BUSBAR SECTION 1 (415V)</text>

            <!-- BUS COUPLER BREAKER (Center) -->
            <g id="svg-coupler" onclick="toggleBreaker('coupler')" class="cursor-pointer">
              <rect x="355" y="140" width="50" height="30" rx="4" fill="#0f172a" stroke="#64748b" stroke-width="1.5" />
              <line id="svg-coupler-blade" x1="362" y1="155" x2="398" y2="155" stroke="#ef4444" stroke-width="2.5" />
              <text x="380" y="133" text-anchor="middle" fill="#cbd5e1" font-size="9" font-weight="bold">BUS COUPLER</text>
            </g>

            <!-- MAIN BUSBAR SECTION 2 (Right) -->
            <line id="busbar-sec2" x1="415" y1="155" x2="735" y2="155" class="busbar-live" stroke-width="6" stroke-linecap="round" />
            <text x="732" y="146" text-anchor="end" fill="#94a3b8" font-size="9" font-weight="bold">BUSBAR SECTION 2 (415V)</text>

            <!-- LOAD FEEDERS (Bottom) -->
            <!-- Feeder 1: Chiller Plant (160 kW) -->
            <g transform="translate(110, 155)" onclick="toggleLoad('chiller')" class="cursor-pointer">
              <line id="line-load-chiller" x1="0" y1="0" x2="0" y2="45" stroke="#10b981" stroke-width="2.5" />
              <rect x="-16" y="45" width="32" height="24" rx="3" fill="#0f172a" stroke="#475569" />
              <line id="svg-load-chiller-blade" x1="0" y1="48" x2="0" y2="66" stroke="#ef4444" stroke-width="2" />
              <line x1="0" y1="69" x2="0" y2="95" stroke="#475569" stroke-width="2" />
              <rect x="-52" y="95" width="104" height="44" rx="5" fill="#111827" stroke="#334155" />
              <text x="0" y="113" text-anchor="middle" fill="#e2e8f0" font-size="9" font-weight="bold">CHILLER PLANT</text>
              <text id="svg-chiller-kw" x="0" y="128" text-anchor="middle" fill="#38bdf8" font-size="10" font-weight="bold">160 kW [ON]</text>
            </g>

            <!-- Feeder 2: Lift & Escalator (90 kW) -->
            <g transform="translate(265, 155)" onclick="toggleLoad('lift')" class="cursor-pointer">
              <line id="line-load-lift" x1="0" y1="0" x2="0" y2="45" stroke="#10b981" stroke-width="2.5" />
              <rect x="-16" y="45" width="32" height="24" rx="3" fill="#0f172a" stroke="#475569" />
              <line id="svg-load-lift-blade" x1="0" y1="48" x2="0" y2="66" stroke="#ef4444" stroke-width="2" />
              <line x1="0" y1="69" x2="0" y2="95" stroke="#475569" stroke-width="2" />
              <rect x="-52" y="95" width="104" height="44" rx="5" fill="#111827" stroke="#334155" />
              <text x="0" y="113" text-anchor="middle" fill="#e2e8f0" font-size="9" font-weight="bold">LIFT &amp; HVAC</text>
              <text id="svg-lift-kw" x="0" y="128" text-anchor="middle" fill="#38bdf8" font-size="10" font-weight="bold">90 kW [ON]</text>
            </g>

            <!-- Feeder 3: Essential / Server Room (70 kW) -->
            <g transform="translate(535, 155)" onclick="toggleLoad('essential')" class="cursor-pointer">
              <line id="line-load-essential" x1="0" y1="0" x2="0" y2="45" stroke="#10b981" stroke-width="2.5" />
              <rect x="-16" y="45" width="32" height="24" rx="3" fill="#0f172a" stroke="#475569" />
              <line id="svg-load-essential-blade" x1="0" y1="48" x2="0" y2="66" stroke="#ef4444" stroke-width="2" />
              <line x1="0" y1="69" x2="0" y2="95" stroke="#475569" stroke-width="2" />
              <rect x="-58" y="95" width="116" height="44" rx="5" fill="#111827" stroke="#334155" />
              <text x="0" y="113" text-anchor="middle" fill="#e2e8f0" font-size="9" font-weight="bold">ESSENTIAL LOAD</text>
              <text id="svg-essential-kw" x="0" y="128" text-anchor="middle" fill="#38bdf8" font-size="10" font-weight="bold">70 kW [ON]</text>
            </g>

            <!-- Legend -->
            <g transform="translate(650, 260)">
              <circle cx="0" cy="0" r="4" fill="#ef4444" />
              <text x="10" y="3" fill="#94a3b8" font-size="8">CLOSED (ON)</text>
              <circle cx="0" cy="16" r="4" fill="#10b981" />
              <text x="10" y="19" fill="#94a3b8" font-size="8">OPEN (OFF)</text>
            </g>
          </svg>
        </div>
      </div>

      <!-- SYNCHROSCOPE & CHECK-SYNC PANEL -->
      <div id="sync-panel-container" class="bg-[#111317] border border-[#1f242d] rounded-xl p-3.5 shadow-lg relative">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-slate-800">
          <div class="flex items-center gap-2">
            <span id="sync-ready-led" class="w-3 h-3 rounded-full bg-slate-600"></span>
            <h2 class="font-bold text-sm tracking-wider uppercase text-white">Synchronising Panel (Synchroscope &amp; Check-Sync)</h2>
          </div>

          <!-- Incoming Generator Selector for Sync -->
          <div class="flex items-center gap-1.5 bg-[#090a0d] p-1 rounded-lg border border-slate-800">
            <button id="sync-sel-g1" onclick="setSyncTarget(1)" class="px-2.5 py-1 rounded text-[11px] font-mono font-bold text-slate-400 hover:text-white">
              INCOMING: GEN 1
            </button>
            <button id="sync-sel-g2" onclick="setSyncTarget(2)" class="px-2.5 py-1 rounded text-[11px] font-mono font-bold bg-cyan-600 text-white">
              INCOMING: GEN 2
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-12 gap-4 mt-3 items-center">
          <!-- Analog Rotating Synchroscope Dial (5 cols) -->
          <div class="md:col-span-5 flex flex-col items-center justify-center bg-[#090a0d] border border-slate-800 rounded-xl p-3">
            <div class="relative w-44 h-44">
              <svg viewBox="0 0 200 200" class="w-full h-full">
                <!-- Outer Bezel -->
                <circle cx="100" cy="100" r="94" fill="#0d1015" stroke="#334155" stroke-width="4" />
                <circle cx="100" cy="100" r="84" fill="none" stroke="#1e293b" stroke-width="1.5" />

                <!-- Safe Sync Window Arc at 12 o'clock (-10 deg to +10 deg) -->
                <path d="M 85 17 A 84 84 0 0 1 115 17" fill="none" stroke="#10b981" stroke-width="7" stroke-linecap="round" />
                <polygon points="100,6 94,18 106,18" fill="#10b981" />

                <!-- Dial Tick Marks -->
                <g stroke="#64748b" stroke-width="1.5">
                  <line x1="100" y1="16" x2="100" y2="26" stroke="#10b981" stroke-width="2.5" />
                  <line x1="184" y1="100" x2="174" y2="100" />
                  <line x1="100" y1="184" x2="100" y2="174" />
                  <line x1="16" y1="100" x2="26" y2="100" />
                  <line x1="159" y1="41" x2="152" y2="48" />
                  <line x1="159" y1="159" x2="152" y2="152" />
                  <line x1="41" y1="159" x2="48" y2="152" />
                  <line x1="41" y1="41" x2="48" y2="48" />
                </g>

                <!-- SLOW / FAST Labels & Curved Arrows -->
                <text x="48" y="68" fill="#f59e0b" font-size="10" font-family="JetBrains Mono" font-weight="bold">SLOW</text>
                <text x="124" y="68" fill="#38bdf8" font-size="10" font-family="JetBrains Mono" font-weight="bold">FAST</text>
                <text x="100" y="148" text-anchor="middle" fill="#64748b" font-size="9" font-family="JetBrains Mono">SYNCHROSCOPE</text>

                <!-- Rotating Needle -->
                <g id="synchroscope-needle" transform="rotate(0 100 100)">
                  <line x1="100" y1="115" x2="100" y2="24" stroke="#ef4444" stroke-width="3.5" stroke-linecap="round" />
                  <polygon points="100,18 95,30 105,30" fill="#ef4444" />
                  <circle cx="100" cy="100" r="8" fill="#1e293b" stroke="#94a3b8" stroke-width="2" />
                </g>
              </svg>
            </div>

            <!-- Double Sync Lamps (Dark Method) -->
            <div class="flex items-center gap-4 mt-2">
              <div class="flex items-center gap-1.5">
                <span id="sync-lamp-1" class="w-4 h-4 rounded-full bg-amber-500/20 border border-amber-500/50 transition-all duration-75"></span>
                <span class="text-[10px] font-mono text-slate-400">LAMP L1</span>
              </div>
              <div class="flex items-center gap-1.5">
                <span id="sync-lamp-2" class="w-4 h-4 rounded-full bg-amber-500/20 border border-amber-500/50 transition-all duration-75"></span>
                <span class="text-[10px] font-mono text-slate-400">LAMP L2</span>
              </div>
            </div>
          </div>

          <!-- Digital Differential Readouts & Sync Controls (7 cols) -->
          <div class="md:col-span-7 flex flex-col gap-2.5">
            <div class="grid grid-cols-3 gap-2">
              <div class="bg-[#090a0d] border border-slate-800 rounded-lg p-2.5">
                <div class="text-[10px] font-mono text-slate-400">ΔV (VOLT DIFF)</div>
                <div id="sync-dv" class="text-base font-mono font-bold text-white mt-0.5">0.0 V</div>
                <div class="text-[9px] font-mono text-slate-500">Limit: &lt; 5.0 V</div>
              </div>
              <div class="bg-[#090a0d] border border-slate-800 rounded-lg p-2.5">
                <div class="text-[10px] font-mono text-slate-400">Δf (SLIP FREQ)</div>
                <div id="sync-df" class="text-base font-mono font-bold text-white mt-0.5">0.00 Hz</div>
                <div class="text-[9px] font-mono text-slate-500">Limit: &lt; 0.20 Hz</div>
              </div>
              <div class="bg-[#090a0d] border border-slate-800 rounded-lg p-2.5">
                <div class="text-[10px] font-mono text-slate-400">Δφ (PHASE)</div>
                <div id="sync-phase" class="text-base font-mono font-bold text-white mt-0.5">0°</div>
                <div class="text-[9px] font-mono text-slate-500">Limit: ±10°</div>
              </div>
            </div>

            <!-- Check-Sync Relay Status Banner -->
            <div id="check-sync-banner" class="bg-[#090a0d] border border-slate-800 rounded-lg px-3 py-2 text-xs font-mono text-slate-400 flex items-center justify-between">
              <span>CHECK-SYNC RELAY (25):</span>
              <span id="check-sync-status" class="font-bold text-slate-400">WAITING FOR INCOMING GEN</span>
            </div>

            <!-- Manual Sync Close & Auto-Synchroniser Buttons -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1">
              <button id="btn-manual-sync" onclick="attemptManualSyncClose()" class="btn-industrial py-2.5 px-3 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-mono font-bold text-xs uppercase tracking-wide">
                ⚡ MANUAL SYNC CLOSE
              </button>
              <button id="btn-auto-sync" onclick="toggleAutoSync()" class="btn-industrial py-2.5 px-3 rounded-lg bg-cyan-700 hover:bg-cyan-600 text-white font-mono font-bold text-xs uppercase tracking-wide">
                🤖 AUTO-SYNCHRONISER: OFF
              </button>
            </div>

            <!-- Load Sharing / Droop Quick Balance (Visible when Parallel) -->
            <div class="bg-[#090a0d] border border-slate-800 rounded-lg px-3 py-2 flex items-center justify-between gap-2">
              <span class="text-[11px] font-mono text-slate-400">PARALLEL kW LOAD SHARING:</span>
              <button onclick="autoBalanceLoadSharing()" class="px-2.5 py-1 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 text-[11px] font-mono text-emerald-300">
                ⚖️ Equalize kW (50/50)
              </button>
            </div>
          </div>
        </div>
      </div>

    </section>

    <!-- RIGHT COLUMN: GENERATOR 2 CONTROL PANEL (3 cols on xl) -->
    <section id="gen2-panel-container" class="xl:col-span-3 bg-[#111317] border border-[#1f242d] rounded-xl p-3.5 flex flex-col justify-between gap-3 shadow-lg relative">
      <div>
        <!-- Panel Header -->
        <div class="flex items-center justify-between pb-2.5 border-b border-slate-800">
          <div class="flex items-center gap-2">
            <span id="g2-status-led" class="w-3 h-3 rounded-full bg-slate-600"></span>
            <h2 class="font-bold text-sm tracking-wider uppercase text-white">Generator 2 (500 kVA)</h2>
          </div>
          <span id="g2-state-badge" class="px-2 py-0.5 text-[10px] font-mono font-bold rounded bg-slate-800 text-slate-400 border border-slate-700">
            STANDBY / OFF
          </span>
        </div>

        <!-- Telemetry Digital Readouts Grid -->
        <div class="grid grid-cols-3 gap-2 mt-3">
          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2">
            <div class="text-[10px] font-mono text-slate-400">RPM</div>
            <div id="g2-rpm" class="text-base sm:text-lg font-mono font-bold text-emerald-400 mt-0.5">0</div>
            <div class="w-full bg-slate-800 h-1 rounded-full mt-1 overflow-hidden">
              <div id="g2-rpm-bar" class="bg-emerald-500 h-full transition-all duration-150" style="width: 0%"></div>
            </div>
          </div>

          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2">
            <div class="text-[10px] font-mono text-slate-400">OIL PRS</div>
            <div class="text-base sm:text-lg font-mono font-bold text-cyan-400 mt-0.5">
              <span id="g2-oil">0.0</span><span class="text-[10px] text-slate-500 ml-0.5">Bar</span>
            </div>
            <div class="w-full bg-slate-800 h-1 rounded-full mt-1 overflow-hidden">
              <div id="g2-oil-bar" class="bg-cyan-500 h-full transition-all duration-150" style="width: 0%"></div>
            </div>
          </div>

          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2">
            <div class="text-[10px] font-mono text-slate-400">COOLANT</div>
            <div class="text-base sm:text-lg font-mono font-bold text-amber-400 mt-0.5">
              <span id="g2-temp">31</span><span class="text-[10px] text-slate-500 ml-0.5">°C</span>
            </div>
            <div class="w-full bg-slate-800 h-1 rounded-full mt-1 overflow-hidden">
              <div id="g2-temp-bar" class="bg-amber-500 h-full transition-all duration-150" style="width: 27%"></div>
            </div>
          </div>
        </div>

        <!-- Electrical Output Meters -->
        <div class="grid grid-cols-2 gap-2 mt-2.5">
          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2.5 flex justify-between items-center">
            <div>
              <div class="text-[10px] font-mono text-slate-400">VOLTS (L-L)</div>
              <div class="text-lg font-mono font-bold text-white"><span id="g2-volt">0.0</span> <span class="text-xs text-slate-500">V</span></div>
            </div>
            <div class="text-right">
              <div class="text-[10px] font-mono text-slate-400">FREQ</div>
              <div class="text-lg font-mono font-bold text-emerald-400"><span id="g2-freq">0.00</span> <span class="text-xs text-slate-500">Hz</span></div>
            </div>
          </div>

          <div class="bg-[#090a0d] border border-slate-800/90 rounded-lg p-2.5 flex justify-between items-center">
            <div>
              <div class="text-[10px] font-mono text-slate-400">ACTIVE PWR</div>
              <div class="text-lg font-mono font-bold text-cyan-300"><span id="g2-kw">0</span> <span class="text-xs text-slate-500">kW</span></div>
            </div>
            <div class="text-right">
              <div class="text-[10px] font-mono text-slate-400">CURRENT</div>
              <div class="text-lg font-mono font-bold text-slate-200"><span id="g2-amp">0</span> <span class="text-xs text-slate-500">A</span></div>
            </div>
          </div>
        </div>

        <!-- Engine Start / Stop Controls -->
        <div class="mt-3 pt-3 border-t border-slate-800/80">
          <div class="text-[11px] font-mono text-slate-400 uppercase mb-1.5">Engine Control (Enjin)</div>
          <div class="grid grid-cols-2 gap-2">
            <button id="g2-btn-start" onclick="startGenerator(2)" class="btn-industrial py-2 px-3 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-mono font-bold text-xs uppercase tracking-wider">
              ▶ START GEN 2
            </button>
            <button id="g2-btn-stop" onclick="stopGenerator(2)" class="btn-industrial py-2 px-3 rounded-lg bg-rose-700 hover:bg-rose-600 text-white font-mono font-bold text-xs uppercase tracking-wider">
              ■ STOP GEN 2
            </button>
          </div>
        </div>

        <!-- Governor Speed (Hz / kW Droop) & AVR Voltage Trim -->
        <div class="mt-3 space-y-2.5">
          <div class="bg-[#0d0f13] border border-slate-800 rounded-lg p-2.5">
            <div class="flex justify-between text-[11px] font-mono mb-1.5">
              <span class="text-slate-400">GOVERNOR SPEED / kW</span>
              <span id="g2-gov-offset" class="text-emerald-400">+0.00 Hz</span>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="adjustGovernor(2, -0.15)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                - LOWER (Hz/kW)
              </button>
              <button onclick="adjustGovernor(2, 0.15)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                + RAISE (Hz/kW)
              </button>
            </div>
          </div>

          <div class="bg-[#0d0f13] border border-slate-800 rounded-lg p-2.5">
            <div class="flex justify-between text-[11px] font-mono mb-1.5">
              <span class="text-slate-400">AVR EXCITATION (VOLTS)</span>
              <span id="g2-avr-offset" class="text-cyan-400">415.0 V</span>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="adjustAVR(2, -1.5)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                - VOLT TRIM
              </button>
              <button onclick="adjustAVR(2, 1.5)" class="btn-industrial py-1.5 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-xs font-semibold text-slate-200">
                + VOLT TRIM
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- GCB 2 Breaker Control -->
      <div class="pt-3 border-t border-slate-800">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-mono font-bold text-slate-300">GCB 2 BREAKER</span>
          <span id="gcb2-badge" class="px-2 py-0.5 rounded text-[11px] font-mono font-bold bg-emerald-950 text-emerald-400 border border-emerald-700/60">
            OPEN (OFF)
          </span>
        </div>
        <div class="grid grid-cols-2 gap-2">
          <button onclick="toggleBreaker('gcb2', true)" class="btn-industrial py-2 rounded-lg bg-red-600 hover:bg-red-500 text-white font-mono font-bold text-xs">
            CLOSE GCB 2
          </button>
          <button onclick="toggleBreaker('gcb2', false)" class="btn-industrial py-2 rounded-lg bg-emerald-700 hover:bg-emerald-600 text-white font-mono font-bold text-xs">
            OPEN GCB 2
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- EVENT & ALARM LOG PANEL -->
  <footer class="max-w-[1600px] w-full mx-auto px-3 sm:px-4 pb-16">
    <div class="bg-[#111317] border border-[#1f242d] rounded-xl p-3.5 shadow-lg">
      <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-800">
        <div class="flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-cyan-400"></span>
          <h3 class="text-xs font-mono font-bold uppercase tracking-wider text-slate-200">
            SCADA Event &amp; Protection Alarm Log (Log Peristiwa &amp; Penggera)
          </h3>
        </div>
        <button onclick="clearEventLog()" class="px-2.5 py-1 rounded bg-slate-800 hover:bg-slate-700 text-[11px] font-mono text-slate-400 hover:text-white">
          Clear Log
        </button>
      </div>
      <div id="event-log-list" class="mt-2 h-32 overflow-y-auto space-y-1 font-mono text-xs pr-1">
        <!-- Log entries injected dynamically -->
      </div>
    </div>
  </footer>

  <!-- BOTTOM ACCESS STATUS BAR (Full Access Unlocked by Default, Toggleable for Testing) -->
  <div id="bottom-access-bar" class="fixed bottom-0 inset-x-0 z-40 bg-[#0d1210] border-t border-emerald-800/60 px-4 py-2 text-xs">
    <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-2">
      <div id="bottom-bar-status" class="flex items-center gap-2 font-mono">
        <span class="px-2 py-0.5 rounded bg-emerald-600 text-white font-bold text-[11px]">FULL ACCESS</span>
        <span class="text-emerald-200 uppercase tracking-wide">
          UNLOCKED · ALL STAGES (1–5) · GENERATOR 2 AND SYNCHRONISING ENABLED
        </span>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="toggleAccessMode()" class="px-3 py-1 rounded bg-slate-800 hover:bg-slate-700 border border-slate-600 font-mono text-[11px] text-slate-200">
          Switch Demo / Full Access
        </button>
      </div>
    </div>
  </div>

  <!-- CUSTOM MODAL / MESSAGE BOX FOR ALERTS OR DEMO LOCK NOTICE -->
  <div id="custom-modal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-[#13161d] border border-slate-700 rounded-xl max-w-md w-full p-5 shadow-2xl">
      <div class="flex items-center gap-2.5 mb-2">
        <span id="modal-icon" class="text-xl">⚠️</span>
        <h3 id="modal-title" class="font-bold text-base text-white">Notis Sistem</h3>
      </div>
      <p id="modal-body" class="text-sm text-slate-300 leading-relaxed mb-4"></p>
      <div class="flex justify-end gap-2">
        <button id="modal-unlock-btn" onclick="unlockFromModal()" class="hidden px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-mono text-xs font-bold">
          UNLOCK FULL ACCESS NOW
        </button>
        <button onclick="closeModal()" class="px-4 py-2 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-mono text-xs font-semibold">
          Tutup
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. SYSTEM STATE & CONFIGURATION
    // =========================================================================
    let isFullAccess = true; // Unlocked by default as requested
    let soundEnabled = true;
    let audioCtx = null;
    let currentStage = 1;

    const STAGES = [
      {
        id: 1,
        short: "STAGE 1: GRID NORMAL",
        objective: "STAGE 1: Operasi Grid Normal. TNB Incomer (ACB 1) & Bus Coupler tertutup membekalkan 320 kW kepada Chiller, Lift & Essential Load."
      },
      {
        id: 2,
        short: "STAGE 2: MAINS FAIL & G1",
        objective: "STAGE 2: Gangguan Bekalan TNB (Blackout). Hidupkan Generator 1 (START GEN 1), tunggu 1500 RPM / 415V stabil, dan tutup GCB 1 pada dead busbar."
      },
      {
        id: 3,
        short: "STAGE 3: GEN 2 & SYNC",
        objective: "STAGE 3: Hidupkan Gen 2, laraskan Governor (Hz) & AVR (Volts) supaya ΔV < 5V, Δf < 0.2Hz, dan jarum Synchroscope di zon hijau (±10°) sebelum MANUAL SYNC CLOSE."
      },
      {
        id: 4,
        short: "STAGE 4: LOAD SHARING",
        objective: "STAGE 4: Operasi Selari (Parallel). Gunakan kawalan Governor (+/-) atau Equalize kW untuk berkongsi beban aktif (kW) secara seimbang antara Gen 1 dan Gen 2."
      },
      {
        id: 5,
        short: "STAGE 5: GRID RESTORE",
        objective: "STAGE 5: Pemulihan TNB Grid. Segerakkan (Sync) semula dengan Grid atau lakukan pemindahan beban lembut (Soft Unloading) dan matikan generator."
      }
    ];

    const state = {
      tnbAvailable: true,
      tnbVolt: 415.0,
      tnbFreq: 50.00,
      tnbPhase: 0,

      breakers: {
        acb1: true,     // TNB Grid Incomer
        gcb1: false,    // Generator 1 Breaker
        gcb2: false,    // Generator 2 Breaker
        coupler: true,  // Busbar Section 1 <-> Section 2 Coupler
      },

      loads: {
        chiller: { active: true, kw: 160, section: 1 },
        lift: { active: true, kw: 90, section: 1 },
        essential: { active: true, kw: 70, section: 2 },
      },

      gen1: {
        running: false,
        starting: false,
        rpm: 0,
        targetRpm: 0,
        oilBar: 0.0,
        tempC: 32.0,
        govTrimHz: 0.20, // Slight droop offset
        avrVoltSet: 415.0,
        volt: 0.0,
        freq: 0.00,
        phase: 45,
        kw: 0,
        amp: 0,
        fault: null
      },

      gen2: {
        running: false,
        starting: false,
        rpm: 0,
        targetRpm: 0,
        oilBar: 0.0,
        tempC: 31.0,
        govTrimHz: 0.35, // Slightly faster so synchroscope rotates clockwise (FAST)
        avrVoltSet: 416.5,
        volt: 0.0,
        freq: 0.00,
        phase: 190,
        kw: 0,
        amp: 0,
        fault: null
      },

      syncTarget: 2, // 1 or 2
      autoSyncActive: false,
      activeAlarms: []
    };

    // =========================================================================
    // 2. WEB AUDIO API (SYNTHETIC INDUSTRIAL TONES - NO EXTERNAL URLs)
    // =========================================================================
    function playTone(type) {
      if (!soundEnabled) return;
      try {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') audioCtx.resume();

        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);

        const now = audioCtx.currentTime;
        if (type === 'breaker') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(140, now);
          osc.frequency.exponentialRampToValueAtTime(55, now + 0.12);
          gain.gain.setValueAtTime(0.25, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.13);
          osc.start(now);
          osc.stop(now + 0.14);
        } else if (type === 'alarm') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(880, now);
          osc.frequency.setValueAtTime(660, now + 0.15);
          gain.gain.setValueAtTime(0.18, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.32);
          osc.start(now);
          osc.stop(now + 0.33);
        } else if (type === 'click') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(520, now);
          gain.gain.setValueAtTime(0.08, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.05);
          osc.start(now);
          osc.stop(now + 0.06);
        }
      } catch (e) {
        // Ignore audio errors if blocked by browser policy
      }
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('btn-sound').textContent = soundEnabled ? '🔊 AUDIO: ON' : '🔇 AUDIO: OFF';
    }

    // =========================================================================
    // 3. EVENT & ALARM LOGGING
    // =========================================================================
    function logEvent(message, level = 'INFO') {
      const container = document.getElementById('event-log-list');
      const now = new Date();
      const timeStr = now.toTimeString().split(' ')[0];

      let colorClass = 'text-slate-300';
      let badgeClass = 'bg-slate-800 text-slate-300';
      if (level === 'ALARM') {
        colorClass = 'text-rose-300';
        badgeClass = 'bg-rose-950 text-rose-400 border border-rose-700';
      } else if (level === 'WARN') {
        colorClass = 'text-amber-300';
        badgeClass = 'bg-amber-950 text-amber-400 border border-amber-700';
      } else if (level === 'SUCCESS') {
        colorClass = 'text-emerald-300';
        badgeClass = 'bg-emerald-950 text-emerald-400 border border-emerald-700';
      }

      const row = document.createElement('div');
      row.className = `flex items-start gap-2 py-0.5 border-b border-slate-800/40 ${colorClass}`;
      row.innerHTML = `
        <span class="text-slate-500 shrink-0">[${timeStr}]</span>
        <span class="px-1.5 py-0 rounded text-[10px] font-bold shrink-0 ${badgeClass}">${level}</span>
        <span>${message}</span>
      `;
      container.prepend(row);

      // Keep max 60 logs
      while (container.children.length > 60) {
        container.removeChild(container.lastChild);
      }
    }

    function clearEventLog() {
      document.getElementById('event-log-list').innerHTML = '';
      logEvent('Log peristiwa dibersihkan oleh operator.', 'INFO');
    }

    function triggerAlarm(code, description) {
      if (!state.activeAlarms.includes(code)) {
        state.activeAlarms.push(code);
      }
      playTone('alarm');
      logEvent(`PENGGERA [${code}]: ${description}`, 'ALARM');
      updateAlarmHeader();
    }

    function resetAllAlarms() {
      state.activeAlarms = [];
      state.gen1.fault = null;
      state.gen2.fault = null;
      playTone('click');
      logEvent('Semua penggera dan perlindungan relay telah ditetapkan semula (Alarm Reset).', 'SUCCESS');
      updateAlarmHeader();
    }

    function updateAlarmHeader() {
      const led = document.getElementById('global-alarm-led');
      const txt = document.getElementById('global-alarm-text');
      const btn = document.getElementById('btn-reset-alarms');

      if (state.activeAlarms.length > 0) {
        led.className = 'w-2.5 h-2.5 rounded-full bg-red-500 led-red alarm-blink';
        txt.textContent = `ALARM (${state.activeAlarms.length}) - CLICK RESET`;
        btn.classList.add('border-red-500', 'bg-red-950/60', 'text-red-200');
      } else {
        led.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500 led-green';
        txt.textContent = 'SYSTEM NORMAL';
        btn.classList.remove('border-red-500', 'bg-red-950/60', 'text-red-200');
      }
    }

    // =========================================================================
    // 4. ACCESS MODE & STAGES MANAGEMENT
    // =========================================================================
    function toggleAccessMode() {
      isFullAccess = !isFullAccess;
      playTone('click');
      renderAccessUI();
      renderStages();
      if (!isFullAccess && currentStage > 2) {
        selectStage(1);
      }
    }

    function unlockFromModal() {
      isFullAccess = true;
      closeModal();
      renderAccessUI();
      renderStages();
      logEvent('Full Access diaktifkan! Semua Stage (1–5), Gen 2 & Synchronising dibuka.', 'SUCCESS');
    }

    function renderAccessUI() {
      const badge = document.getElementById('access-badge');
      const toggleBtn = document.getElementById('btn-toggle-access');
      const bottomBar = document.getElementById('bottom-access-bar');
      const bottomStatus = document.getElementById('bottom-bar-status');

      if (isFullAccess) {
        badge.textContent = 'FULL ACCESS UNLOCKED';
        badge.className = 'px-2 py-0.5 text-[10px] font-mono font-bold uppercase rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/40';
        toggleBtn.textContent = 'Mode: Full Access (Switch to Demo)';
        bottomBar.className = 'fixed bottom-0 inset-x-0 z-40 bg-[#0d1210] border-t border-emerald-800/60 px-4 py-2 text-xs';
        bottomStatus.innerHTML = `
          <span class="px-2 py-0.5 rounded bg-emerald-600 text-white font-bold text-[11px]">FULL ACCESS</span>
          <span class="text-emerald-200 uppercase tracking-wide">UNLOCKED · ALL STAGES (1–5) · GENERATOR 2 AND SYNCHRONISING ENABLED</span>
        `;
      } else {
        badge.textContent = 'FREE DEMO MODE';
        badge.className = 'px-2 py-0.5 text-[10px] font-mono font-bold uppercase rounded bg-amber-500/20 text-amber-300 border border-amber-500/40';
        toggleBtn.textContent = 'Mode: Free Demo (Unlock Full)';
        bottomBar.className = 'fixed bottom-0 inset-x-0 z-40 bg-[#180d0d] border-t border-red-900/70 px-4 py-2 text-xs';
        bottomStatus.innerHTML = `
          <span class="px-2 py-0.5 rounded bg-emerald-700 text-white font-bold text-[11px]">FREE</span>
          <span class="text-rose-200 uppercase tracking-wide">DEMO · STAGE 1–2 ONLY · GENERATOR 2 AND SYNCHRONISING LOCKED</span>
        `;
      }
    }

    function renderStages() {
      const container = document.getElementById('stage-buttons-container');
      container.innerHTML = '';

      STAGES.forEach((st) => {
        const locked = !isFullAccess && st.id > 2;
        const active = currentStage === st.id;
        const btn = document.createElement('button');
        btn.className = `px-3 py-1.5 rounded-lg font-mono text-xs font-semibold whitespace-nowrap border transition-all flex items-center gap-1.5 ${
          active
            ? 'bg-emerald-600/20 border-emerald-500 text-emerald-300'
            : locked
            ? 'bg-slate-900/60 border-slate-800 text-slate-500 hover:border-slate-700'
            : 'bg-[#14171f] border-slate-800 text-slate-300 hover:bg-slate-800'
        }`;
        btn.innerHTML = `${locked ? '🔒 ' : ''}${st.short}`;
        btn.onclick = () => {
          if (locked) {
            showModal(
              'Modul Dikunci (Free Demo Mode)',
              `Stage ${st.id}, Generator 2, dan fungsi Synchronising dikunci dalam mod Demo. Klik butang di bawah untuk membuka akses penuh (Full Access).`,
              true
            );
            return;
          }
          selectStage(st.id);
        };
        container.appendChild(btn);
      });
    }

    function selectStage(stageId) {
      currentStage = stageId;
      playTone('click');
      renderStages();
      const stageObj = STAGES.find((s) => s.id === stageId);
      if (stageObj) {
        document.getElementById('stage-objective-text').innerHTML = `<strong class="text-emerald-400 font-mono">${stageObj.short}:</strong> ${stageObj.objective}`;
      }
    }

    function applyStagePreset(stageId) {
      resetAllAlarms();
      state.autoSyncActive = false;

      if (stageId === 1) {
        state.tnbAvailable = true;
        state.breakers = { acb1: true, gcb1: false, gcb2: false, coupler: true };
        stopGenerator(1, true);
        stopGenerator(2, true);
        logEvent('Preset Stage 1 dimuatkan: Operasi TNB Grid Normal.', 'INFO');
      } else if (stageId === 2) {
        state.tnbAvailable = false;
        state.breakers = { acb1: false, gcb1: false, gcb2: false, coupler: true };
        stopGenerator(1, true);
        stopGenerator(2, true);
        logEvent('Preset Stage 2 dimuatkan: TNB Grid Blackout! Sedia untuk menghidupkan Gen 1.', 'WARN');
      } else if (stageId === 3) {
        state.tnbAvailable = false;
        state.breakers = { acb1: false, gcb1: true, gcb2: false, coupler: true };
        instantRunGenerator(1, 50.00, 415.0);
        instantRunGenerator(2, 50.25, 416.5);
        setSyncTarget(2);
        logEvent('Preset Stage 3 dimuatkan: Gen 1 membekalkan Busbar. Gen 2 sedang berjalan dan sedia untuk Synchronising.', 'INFO');
      } else if (stageId === 4) {
        state.tnbAvailable = false;
        state.breakers = { acb1: false, gcb1: true, gcb2: true, coupler: true };
        instantRunGenerator(1, 50.30, 415.0);
        instantRunGenerator(2, 50.05, 415.0);
        logEvent('Preset Stage 4 dimuatkan: Gen 1 & Gen 2 selari (Parallel). Seimbangkan pembahagian kW.', 'INFO');
      } else if (stageId === 5) {
        state.tnbAvailable = true;
        state.breakers = { acb1: false, gcb1: true, gcb2: true, coupler: true };
        instantRunGenerator(1, 50.10, 415.0);
        instantRunGenerator(2, 50.10, 415.0);
        logEvent('Preset Stage 5 dimuatkan: Bekalan TNB Grid pulih (415V 50Hz). Tutup ACB 1 selepas buka GCB atau lakukan pemindahan beban.', 'INFO');
      }
    }

    // =========================================================================
    // 5. GENERATOR ENGINE, GOVERNOR & AVR CONTROLS
    // =========================================================================
    function checkFeatureLock(featureName) {
      if (!isFullAccess) {
        showModal(
          `${featureName} Dikunci dalam Mod Demo`,
          `Dalam mod Free Demo, hanya Stage 1–2 dan Generator 1 dibenarkan. Aktifkan Full Access untuk mengawal ${featureName}.`,
          true
        );
        return true;
      }
      return false;
    }

    function startGenerator(num) {
      if (num === 2 && checkFeatureLock('Generator 2')) return;
      const g = num === 1 ? state.gen1 : state.gen2;
      if (g.fault) {
        showModal('Fault Aktif', `Sila tekan "SYSTEM NORMAL / RESET" sebelum menghidupkan Generator ${num}.`, false);
        return;
      }
      if (g.running || g.starting) return;

      g.starting = true;
      g.targetRpm = 1500;
      playTone('click');
      logEvent(`Generator ${num}: Urutan mula enjin (Cranking -> Rated 1500 RPM) dimulakan...`, 'INFO');
    }

    function stopGenerator(num, silent = false) {
      const g = num === 1 ? state.gen1 : state.gen2;
      const brkKey = num === 1 ? 'gcb1' : 'gcb2';

      if (state.breakers[brkKey]) {
        state.breakers[brkKey] = false;
        if (!silent) logEvent(`GCB ${num} dibuka secara automatik sebelum mematikan enjin Generator ${num}.`, 'WARN');
      }
      g.running = false;
      g.starting = false;
      g.targetRpm = 0;
      g.kw = 0;
      g.amp = 0;
      if (!silent) {
        playTone('click');
        logEvent(`Generator ${num}: Enjin dihentikan (Cool-down / Stop).`, 'INFO');
      }
    }

    function instantRunGenerator(num, freqTarget, voltTarget) {
      const g = num === 1 ? state.gen1 : state.gen2;
      g.starting = false;
      g.running = true;
      g.rpm = 1500;
      g.targetRpm = 1500;
      g.oilBar = 4.6;
      g.tempC = 76;
      g.govTrimHz = freqTarget - 50.0;
      g.avrVoltSet = voltTarget;
      g.freq = freqTarget;
      g.volt = voltTarget;
    }

    function adjustGovernor(num, deltaHz) {
      if (num === 2 && checkFeatureLock('Generator 2 Governor')) return;
      const g = num === 1 ? state.gen1 : state.gen2;
      g.govTrimHz = Math.max(-2.5, Math.min(2.5, Number((g.govTrimHz + deltaHz).toFixed(2))));
      playTone('click');
    }

    function adjustAVR(num, deltaV) {
      if (num === 2 && checkFeatureLock('Generator 2 AVR')) return;
      const g = num === 1 ? state.gen1 : state.gen2;
      g.avrVoltSet = Math.max(380, Math.min(445, Number((g.avrVoltSet + deltaV).toFixed(1))));
      playTone('click');
    }

    function autoBalanceLoadSharing() {
      if (checkFeatureLock('Load Sharing')) return;
      if (!state.breakers.gcb1 || !state.breakers.gcb2) {
        logEvent('Load Sharing memerlukan kedua-dua GCB 1 dan GCB 2 tertutup secara selari.', 'WARN');
        return;
      }
      const avgTrim = Number(((state.gen1.govTrimHz + state.gen2.govTrimHz) / 2).toFixed(2));
      state.gen1.govTrimHz = avgTrim;
      state.gen2.govTrimHz = avgTrim;
      playTone('click');
      logEvent('Governor Droop diselaraskan: Beban aktif (kW) dikongsi sama rata 50% / 50% antara Gen 1 dan Gen 2.', 'SUCCESS');
    }

    // =========================================================================
    // 6. CIRCUIT BREAKER & SYNCHRONISING LOGIC
    // =========================================================================
    function toggleTnbMains() {
      state.tnbAvailable = !state.tnbAvailable;
      const btn = document.getElementById('btn-tnb-fail');
      if (!state.tnbAvailable) {
        state.breakers.acb1 = false;
        btn.textContent = '🔌 RESTORE TNB GRID';
        btn.className = 'btn-industrial px-2.5 py-1.5 rounded-lg bg-emerald-600/20 hover:bg-emerald-600/30 border border-emerald-500/50 text-emerald-300 font-mono text-xs font-semibold';
        triggerAlarm('UV-27', 'Bekalan TNB Grid terputus (Undervoltage Trip pada ACB 1)!');
      } else {
        btn.textContent = '⚡ SIMULATE TNB BLACKOUT';
        btn.className = 'btn-industrial px-2.5 py-1.5 rounded-lg bg-amber-600/20 hover:bg-amber-600/30 border border-amber-500/50 text-amber-300 font-mono text-xs font-semibold';
        logEvent('Bekalan TNB Grid (415V 50Hz) telah pulih dan stabil.', 'SUCCESS');
      }
    }

    function toggleLoad(loadKey) {
      const ld = state.loads[loadKey];
      if (!ld) return;
      ld.active = !ld.active;
      playTone('breaker');
      logEvent(`Feeder ${loadKey.toUpperCase()} (${ld.kw} kW) ditukar kepada ${ld.active ? 'CLOSED (ON)' : 'OPEN (OFF)'}.`, 'INFO');
    }

    function getBusbarStatus() {
      // Determine live status of Busbar Section 1 & Section 2
      const tnbLive = state.tnbAvailable && state.breakers.acb1;
      const g1Live = state.gen1.running && state.gen1.volt > 350 && state.breakers.gcb1;
      const g2Live = state.gen2.running && state.gen2.volt > 350 && state.breakers.gcb2;

      let sec1Live = tnbLive || g1Live;
      let sec2Live = g2Live;

      if (state.breakers.coupler) {
        const combined = sec1Live || sec2Live;
        sec1Live = combined;
        sec2Live = combined;
      }

      // Calculate dominant bus voltage & frequency
      let volt = 0;
      let freq = 0;
      let phase = 0;

      if (tnbLive) {
        volt = state.tnbVolt;
        freq = state.tnbFreq;
        phase = state.tnbPhase;
      } else if (g1Live && g2Live) {
        volt = (state.gen1.volt + state.gen2.volt) / 2;
        freq = (state.gen1.freq + state.gen2.freq) / 2;
        phase = state.gen1.phase;
      } else if (g1Live) {
        volt = state.gen1.volt;
        freq = state.gen1.freq;
        phase = state.gen1.phase;
      } else if (g2Live) {
        volt = state.gen2.volt;
        freq = state.gen2.freq;
        phase = state.gen2.phase;
      }

      return { sec1Live, sec2Live, tnbLive, g1Live, g2Live, volt, freq, phase };
    }

    function toggleBreaker(brkName, desiredState = null) {
      if (brkName === 'gcb2' && checkFeatureLock('GCB 2 (Generator 2 Breaker)')) return;

      const current = state.breakers[brkName];
      const next = desiredState !== null ? desiredState : !current;
      if (current === next) return;

      // Opening a breaker is always safe
      if (!next) {
        state.breakers[brkName] = false;
        playTone('breaker');
        logEvent(`Pemutus Litar ${brkName.toUpperCase()} telah DIBUKA (OPEN).`, 'INFO');
        return;
      }

      // Closing logic with Interlock & Check-Sync verification
      const bus = getBusbarStatus();

      if (brkName === 'acb1') {
        if (!state.tnbAvailable) {
          logEvent('Gagal tutup ACB 1: Tiada bekalan voltan dari TNB Grid.', 'WARN');
          return;
        }
        // If Busbar is already energized by Generators, check sync!
        if (bus.sec1Live && (bus.g1Live || bus.g2Live)) {
          const dv = Math.abs(state.tnbVolt - bus.volt);
          const df = Math.abs(state.tnbFreq - bus.freq);
          const dPhase = getShortestAngleDiff(state.tnbPhase, bus.phase);
          if (dv > 5 || df > 0.2 || Math.abs(dPhase) > 10) {
            triggerAlarm('SYNC-25', `OUT-OF-SYNC TRIP! ACB 1 cuba ditutup ke Busbar hidup tanpa penyegerakan (ΔV=${dv.toFixed(1)}V, Δf=${df.toFixed(2)}Hz, Δφ=${Math.round(dPhase)}°).`);
            return;
          }
        }
        state.breakers.acb1 = true;
        playTone('breaker');
        logEvent('ACB 1 (TNB Grid Incomer) DITUTUP (CLOSED).', 'SUCCESS');
      } else if (brkName === 'gcb1') {
        if (!state.gen1.running || state.gen1.volt < 380) {
          logEvent('Interlock GCB 1: Enjin Gen 1 belum mencapai voltan terkadar (380V–415V).', 'WARN');
          return;
        }
        // Check if target busbar is already live
        const targetBusLive = bus.sec1Live;
        if (targetBusLive) {
          verifyAndCloseGenSync(1, bus);
        } else {
          // Dead bus closing allowed immediately
          state.breakers.gcb1 = true;
          playTone('breaker');
          logEvent('GCB 1 DITUTUP pada Dead Busbar. Generator 1 kini membekalkan kuasa ke MSB!', 'SUCCESS');
        }
      } else if (brkName === 'gcb2') {
        if (!state.gen2.running || state.gen2.volt < 380) {
          logEvent('Interlock GCB 2: Enjin Gen 2 belum mencapai voltan terkadar (380V–415V).', 'WARN');
          return;
        }
        const targetBusLive = bus.sec2Live;
        if (targetBusLive) {
          verifyAndCloseGenSync(2, bus);
        } else {
          state.breakers.gcb2 = true;
          playTone('breaker');
          logEvent('GCB 2 DITUTUP pada Dead Busbar. Generator 2 kini membekalkan kuasa ke MSB!', 'SUCCESS');
        }
      } else if (brkName === 'coupler') {
        // If both sides are live from independent sources, require sync
        if (bus.sec1Live && bus.sec2Live && !(bus.tnbLive && !bus.g2Live)) {
          const dv = Math.abs(state.gen1.volt - state.gen2.volt);
          const df = Math.abs(state.gen1.freq - state.gen2.freq);
          const dPhase = getShortestAngleDiff(state.gen1.phase, state.gen2.phase);
          if (dv > 5 || df > 0.2 || Math.abs(dPhase) > 10) {
            triggerAlarm('COUPLER-SYNC', 'OUT-OF-SYNC TRIP! Busbar Section 1 & Section 2 tidak segerak.');
            return;
          }
        }
        state.breakers.coupler = true;
        playTone('breaker');
        logEvent('BUS COUPLER DITUTUP: Busbar Section 1 & Section 2 digabungkan.', 'SUCCESS');
      }
    }

    function verifyAndCloseGenSync(genNum, bus) {
      const g = genNum === 1 ? state.gen1 : state.gen2;
      const brkKey = genNum === 1 ? 'gcb1' : 'gcb2';

      const dv = Math.abs(g.volt - bus.volt);
      const df = Math.abs(g.freq - bus.freq);
      const dPhase = getShortestAngleDiff(g.phase, bus.phase);

      if (dv <= 5.0 && df <= 0.20 && Math.abs(dPhase) <= 10) {
        // Lock phase smoothly on parallel tie
        g.phase = bus.phase;
        state.breakers[brkKey] = true;
        state.autoSyncActive = false;
        playTone('breaker');
        logEvent(`SYNCHRONISED! GCB ${genNum} berjaya ditutup selari dengan Busbar (ΔV=${dv.toFixed(1)}V, Δf=${df.toFixed(2)}Hz, Δφ=${Math.round(dPhase)}°).`, 'SUCCESS');
      } else {
        g.fault = 'OUT_OF_SYNC';
        triggerAlarm(
          `SYNC-TRIP-G${genNum}`,
          `GCB ${genNum} TRIP (Out-of-Sync / Reverse Power)! Ditutup di luar julat selamat: ΔV=${dv.toFixed(1)}V, Δf=${df.toFixed(2)}Hz, Sudut Fasa=${Math.round(dPhase)}°.`
        );
      }
    }

    function setSyncTarget(genNum) {
      if (genNum === 2 && checkFeatureLock('Generator 2 Synchronising')) return;
      state.syncTarget = genNum;
      playTone('click');
      document.getElementById('sync-sel-g1').className =
        genNum === 1
          ? 'px-2.5 py-1 rounded text-[11px] font-mono font-bold bg-cyan-600 text-white'
          : 'px-2.5 py-1 rounded text-[11px] font-mono font-bold text-slate-400 hover:text-white';
      document.getElementById('sync-sel-g2').className =
        genNum === 2
          ? 'px-2.5 py-1 rounded text-[11px] font-mono font-bold bg-cyan-600 text-white'
          : 'px-2.5 py-1 rounded text-[11px] font-mono font-bold text-slate-400 hover:text-white';
    }

    function attemptManualSyncClose() {
      if (checkFeatureLock('Synchronising Panel')) return;
      const target = state.syncTarget;
      toggleBreaker(target === 1 ? 'gcb1' : 'gcb2', true);
    }

    function toggleAutoSync() {
      if (checkFeatureLock('Auto-Synchroniser')) return;
      const target = state.syncTarget;
      const g = target === 1 ? state.gen1 : state.gen2;
      const brkKey = target === 1 ? 'gcb1' : 'gcb2';

      if (state.breakers[brkKey]) {
        logEvent(`GCB ${target} sudah pun tertutup.`, 'INFO');
        return;
      }
      if (!g.running) {
        logEvent(`Hidupkan Generator ${target} terlebih dahulu sebelum mengaktifkan Auto-Synchroniser.`, 'WARN');
        return;
      }

      state.autoSyncActive = !state.autoSyncActive;
      playTone('click');
      if (state.autoSyncActive) {
        logEvent(`Auto-Synchroniser diaktifkan untuk Generator ${target}: Menyelaras Voltan, Frekuensi & Sudut Fasa secara automatik...`, 'INFO');
      } else {
        logEvent('Auto-Synchroniser dimatikan.', 'INFO');
      }
    }

    function getShortestAngleDiff(a, b) {
      let diff = ((a - b + 540) % 360) - 180;
      return diff;
    }

    // =========================================================================
    // 7. PHYSICS & REAL-TIME SIMULATION LOOP (10 Hz / 100ms tick)
    // =========================================================================
    function updatePhysics(dt) {
      // Advance TNB Grid phase
      if (state.tnbAvailable) {
        state.tnbPhase = (state.tnbPhase + state.tnbFreq * 360 * dt) % 360;
      }

      const busBefore = getBusbarStatus();

      // Update each generator
      [1, 2].forEach((num) => {
        const g = num === 1 ? state.gen1 : state.gen2;
        const brkClosed = num === 1 ? state.breakers.gcb1 : state.breakers.gcb2;

        // RPM Ramp up / down
        if (g.starting || g.running) {
          if (g.rpm < g.targetRpm) {
            g.rpm = Math.min(g.targetRpm, g.rpm + 420 * dt);
            if (g.rpm >= 1495) {
              g.starting = false;
              g.running = true;
              logEvent(`Generator ${num}: Kelajuan 1500 RPM & voltan 415V stabil. Sedia menerima beban.`, 'SUCCESS');
            }
          }
        } else {
          if (g.rpm > 0) {
            g.rpm = Math.max(0, g.rpm - 350 * dt);
          }
        }

        // Oil pressure & Coolant temp dynamics
        if (g.rpm > 100) {
          const targetOil = 2.2 + (g.rpm / 1500) * 2.5;
          g.oilBar += (targetOil - g.oilBar) * 3 * dt;
          const loadFactor = g.kw / 400;
          const targetTemp = 74 + loadFactor * 16;
          g.tempC += (targetTemp - g.tempC) * 0.25 * dt;
        } else {
          g.oilBar = Math.max(0, g.oilBar - 1.5 * dt);
          g.tempC += (32 - g.tempC) * 0.15 * dt;
        }

        // Voltage & Frequency output
        if (g.rpm > 600) {
          const rpmRatio = g.rpm / 1500;
          const baseFreq = 50.0 * rpmRatio + g.govTrimHz;
          // If locked to TNB Grid, frequency follows Grid
          if (brkClosed && busBefore.tnbLive) {
            g.freq = state.tnbFreq;
            g.volt = state.tnbVolt;
            g.phase = state.tnbPhase;
          } else {
            g.freq = Number(baseFreq.toFixed(2));
            g.volt = Number((g.avrVoltSet * Math.min(1, rpmRatio * 1.02)).toFixed(1));
            g.phase = (g.phase + g.freq * 360 * dt) % 360;
          }
        } else {
          g.freq = 0;
          g.volt = 0;
        }
      });

      // Auto-Synchroniser active governor & AVR matching
      if (state.autoSyncActive) {
        const target = state.syncTarget;
        const g = target === 1 ? state.gen1 : state.gen2;
        const bus = getBusbarStatus();
        if (g.running && bus.volt > 350) {
          // Match voltage
          const vDiff = bus.volt - g.avrVoltSet;
          g.avrVoltSet += Math.sign(vDiff) * Math.min(Math.abs(vDiff), 6 * dt);

          // Match frequency with slight positive slip (+0.08 Hz) so needle creeps smoothly to 12 o'clock
          const desiredFreq = bus.freq + 0.08;
          const fDiff = desiredFreq - g.freq;
          g.govTrimHz += Math.sign(fDiff) * Math.min(Math.abs(fDiff), 0.35 * dt);

          const dv = Math.abs(g.volt - bus.volt);
          const df = Math.abs(g.freq - bus.freq);
          const dPhase = getShortestAngleDiff(g.phase, bus.phase);
          if (dv <= 3.0 && df <= 0.15 && Math.abs(dPhase) <= 6) {
            verifyAndCloseGenSync(target, bus);
          }
        }
      }

      // Calculate Load Distribution (kW & Amperes)
      const bus = getBusbarStatus();
      let sec1Demand = 0;
      let sec2Demand = 0;

      if (bus.sec1Live) {
        if (state.loads.chiller.active) sec1Demand += state.loads.chiller.kw;
        if (state.loads.lift.active) sec1Demand += state.loads.lift.kw;
      }
      if (bus.sec2Live) {
        if (state.loads.essential.active) sec2Demand += state.loads.essential.kw;
      }

      const totalDemand = sec1Demand + sec2Demand;

      // Distribute kW across active closed sources
      state.gen1.kw = 0;
      state.gen2.kw = 0;

      if (bus.g1Live && bus.g2Live && !bus.tnbLive) {
        // Droop-based active power sharing proportional to governor trim
        const w1 = Math.max(0.1, 1 + state.gen1.govTrimHz * 0.8);
        const w2 = Math.max(0.1, 1 + state.gen2.govTrimHz * 0.8);
        const sumW = w1 + w2;
        state.gen1.kw = Math.round((totalDemand * w1) / sumW);
        state.gen2.kw = totalDemand - state.gen1.kw;
      } else if (bus.g1Live && !bus.tnbLive) {
        state.gen1.kw = state.breakers.coupler ? totalDemand : sec1Demand;
      } else if (bus.g2Live && !bus.tnbLive) {
        state.gen2.kw = state.breakers.coupler ? totalDemand : sec2Demand;
      } else if (bus.tnbLive) {
        // If parallel with grid, generator exports based on governor trim > 0
        if (bus.g1Live) state.gen1.kw = Math.max(0, Math.round(state.gen1.govTrimHz * 180));
        if (bus.g2Live) state.gen2.kw = Math.max(0, Math.round(state.gen2.govTrimHz * 180));
      }

      // 3-Phase Current I = P / (sqrt(3) * V * PF(0.85))
      state.gen1.amp = state.gen1.volt > 100 ? Math.round((state.gen1.kw * 1000) / (1.732 * state.gen1.volt * 0.85)) : 0;
      state.gen2.amp = state.gen2.volt > 100 ? Math.round((state.gen2.kw * 1000) / (1.732 * state.gen2.volt * 0.85)) : 0;
    }

    // =========================================================================
    // 8. RENDER UI & SVG SCHEMATIC
    // =========================================================================
    function renderUI() {
      const bus = getBusbarStatus();

      // Update Gen 1 & Gen 2 Panels
      [1, 2].forEach((num) => {
        const g = num === 1 ? state.gen1 : state.gen2;
        const brkClosed = num === 1 ? state.breakers.gcb1 : state.breakers.gcb2;

        document.getElementById(`g${num}-rpm`).textContent = Math.round(g.rpm);
        document.getElementById(`g${num}-rpm-bar`).style.width = `${Math.min(100, (g.rpm / 1500) * 100)}%`;

        document.getElementById(`g${num}-oil`).textContent = g.oilBar.toFixed(1);
        document.getElementById(`g${num}-oil-bar`).style.width = `${Math.min(100, (g.oilBar / 5.5) * 100)}%`;

        document.getElementById(`g${num}-temp`).textContent = Math.round(g.tempC);
        document.getElementById(`g${num}-temp-bar`).style.width = `${Math.min(100, (g.tempC / 110) * 100)}%`;

        document.getElementById(`g${num}-volt`).textContent = g.volt.toFixed(1);
        document.getElementById(`g${num}-freq`).textContent = g.freq.toFixed(2);
        document.getElementById(`g${num}-kw`).textContent = g.kw;
        document.getElementById(`g${num}-amp`).textContent = g.amp;

        const sign = g.govTrimHz >= 0 ? '+' : '';
        document.getElementById(`g${num}-gov-offset`).textContent = `${sign}${g.govTrimHz.toFixed(2)} Hz`;
        document.getElementById(`g${num}-avr-offset`).textContent = `${g.avrVoltSet.toFixed(1)} V`;

        const led = document.getElementById(`g${num}-status-led`);
        const badge = document.getElementById(`g${num}-state-badge`);
        if (g.fault) {
          led.className = 'w-3 h-3 rounded-full bg-red-500 led-red alarm-blink';
          badge.textContent = 'FAULT TRIP';
          badge.className = 'px-2 py-0.5 text-[10px] font-mono font-bold rounded bg-red-950 text-red-400 border border-red-700';
        } else if (g.running) {
          led.className = 'w-3 h-3 rounded-full bg-emerald-500 led-green';
          badge.textContent = brkClosed ? 'ON LOAD (PARALLEL)' : 'RUNNING READY';
          badge.className = 'px-2 py-0.5 text-[10px] font-mono font-bold rounded bg-emerald-950 text-emerald-300 border border-emerald-700';
        } else if (g.starting) {
          led.className = 'w-3 h-3 rounded-full bg-amber-400 led-amber';
          badge.textContent = 'CRANKING...';
          badge.className = 'px-2 py-0.5 text-[10px] font-mono font-bold rounded bg-amber-950 text-amber-300 border border-amber-700';
        } else {
          led.className = 'w-3 h-3 rounded-full bg-slate-600';
          badge.textContent = 'STANDBY / OFF';
          badge.className = 'px-2 py-0.5 text-[10px] font-mono font-bold rounded bg-slate-800 text-slate-400 border border-slate-700';
        }

        const brkBadge = document.getElementById(`gcb${num}-badge`);
        if (brkClosed) {
          brkBadge.textContent = 'CLOSED (ON)';
          brkBadge.className = 'px-2 py-0.5 rounded text-[11px] font-mono font-bold bg-red-950 text-red-400 border border-red-700/70';
        } else {
          brkBadge.textContent = 'OPEN (OFF)';
          brkBadge.className = 'px-2 py-0.5 rounded text-[11px] font-mono font-bold bg-emerald-950 text-emerald-400 border border-emerald-700/60';
        }
      });

      // Busbar Top Telemetry
      document.getElementById('bus-volt').textContent = bus.volt.toFixed(1);
      document.getElementById('bus-freq').textContent = bus.freq.toFixed(2);

      let activeLoadKw = 0;
      if (bus.sec1Live && state.loads.chiller.active) activeLoadKw += state.loads.chiller.kw;
      if (bus.sec1Live && state.loads.lift.active) activeLoadKw += state.loads.lift.kw;
      if (bus.sec2Live && state.loads.essential.active) activeLoadKw += state.loads.essential.kw;
      document.getElementById('total-load-kw').textContent = activeLoadKw;

      const sources = [];
      if (bus.tnbLive) sources.push('TNB GRID');
      if (bus.g1Live) sources.push('GEN 1');
      if (bus.g2Live) sources.push('GEN 2');
      const srcEl = document.getElementById('active-source-label');
      srcEl.textContent = sources.length > 0 ? sources.join(' + ') : 'DEAD BUS (BLACKOUT)';
      srcEl.className = sources.length > 0 ? 'text-xs font-mono font-bold text-emerald-400 truncate mt-0.5' : 'text-xs font-mono font-bold text-red-400 truncate mt-0.5';

      // SVG Mimic Diagram Updates
      const tnbSvgText = document.getElementById('svg-tnb-status');
      tnbSvgText.textContent = state.tnbAvailable ? '415V • 50.00Hz' : '0V • MAINS FAIL';
      tnbSvgText.setAttribute('fill', state.tnbAvailable ? '#10b981' : '#ef4444');

      document.getElementById('line-tnb-top').setAttribute('stroke', state.tnbAvailable ? '#10b981' : '#334155');
      document.getElementById('line-tnb-bot').setAttribute('stroke', bus.tnbLive ? '#10b981' : '#334155');
      document.getElementById('line-g1-top').setAttribute('stroke', state.gen1.volt > 350 ? '#10b981' : '#334155');
      document.getElementById('line-g1-bot').setAttribute('stroke', bus.g1Live ? '#10b981' : '#334155');
      document.getElementById('line-g2-top').setAttribute('stroke', state.gen2.volt > 350 ? '#10b981' : '#334155');
      document.getElementById('line-g2-bot').setAttribute('stroke', bus.g2Live ? '#10b981' : '#334155');

      // Breaker Blades (Vertical = Closed Red, Tilted = Open Green)
      setBladeSVG('svg-acb1-blade', state.breakers.acb1, 150, 83, 150, 105, 138, 105);
      setBladeSVG('svg-gcb1-blade', state.breakers.gcb1, 55, 83, 55, 105, 43, 105);
      setBladeSVG('svg-gcb2-blade', state.breakers.gcb2, 655, 83, 655, 105, 643, 105);

      const couplerBlade = document.getElementById('svg-coupler-blade');
      if (state.breakers.coupler) {
        couplerBlade.setAttribute('x2', '398');
        couplerBlade.setAttribute('y2', '155');
        couplerBlade.setAttribute('stroke', '#ef4444');
      } else {
        couplerBlade.setAttribute('x2', '395');
        couplerBlade.setAttribute('y2', '144');
        couplerBlade.setAttribute('stroke', '#10b981');
      }

      // Busbar Section Glow
      document.getElementById('busbar-sec1').setAttribute('class', bus.sec1Live ? 'busbar-live' : 'busbar-dead');
      document.getElementById('busbar-sec2').setAttribute('class', bus.sec2Live ? 'busbar-live' : 'busbar-dead');

      // Load Feeders
      updateFeederSVG('chiller', state.loads.chiller.active, bus.sec1Live, 'CHILLER', 160);
      updateFeederSVG('lift', state.loads.lift.active, bus.sec1Live, 'LIFT', 90);
      updateFeederSVG('essential', state.loads.essential.active, bus.sec2Live, 'ESSENTIAL', 70);

      // Synchroscope & Check-Sync Panel Updates
      const incGen = state.syncTarget === 1 ? state.gen1 : state.gen2;
      const syncReadyLed = document.getElementById('sync-ready-led');
      const checkBanner = document.getElementById('check-sync-status');
      const autoSyncBtn = document.getElementById('btn-auto-sync');

      autoSyncBtn.textContent = state.autoSyncActive ? '🤖 AUTO-SYNCHRONISER: ACTIVE' : '🤖 AUTO-SYNCHRONISER: OFF';
      autoSyncBtn.className = state.autoSyncActive
        ? 'btn-industrial py-2.5 px-3 rounded-lg bg-cyan-500 text-slate-950 font-mono font-bold text-xs uppercase tracking-wide animate-pulse'
        : 'btn-industrial py-2.5 px-3 rounded-lg bg-cyan-700 hover:bg-cyan-600 text-white font-mono font-bold text-xs uppercase tracking-wide';

      if (incGen.running && bus.volt > 350) {
        const dv = Math.abs(incGen.volt - bus.volt);
        const df = incGen.freq - bus.freq;
        const dPhase = getShortestAngleDiff(incGen.phase, bus.phase);

        document.getElementById('sync-dv').textContent = `${dv.toFixed(1)} V`;
        document.getElementById('sync-df').textContent = `${df >= 0 ? '+' : ''}${df.toFixed(2)} Hz`;
        document.getElementById('sync-phase').textContent = `${Math.round(dPhase)}°`;

        // Rotate Synchroscope Needle
        document.getElementById('synchroscope-needle').setAttribute('transform', `rotate(${dPhase} 100 100)`);

        // Dark Lamp Method brightness proportional to sin(dPhase/2)
        const rad = (dPhase * Math.PI) / 180;
        const brightness = Math.abs(Math.sin(rad / 2));
        const lampAlpha = (0.1 + brightness * 0.9).toFixed(2);
        const lampShadow = brightness > 0.3 ? `0 0 ${Math.round(brightness * 14)}px rgba(245, 158, 11, ${lampAlpha})` : 'none';
        ['sync-lamp-1', 'sync-lamp-2'].forEach((id) => {
          const el = document.getElementById(id);
          el.style.backgroundColor = `rgba(245, 158, 11, ${lampAlpha})`;
          el.style.boxShadow = lampShadow;
        });

        const inWindow = dv <= 5.0 && Math.abs(df) <= 0.20 && Math.abs(dPhase) <= 10;
        if (inWindow) {
          syncReadyLed.className = 'w-3 h-3 rounded-full bg-emerald-400 led-green';
          checkBanner.textContent = 'IN SYNC WINDOW — READY TO CLOSE';
          checkBanner.className = 'font-bold text-emerald-400';
        } else {
          syncReadyLed.className = 'w-3 h-3 rounded-full bg-amber-400 led-amber';
          checkBanner.textContent = 'OUT OF SYNC — ADJUST GOV / AVR';
          checkBanner.className = 'font-bold text-amber-400';
        }
      } else {
        document.getElementById('sync-dv').textContent = '-- V';
        document.getElementById('sync-df').textContent = '-- Hz';
        document.getElementById('sync-phase').textContent = '--°';
        document.getElementById('synchroscope-needle').setAttribute('transform', 'rotate(0 100 100)');
        syncReadyLed.className = 'w-3 h-3 rounded-full bg-slate-600';
        checkBanner.textContent = bus.volt <= 350 ? 'DEAD BUS (NO SYNC NEEDED)' : 'START INCOMING GENERATOR';
        checkBanner.className = 'font-bold text-slate-400';
      }
    }

    function setBladeSVG(id, isClosed, x1, y1, x2Closed, y2Closed, x2Open, y2Open) {
      const el = document.getElementById(id);
      if (isClosed) {
        el.setAttribute('x2', x2Closed);
        el.setAttribute('y2', y2Closed);
        el.setAttribute('stroke', '#ef4444');
      } else {
        el.setAttribute('x2', x2Open);
        el.setAttribute('y2', y2Open);
        el.setAttribute('stroke', '#10b981');
      }
    }

    function updateFeederSVG(key, isClosed, busLive, label, kw) {
      const energized = isClosed && busLive;
      document.getElementById(`line-load-${key}`).setAttribute('stroke', energized ? '#10b981' : '#334155');
      const blade = document.getElementById(`svg-load-${key}-blade`);
      if (isClosed) {
        blade.setAttribute('x2', '0');
        blade.setAttribute('stroke', '#ef4444');
      } else {
        blade.setAttribute('x2', '-8');
        blade.setAttribute('stroke', '#10b981');
      }
      const kwText = document.getElementById(`svg-${key}-kw`);
      kwText.textContent = isClosed ? `${energized ? kw : 0} kW [ON]` : '0 kW [OFF]';
      kwText.setAttribute('fill', energized ? '#38bdf8' : '#64748b');
    }

    // =========================================================================
    // 9. MODAL DIALOG HELPERS
    // =========================================================================
    function showModal(title, body, showUnlockBtn = false) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-body').textContent = body;
      const unlockBtn = document.getElementById('modal-unlock-btn');
      if (showUnlockBtn) {
        unlockBtn.classList.remove('hidden');
      } else {
        unlockBtn.classList.add('hidden');
      }
      document.getElementById('custom-modal').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('custom-modal').classList.add('hidden');
    }

    // =========================================================================
    // 10. INITIALIZATION
    // =========================================================================
    window.onload = function () {
      renderAccessUI();
      renderStages();
      selectStage(1);
      logEvent('Sistem SCADA MSB & Dual Generator Simulator dimulakan (Full Access Unlocked).', 'SUCCESS');
      logEvent('TNB Grid Incomer (ACB 1) aktif membekalkan 320 kW kepada beban bangunan.', 'INFO');

      // Main 10Hz Simulation Loop
      setInterval(() => {
        updatePhysics(0.1);
        renderUI();
      }, 100);
    };
  </script>
</body>
</html>
