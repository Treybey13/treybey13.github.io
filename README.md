<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>AI Fruit Evolution — Neuroevolution Sandbox</title>
    <!-- Tailwind CSS for responsive layout & utility styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tone.js for synthesized audio feedback (no external audio URLs needed) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <!-- Google Fonts: Space Grotesk for game display & Inter for crisp UI text -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">

    <style>
        /* Custom Theme & Game Aesthetics */
        :root {
            --bg-deep: #070b14;
            --bg-panel: rgba(15, 23, 42, 0.82);
            --border-glow: rgba(56, 189, 248, 0.22);
            --accent-cyan: #22d3ee;
            --accent-emerald: #34d399;
            --accent-amber: #fbbf24;
            --accent-rose: #fb7185;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            background: radial-gradient(circle at 20% 10%, #101c38 0%, #070b14 55%, #04070d 100%);
            color: #e2e8f0;
            min-height: 100vh;
            overflow-x: hidden;
            margin: 0;
        }

        h1, h2, h3, .font-display {
            font-family: 'Space Grotesk', sans-serif;
        }

        /* Glassmorphic lab panels */
        .glass-panel {
            background: var(--bg-panel);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(148, 163, 184, 0.16);
            box-shadow: 0 12px 32px -8px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.06);
        }

        /* Arena Container with glowing petri-dish rim */
        .arena-wrapper {
            position: relative;
            width: 100%;
            height: 58vh;
            min-height: 360px;
            max-height: 640px;
            border-radius: 1.25rem;
            overflow: hidden;
            background: radial-gradient(circle at center, #0d172a 0%, #070d19 100%);
            border: 2px solid rgba(56, 189, 248, 0.28);
            box-shadow:
                0 0 0 1px rgba(56, 189, 248, 0.12),
                0 20px 50px -12px rgba(0, 0, 0, 0.75),
                inset 0 0 60px rgba(14, 165, 233, 0.07);
        }

        @media (min-width: 1024px) {
            .arena-wrapper {
                height: 64vh;
                min-height: 460px;
            }
        }

        /* Game canvas fills container cleanly and prevents touch scrolling while dragging fruit */
        #gameCanvas {
            display: block;
            width: 100%;
            height: 100%;
            touch-action: none;
            cursor: crosshair;
        }

        #brainCanvas, #chartCanvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* Tactile Game Buttons with gradients, bevels, and bubble hover effects */
        .game-btn {
            position: relative;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            font-weight: 600;
            font-size: 0.875rem;
            padding: 0.6rem 1.05rem;
            border-radius: 0.85rem;
            border: 1px solid rgba(255, 255, 255, 0.14);
            color: #f8fafc;
            background: linear-gradient(180deg, rgba(51, 65, 85, 0.9) 0%, rgba(30, 41, 59, 0.95) 100%);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.16);
            transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.18s ease, background 0.2s ease, border-color 0.2s ease;
            cursor: pointer;
            user-select: none;
        }

        .game-btn:hover {
            transform: translateY(-2px);
            border-color: rgba(56, 189, 248, 0.55);
            box-shadow: 0 7px 18px rgba(14, 165, 233, 0.22), inset 0 1px 0 rgba(255, 255, 255, 0.24);
        }

        .game-btn:active {
            transform: translateY(1px) scale(0.97);
        }

        .game-btn-primary {
            background: linear-gradient(135deg, #0ea5e9 0%, #2563eb 100%);
            border-color: rgba(125, 211, 252, 0.5);
            box-shadow: 0 5px 16px rgba(14, 165, 233, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.3);
        }

        .game-btn-primary:hover {
            box-shadow: 0 8px 22px rgba(14, 165, 233, 0.5), inset 0 1px 0 rgba(255, 255, 255, 0.4);
        }

        .game-btn-emerald {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            border-color: rgba(110, 231, 183, 0.5);
            box-shadow: 0 5px 16px rgba(16, 185, 129, 0.32), inset 0 1px 0 rgba(255, 255, 255, 0.28);
        }

        .game-btn-amber {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
            border-color: rgba(253, 230, 138, 0.55);
            color: #0f172a;
            box-shadow: 0 5px 16px rgba(245, 158, 11, 0.32), inset 0 1px 0 rgba(255, 255, 255, 0.38);
        }

        .game-btn-rose {
            background: linear-gradient(135deg, #f43f5e 0%, #be123c 100%);
            border-color: rgba(253, 164, 175, 0.45);
            box-shadow: 0 5px 14px rgba(244, 63, 94, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.25);
        }

        .game-btn.active-toggle {
            background: linear-gradient(135deg, #06b6d4 0%, #0284c7 100%);
            border-color: rgba(165, 243, 252, 0.7);
            box-shadow: 0 0 16px rgba(34, 211, 238, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.35);
        }

        .game-btn.active-danger {
            background: linear-gradient(135deg, #ef4444 0%, #991b1b 100%);
            border-color: rgba(252, 165, 165, 0.75);
            box-shadow: 0 0 18px rgba(239, 68, 68, 0.5), inset 0 1px 0 rgba(255, 255, 255, 0.3);
        }

        /* Speed pill group */
        .speed-pill {
            padding: 0.45rem 0.75rem;
            border-radius: 0.65rem;
            font-size: 0.8rem;
            font-weight: 700;
            color: #94a3b8;
            transition: all 0.16s ease;
            cursor: pointer;
            border: 1px solid transparent;
        }

        .speed-pill:hover {
            color: #f8fafc;
            background: rgba(255, 255, 255, 0.08);
        }

        .speed-pill.active {
            color: #070b14;
            background: linear-gradient(135deg, #38bdf8, #34d399);
            box-shadow: 0 2px 10px rgba(56, 189, 248, 0.4);
        }

        /* Custom sleek range slider */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            height: 6px;
            border-radius: 999px;
            background: rgba(148, 163, 184, 0.25);
            outline: none;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: linear-gradient(135deg, #38bdf8, #34d399);
            border: 2px solid #0f172a;
            cursor: pointer;
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.6);
            transition: transform 0.15s ease;
        }

        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.18);
        }

        /* Stage badge pulse animation */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(52, 211, 153, 0.4); }
            50% { box-shadow: 0 0 0 8px rgba(52, 211, 153, 0); }
        }

        .stage-pulse {
            animation: softPulse 2.4s infinite;
        }

        /* Toast notification animation */
        #toastBox {
            transition: opacity 0.28s ease, transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
    </style>
</head>
<body class="p-3 sm:p-5 lg:p-6">

    <!-- Main Centered App Container -->
    <div class="max-w-7xl mx-auto flex flex-col gap-4">

        <!-- Header Bar -->
        <header class="glass-panel rounded-2xl px-4 py-3 sm:px-6 sm:py-4 flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div class="flex items-center gap-3">
                <!-- Inline SVG Emblem -->
                <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-cyan-400/20 to-emerald-400/20 border border-cyan-400/40 flex items-center justify-center shrink-0 shadow-lg shadow-cyan-500/10">
                    <svg width="28" height="28" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <circle cx="13" cy="18" r="8" fill="#22d3ee" fill-opacity="0.25" stroke="#22d3ee" stroke-width="2"/>
                        <circle cx="15.5" cy="15.5" r="2" fill="#f8fafc"/>
                        <circle cx="11" cy="16" r="1.5" fill="#f8fafc"/>
                        <path d="M7 22C4.5 24 3 26.5 2 28" stroke="#34d399" stroke-width="2.2" stroke-linecap="round"/>
                        <circle cx="24" cy="9" r="5" fill="#fb7185"/>
                        <path d="M24 4C25 2.2 27 1.8 28.5 2.5" stroke="#34d399" stroke-width="2" stroke-linecap="round"/>
                    </svg>
                </div>
                <div>
                    <div class="flex items-center gap-2 flex-wrap">
                        <h1 class="text-xl sm:text-2xl font-bold tracking-tight bg-gradient-to-r from-cyan-300 via-emerald-300 to-amber-200 bg-clip-text text-transparent">
                            AI Fruit Evolution
                        </h1>
                        <span id="stageBadge" class="stage-pulse text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-400/15 text-amber-300 border border-amber-400/35">
                            Stage 1: Clumsy Wobblers
                        </span>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-400 mt-0.5">
                        Drag or tap anywhere in the dish to move the fruit — watch dumb AIs evolve brains to hunt it down!
                    </p>
                </div>
            </div>

            <!-- Live Quick Stats Strip -->
            <div class="grid grid-cols-3 sm:grid-cols-5 gap-2 sm:gap-2.5 shrink-0">
                <div class="bg-slate-900/70 border border-slate-700/60 rounded-xl px-3 py-1.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Gen</div>
                    <div id="statGen" class="font-display text-lg sm:text-xl font-bold text-cyan-300 leading-tight">1</div>
                </div>
                <div class="bg-slate-900/70 border border-slate-700/60 rounded-xl px-3 py-1.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Eaten</div>
                    <div id="statEaten" class="font-display text-lg sm:text-xl font-bold text-rose-400 leading-tight">0</div>
                </div>
                <div class="bg-slate-900/70 border border-slate-700/60 rounded-xl px-3 py-1.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Alive</div>
                    <div id="statAlive" class="font-display text-lg sm:text-xl font-bold text-sky-300 leading-tight">48</div>
                </div>
                <div class="bg-slate-900/70 border border-slate-700/60 rounded-xl px-3 py-1.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Smartest</div>
                    <div id="statBest" class="font-display text-lg sm:text-xl font-bold text-emerald-300 leading-tight">0</div>
                </div>
                <div class="bg-slate-900/70 border border-slate-700/60 rounded-xl px-3 py-1.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Time</div>
                    <div id="statTime" class="font-display text-lg sm:text-xl font-bold text-amber-300 leading-tight">12s</div>
                </div>
            </div>
        </header>

        <!-- Primary Controls Bar (Placed Outside the Game Canvas) -->
        <section class="glass-panel rounded-2xl p-3 sm:px-5 flex flex-wrap items-center justify-center lg:justify-between gap-2.5 sm:gap-3">
            <!-- Left Playback & Evolution Buttons -->
            <div class="flex flex-wrap items-center justify-center gap-2">
                <button id="btnPause" class="game-btn game-btn-primary" title="Pause or Resume Simulation">
                    <svg id="iconPause" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="4" width="4" height="16" rx="1"/><rect x="14" y="4" width="4" height="16" rx="1"/></svg>
                    <svg id="iconPlay" class="hidden" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
                    <span id="txtPause">Pause</span>
                </button>

                <button id="btnNextGen" class="game-btn game-btn-emerald" title="Evolve immediately to the next generation">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><polygon points="5 4 15 12 5 20 5 4"/><line x1="19" y1="5" x2="19" y2="19"/></svg>
                    <span>Next Gen</span>
                </button>

                <!-- Speed Selector Group -->
                <div class="flex items-center bg-slate-900/80 border border-slate-700/70 rounded-xl p-1 gap-0.5" role="group" aria-label="Simulation Speed">
                    <button class="speed-pill active" data-speed="1">1x</button>
                    <button class="speed-pill" data-speed="2">2x</button>
                    <button class="speed-pill" data-speed="5">5x</button>
                    <button class="speed-pill" data-speed="14" title="Fast-forward evolution">Turbo</button>
                </div>
            </div>

            <!-- Right Interactive Challenge & Sandbox Controls -->
            <div class="flex flex-wrap items-center justify-center gap-2">
                <button id="btnMoveRandom" class="game-btn game-btn-amber" title="Jump the fruit to a random spot">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 3 21 3 21 8"/><line x1="4" y1="20" x2="21" y2="3"/><polyline points="21 16 21 21 16 21"/><line x1="15" y1="15" x2="21" y2="21"/><line x1="4" y1="4" x2="9" y2="9"/></svg>
                    <span>Jump Fruit</span>
                </button>

                <button id="btnAutoFruit" class="game-btn" title="Automatically relocate the fruit each generation to train smarter tracking">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 1 1-9-9c2.52 0 4.93 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/></svg>
                    <span>Auto-Move: Off</span>
                </button>

                <button id="btnObstacles" class="game-btn" title="Add or remove petri-dish barriers for the AI to navigate around">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="8"/><line x1="4.93" y1="4.93" x2="19.07" y2="19.07"/></svg>
                    <span>Barriers: Off</span>
                </button>

                <button id="btnPredators" class="game-btn" title="Unleash stalking predators — AIs will evolve to dodge them!">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2L15 8L21 9L16.5 14L18 20L12 17L6 20L7.5 14L3 9L9 8L12 2Z"/><circle cx="9.5" cy="11.5" r="1" fill="currentColor"/><circle cx="14.5" cy="11.5" r="1" fill="currentColor"/></svg>
                    <span>Predators: Off</span>
                </button>

                <button id="btnSound" class="game-btn active-toggle" title="Toggle synthesized sound effects">
                    <svg id="iconSoundOn" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/></svg>
                    <svg id="iconSoundOff" class="hidden" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/></svg>
                    <span class="hidden sm:inline">SFX</span>
                </button>

                <button id="btnReset" class="game-btn game-btn-rose" title="Wipe all brains and restart from dumb Gen 1">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/></svg>
                    <span>Reset</span>
                </button>
            </div>
        </section>

        <!-- Main Workspace Grid: Left/Top Arena Canvas, Right/Bottom Neural Lab Inspector -->
        <main class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-stretch">

            <!-- Game Canvas Column -->
            <div class="lg:col-span-8 flex flex-col gap-3">
                <div class="arena-wrapper" id="arenaContainer">
                    <canvas id="gameCanvas"></canvas>

                    <!-- Non-blocking Floating Progress Bar at Top of Arena -->
                    <div class="pointer-events-none absolute top-0 left-0 right-0 h-1.5 bg-slate-900/70">
                        <div id="genProgressBar" class="h-full bg-gradient-to-r from-cyan-400 via-emerald-400 to-amber-300 transition-all duration-75" style="width: 100%;"></div>
                    </div>

                    <!-- Subtle Toast Notification inside arena (replaces alert/confirm) -->
                    <div id="toastBox" class="pointer-events-none opacity-0 translate-y-2 absolute top-4 left-1/2 -translate-x-1/2 px-4 py-2 rounded-full bg-slate-900/90 border border-cyan-400/40 text-xs sm:text-sm font-semibold text-cyan-200 shadow-xl backdrop-blur-md whitespace-nowrap">
                        Evolution Notice
                    </div>

                    <!-- Interactive Legend Overlay (bottom-left, click-through) -->
                    <div class="pointer-events-none absolute bottom-3 left-3 flex flex-wrap items-center gap-2 text-[11px] text-slate-300/90 bg-slate-950/65 backdrop-blur-md px-3 py-1.5 rounded-xl border border-slate-700/50">
                        <span class="flex items-center gap-1.5">
                            <span class="w-2.5 h-2.5 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24]"></span> Champion AI
                        </span>
                        <span class="text-slate-600">•</span>
                        <span class="flex items-center gap-1.5">
                            <span class="w-2.5 h-2.5 rounded-full bg-rose-400 shadow-[0_0_8px_#fb7185]"></span> Drag/Tap Fruit
                        </span>
                        <span id="legendPredator" class="hidden items-center gap-1.5">
                            <span class="text-slate-600">•</span>
                            <span class="w-2.5 h-2.5 rounded-full bg-red-500 shadow-[0_0_8px_#ef4444]"></span>
                            <span class="text-red-300 font-medium">Predator</span>
                        </span>
                        <span class="hidden sm:inline text-slate-600">•</span>
                        <span class="hidden sm:inline text-cyan-300/90">Tip: Drag fruit away once they learn!</span>
                    </div>
                </div>

                <!-- Fruit Selector & Evolution Controls Strip beneath Canvas -->
                <div class="glass-panel rounded-2xl px-4 py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex items-center gap-2 flex-wrap">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Fruit Type:</span>
                        <div class="flex items-center gap-1.5" id="fruitPicker">
                            <button class="fruit-opt px-2.5 py-1 rounded-lg text-xs font-semibold bg-rose-500/20 border border-rose-400/60 text-rose-200 transition hover:scale-105" data-fruit="apple">🍎 Apple</button>
                            <button class="fruit-opt px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800/70 border border-slate-700 text-slate-300 transition hover:scale-105" data-fruit="berry">🫐 Berry</button>
                            <button class="fruit-opt px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800/70 border border-slate-700 text-slate-300 transition hover:scale-105" data-fruit="peach">🍑 Peach</button>
                            <button class="fruit-opt px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800/70 border border-slate-700 text-slate-300 transition hover:scale-105" data-fruit="star">⭐ Starfruit</button>
                        </div>
                    </div>

                    <!-- Mutation Rate Slider -->
                    <div class="flex items-center gap-3 min-w-[210px]">
                        <label for="mutationSlider" class="text-xs font-semibold text-slate-300 whitespace-nowrap">
                            Mutation: <span id="mutationVal" class="text-cyan-300">14%</span>
                        </label>
                        <input id="mutationSlider" type="range" min="2" max="40" value="14" class="w-full" />
                    </div>
                </div>
            </div>

            <!-- Right Sidebar: Live Neural Network Brain & Evolution Chart -->
            <aside class="lg:col-span-4 flex flex-col gap-4">

                <!-- Live Brain Visualizer Card -->
                <div class="glass-panel rounded-2xl p-4 flex flex-col gap-2.5">
                    <div class="flex items-center justify-between">
                        <div>
                            <h2 class="font-display text-sm sm:text-base font-bold text-slate-100 flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                                Champion Brain (Live)
                            </h2>
                            <p class="text-[11px] text-slate-400">Real-time neural firing of the smartest AI</p>
                        </div>
                        <span id="brainFitnessTag" class="text-xs font-mono font-semibold px-2 py-0.5 rounded-lg bg-cyan-500/15 text-cyan-300 border border-cyan-500/30">
                            Fit: 0
                        </span>
                    </div>
                    <div class="w-full h-52 sm:h-56 rounded-xl bg-slate-950/65 border border-slate-800/80 overflow-hidden relative">
                        <canvas id="brainCanvas"></canvas>
                    </div>
                    <div class="flex items-center justify-between text-[11px] text-slate-400 px-1">
                        <span>Sensors (8)</span>
                        <span>Hidden (7)</span>
                        <span>Motors (2)</span>
                    </div>
                </div>

                <!-- Evolution Progress Graph Card -->
                <div class="glass-panel rounded-2xl p-4 flex flex-col gap-2.5 flex-1">
                    <div class="flex items-center justify-between">
                        <div>
                            <h2 class="font-display text-sm sm:text-base font-bold text-slate-100">Evolution Progress</h2>
                            <p class="text-[11px] text-slate-400">Best vs. Average intelligence per generation</p>
                        </div>
                        <div class="flex items-center gap-2.5 text-[11px]">
                            <span class="flex items-center gap-1 text-emerald-300"><span class="w-2 h-2 rounded-full bg-emerald-400"></span>Best</span>
                            <span class="flex items-center gap-1 text-cyan-300"><span class="w-2 h-2 rounded-full bg-cyan-400"></span>Avg</span>
                        </div>
                    </div>
                    <div class="w-full h-36 sm:h-40 rounded-xl bg-slate-950/65 border border-slate-800/80 overflow-hidden">
                        <canvas id="chartCanvas"></canvas>
                    </div>

                    <!-- Narrative Evolution Log -->
                    <div class="mt-auto bg-slate-900/75 border border-slate-800 rounded-xl p-3">
                        <div class="text-[10px] uppercase tracking-wider font-bold text-cyan-400 mb-1">Lab Observation</div>
                        <p id="evolutionNote" class="text-xs text-slate-300 leading-relaxed">
                            Generation 1 has completely random brains. Watch them wiggle, spin, and stumble while learning how to swim forward!
                        </p>
                    </div>
                </div>

            </aside>
        </main>
    </div>

    <script>
    /**
     * ============================================================================
     * AI FRUIT EVOLUTION — Interactive Neuroevolution Simulation
     * ============================================================================
     * Architecture:
     * 1. NeuralNetwork: Feedforward network (6 inputs -> 6 hidden tanh -> 2 outputs tanh)
     *    with crossover & Gaussian weight mutation.
     * 2. Creature: Autonomous bio-agent with smooth steering/thrust physics,
     *    directional fruit sensors, boundary/obstacle whiskers, animated tail,
     *    and fitness evaluation rewarding movement -> fruit approach -> fruit eating.
     * 3. Simulation Engine: Manages population (48 creatures), elitism, selection,
     *    interactive draggable Fruit, optional circular obstacles, particle bursts,
     *    Tone.js synthesized SFX, and live Brain + Fitness Chart rendering.
     * ============================================================================
     */

    (function () {
        'use strict';

        // ========================================================================
        // 1. CONFIGURATION & CONSTANTS
        // ========================================================================
        const CONFIG = {
            POPULATION_SIZE: 48,
            ELITE_COUNT: 4,
            GEN_DURATION: 12.0,         // Seconds per generation at 1x speed
            FIXED_DT: 1 / 60,           // Deterministic physics step
            CREATURE_RADIUS: 9,
            FRUIT_RADIUS: 18,
            MAX_SPEED: 168,             // Pixels per second
            MAX_TURN_RATE: 5.4,         // Radians per second
            EAT_COOLDOWN: 1.35,         // Seconds before same creature can bite fruit again
            SENSOR_RANGE: 105,          // Obstacle/wall feeler range
            PREDATOR_COUNT: 2,          // Number of stalking predators when enabled
            PREDATOR_RADIUS: 13,        // Predator body radius
            PREDATOR_SPEED: 108,        // Slower than max AI speed so smart AIs can dodge & outrun
            PREDATOR_TURN_RATE: 3.6,    // Predator steering agility
            DANGER_RANGE: 195,          // Distance at which AI creatures sense predator danger
            MUTATION_STRENGTH: 0.42
        };
// ... existing code ... -->
        const SoundEngine = {
            enabled: true,
            ready: false,
            eatSynth: null,
            genSynth: null,
            popSynth: null,
            biteSynth: null,
            lastEatTime: 0,
            lastBiteTime: 0,
            notes: ['C5', 'D5', 'E5', 'G5', 'A5', 'C6', 'D6', 'E6'],

            async init() {
                if (this.ready || typeof Tone === 'undefined') return;
                try {
                    await Tone.start();
                    this.eatSynth = new Tone.PolySynth(Tone.Synth, {
                        oscillator: { type: 'triangle' },
                        envelope: { attack: 0.01, decay: 0.14, sustain: 0.02, release: 0.25 }
                    }).toDestination();
                    this.eatSynth.volume.value = -14;

                    this.genSynth = new Tone.PolySynth(Tone.Synth, {
                        oscillator: { type: 'sine' },
                        envelope: { attack: 0.04, decay: 0.28, sustain: 0.05, release: 0.4 }
                    }).toDestination();
                    this.genSynth.volume.value = -16;

                    this.popSynth = new Tone.MembraneSynth({
                        pitchDecay: 0.03,
                        octaves: 3,
                        envelope: { attack: 0.005, decay: 0.08, sustain: 0, release: 0.08 }
                    }).toDestination();
                    this.popSynth.volume.value = -18;

                    this.biteSynth = new Tone.MembraneSynth({
                        pitchDecay: 0.06,
                        octaves: 4,
                        oscillator: { type: 'sawtooth' },
                        envelope: { attack: 0.005, decay: 0.14, sustain: 0, release: 0.1 }
                    }).toDestination();
                    this.biteSynth.volume.value = -17;

                    this.ready = true;
                } catch (err) {
                    // Fail silently if audio is restricted
                    console.warn('Audio init skipped:', err);
                }
            },

            playEat() {
// ... existing code ... -->
            playPop() {
                if (!this.enabled || !this.ready || !this.popSynth) return;
                try {
                    this.popSynth.triggerAttackRelease('G3', '32n');
                } catch (_) {}
            },

            playBite() {
                if (!this.enabled || !this.ready || !this.biteSynth) return;
                const now = performance.now();
                if (now - this.lastBiteTime < 120) return;
                this.lastBiteTime = now;
                try {
                    this.biteSynth.triggerAttackRelease('C2', '16n');
                } catch (_) {}
            }
        };

        // ========================================================================
        // 4. NEURAL NETWORK CLASS (8 -> 7 -> 2)
        // ========================================================================
        class NeuralNetwork {
            constructor(inputCount = 8, hiddenCount = 7, outputCount = 2) {
                this.inputCount = inputCount;
// ... existing code ... -->
        // ========================================================================
        // 4.5. PREDATOR CLASS (Autonomous Stalking Hunter)
        // ========================================================================
        class Predator {
            constructor(x, y, angle = 0) {
                this.x = x;
                this.y = y;
                this.angle = angle;
                this.speed = CONFIG.PREDATOR_SPEED;
                this.jawPhase = randRange(0, Math.PI * 2);
                this.tailPhase = randRange(0, Math.PI * 2);
                this.chompFlash = 0;
                this.kills = 0;
                this.trail = [];
            }

            /**
             * Actively stalks the closest living AI creature while avoiding walls & barriers
             */
            update(dt, creatures, arenaW, arenaH, obstacles, spawnGrace) {
                this.tailPhase += dt * 11;
                this.jawPhase += dt * (this.chompFlash > 0 ? 26 : 9);
                if (this.chompFlash > 0) {
                    this.chompFlash = Math.max(0, this.chompFlash - dt * 2.5);
                }

                // Locate nearest living AI prey
                let target = null;
                let bestDist = Infinity;
                for (let i = 0; i < creatures.length; i++) {
                    const c = creatures[i];
                    if (!c.alive) continue;
                    const d = Math.hypot(c.x - this.x, c.y - this.y);
                    if (d < bestDist) {
                        bestDist = d;
                        target = c;
                    }
                }

                let desiredAngle = this.angle;
                if (target) {
                    // Slight predictive lead on prey movement
                    const leadTime = Math.min(0.32, bestDist / 420);
                    const tx = target.x + Math.cos(target.angle) * target.speed * leadTime;
                    const ty = target.y + Math.sin(target.angle) * target.speed * leadTime;
                    desiredAngle = Math.atan2(ty - this.y, tx - this.x);
                } else {
                    // Gentle patrol turn if no prey left
                    desiredAngle = this.angle + Math.sin(this.tailPhase * 0.2) * 0.4;
                }

                // Obstacle avoidance steering nudge
                for (let i = 0; i < obstacles.length; i++) {
                    const ob = obstacles[i];
                    const dx = this.x - ob.x;
                    const dy = this.y - ob.y;
                    const dist = Math.hypot(dx, dy);
                    const avoidDist = ob.r + CONFIG.PREDATOR_RADIUS + 34;
                    if (dist < avoidDist && dist > 0.01) {
                        const awayAngle = Math.atan2(dy, dx);
                        const blend = clamp((avoidDist - dist) / avoidDist, 0, 1);
                        desiredAngle = normalizeAngle(desiredAngle + normalizeAngle(awayAngle - desiredAngle) * blend * 0.9);
                    }
                }

                // Smoothly turn toward target
                const diff = normalizeAngle(desiredAngle - this.angle);
                const maxStep = CONFIG.PREDATOR_TURN_RATE * dt;
                this.angle = normalizeAngle(this.angle + clamp(diff, -maxStep, maxStep));

                // Brief slower ramp-up at start of generation so newly spawned AIs have a fair chance to react
                const speedMult = spawnGrace ? 0.58 : (this.chompFlash > 0 ? 0.78 : 1.0);
                const curSpeed = this.speed * speedMult;
                this.x += Math.cos(this.angle) * curSpeed * dt;
                this.y += Math.sin(this.angle) * curSpeed * dt;

                // Keep within arena bounds
                const r = CONFIG.PREDATOR_RADIUS;
                if (this.x < r) { this.x = r; this.angle = normalizeAngle(Math.PI - this.angle); }
                else if (this.x > arenaW - r) { this.x = arenaW - r; this.angle = normalizeAngle(Math.PI - this.angle); }
                if (this.y < r) { this.y = r; this.angle = normalizeAngle(-this.angle); }
                else if (this.y > arenaH - r) { this.y = arenaH - r; this.angle = normalizeAngle(-this.angle); }

                // Resolve barrier collision
                for (let i = 0; i < obstacles.length; i++) {
                    const ob = obstacles[i];
                    const odx = this.x - ob.x;
                    const ody = this.y - ob.y;
                    const odist = Math.hypot(odx, ody);
                    const minSep = r + ob.r;
                    if (odist < minSep && odist > 0.001) {
                        this.x = ob.x + (odx / odist) * minSep;
                        this.y = ob.y + (ody / odist) * minSep;
                    }
                }

                // Store crimson wake trail
                if (this.trail.length === 0 || Math.hypot(this.x - this.trail[this.trail.length - 1].x, this.y - this.trail[this.trail.length - 1].y) > 9) {
                    this.trail.push({ x: this.x, y: this.y });
                    if (this.trail.length > 14) this.trail.shift();
                }
            }
        }

        // ========================================================================
        // 5. CREATURE CLASS (Bio-AI Agent)
        // ========================================================================
        class Creature {
            constructor(spawnX, spawnY, brain = null, hue = null) {
                this.brain = brain || new NeuralNetwork(8, 7, 2);
                this.hue = hue !== null ? ((hue % 360) + 360) % 360 : randRange(155, 290);
                this.reset(spawnX, spawnY);
            }

            reset(spawnX, spawnY) {
// ... existing code ... -->
                // Fitness & Telemetry tracking
                this.alive = true;
                this.wasEaten = false;
                this.survivalTime = 0;
                this.fruitsEaten = 0;
                this.eatCooldown = 0;
                this.firstEatTime = null;
                this.startDistToFruit = null;
                this.minDistToFruit = Infinity;
                this.distanceTraveled = 0;
                this.totalAbsTurn = 0;
                this.wallTime = 0;
                this.avgClosenessAccum = 0;
                this.samples = 0;
                this.fitness = 0;

                // Sensor debug readings for Champion overlay
                this.sensorLeft = 0;
                this.sensorRight = 0;
                this.nearestPred = null;
                this.nearestPredDist = Infinity;
            }
// ... existing code ... -->
            /**
             * Update senses, think with Neural Network, move physics, and evaluate progress
             */
            update(dt, fruit, arenaW, arenaH, obstacles, predators, genElapsed, onEatCallback) {
                if (!this.alive) return;

                this.survivalTime += dt;
                const arenaDiag = Math.hypot(arenaW, arenaH) || 1;
                const dx = fruit.x - this.x;
                const dy = fruit.y - this.y;
                const distToFruit = Math.hypot(dx, dy);

                if (this.startDistToFruit === null) {
                    this.startDistToFruit = Math.max(distToFruit, 40);
                }

                // Relative angle to fruit in creature's local heading space
                const absAngleToFruit = Math.atan2(dy, dx);
                const relAngle = normalizeAngle(absAngleToFruit - this.angle);

                // Whisker sensors at -38 deg and +38 deg
                this.sensorLeft = this.senseRay(this.angle - 0.66, arenaW, arenaH, obstacles);
                this.sensorRight = this.senseRay(this.angle + 0.66, arenaW, arenaH, obstacles);

                // Predator proximity & direction sensors
                let predSin = 0;
                let dangerLevel = 0;
                this.nearestPred = null;
                this.nearestPredDist = Infinity;

                if (predators && predators.length > 0) {
                    for (let i = 0; i < predators.length; i++) {
                        const p = predators[i];
                        const pd = Math.hypot(p.x - this.x, p.y - this.y);
                        if (pd < this.nearestPredDist) {
                            this.nearestPredDist = pd;
                            this.nearestPred = p;
                        }
                    }
                    if (this.nearestPred) {
                        const absPredAngle = Math.atan2(this.nearestPred.y - this.y, this.nearestPred.x - this.x);
                        const relPredAngle = normalizeAngle(absPredAngle - this.angle);
                        dangerLevel = clamp(1 - this.nearestPredDist / CONFIG.DANGER_RANGE, 0, 1);
                        // Scale directional predator signal by proximity so far predators don't distract from fruit
                        predSin = Math.sin(relPredAngle) * (0.25 + 0.75 * dangerLevel);
                    }
                }

                // 8 Sensory Inputs for the Brain
                const inputs = [
                    Math.sin(relAngle),                                // Fruit Left (-) vs Right (+)
                    Math.cos(relAngle),                                // Fruit Front (+) vs Behind (-)
                    clamp(1 - distToFruit / (arenaDiag * 0.75), 0, 1), // Fruit Closeness (Scent strength)
                    this.speed / CONFIG.MAX_SPEED,                     // Current speed
                    this.sensorLeft,                                   // Left wall/obstacle feeler
                    this.sensorRight,                                  // Right wall/obstacle feeler
                    predSin,                                           // Nearest Predator Left (-) vs Right (+)
                    dangerLevel                                        // Predator Danger Proximity [0..1]
                ];

                // Neural Network Decision
// ... existing code ... -->
                // Update live fitness score continuously
                this.computeFitness(arenaDiag, newDist, predators && predators.length > 0);
            }

            /**
             * Multi-stage shaped fitness function:
             * 1. Learning to leave spawn & swim (helps Gen 1 dumb AIs discover motion)
             * 2. Getting closer to the fruit (guides Gen 2-4 toward the target)
             * 3. Staying close / chasing the fruit when moved
             * 4. Massive jackpot for eating the fruit (and eating it quickly!)
             * 5. Survival bonus / death penalty when Predators are prowling
             */
            computeFitness(arenaDiag, currentDist, predatorsActive = false) {
                const netDisplacement = Math.hypot(this.x - this.spawnX, this.y - this.spawnY);

                // Stage 1 reward: discovering forward movement instead of freezing or spinning in place
                const moveScore = Math.min(netDisplacement / 140, 1.0) * 28;

                // Stage 2 reward: closing distance to the fruit
                const startD = this.startDistToFruit || arenaDiag * 0.5;
                const approachRatio = clamp((startD - this.minDistToFruit) / startD, 0, 1);
                const approachScore = approachRatio * 115;

                // Continuous tracking reward: rewards following the fruit wherever the player drags it
                const avgClose = this.samples > 0 ? this.avgClosenessAccum / this.samples : 0;
                const endClose = clamp(1 - currentDist / (arenaDiag * 0.8), 0, 1);
                const trackScore = avgClose * 65 + endClose * 45;

                // Stage 3 reward: Eating the fruit!
                let eatScore = 0;
                if (this.fruitsEaten > 0) {
                    const speedBonus = this.firstEatTime !== null
                        ? Math.max(0, (CONFIG.GEN_DURATION - this.firstEatTime) * 14)
                        : 0;
                    eatScore = 260 + (this.fruitsEaten - 1) * 140 + speedBonus;
                }

                // Predator survival reward & elimination penalty
                let survivalScore = 0;
                if (predatorsActive) {
                    survivalScore = (this.survivalTime / CONFIG.GEN_DURATION) * 75;
                    if (this.wasEaten) {
                        survivalScore -= 55;
                    }
                }

                // Gentle penalties for wall grinding or mindless tight spinning
                const wallPenalty = this.wallTime * 18;
                const spinRatio = this.totalAbsTurn / Math.max(1, netDisplacement * 0.08 + 4);
                const spinPenalty = this.fruitsEaten === 0 && spinRatio > 3.5 ? Math.min(25, (spinRatio - 3.5) * 6) : 0;

                this.fitness = Math.max(1, moveScore + approachScore + trackScore + eatScore + survivalScore - wallPenalty - spinPenalty);
            }
        }
// ... existing code ... -->
                // UI elements
                this.ui = {
                    statGen: document.getElementById('statGen'),
                    statEaten: document.getElementById('statEaten'),
                    statAlive: document.getElementById('statAlive'),
                    statBest: document.getElementById('statBest'),
                    statTime: document.getElementById('statTime'),
                    stageBadge: document.getElementById('stageBadge'),
                    genProgressBar: document.getElementById('genProgressBar'),
                    brainFitnessTag: document.getElementById('brainFitnessTag'),
                    evolutionNote: document.getElementById('evolutionNote'),
                    toastBox: document.getElementById('toastBox'),
                    btnPause: document.getElementById('btnPause'),
                    txtPause: document.getElementById('txtPause'),
                    iconPause: document.getElementById('iconPause'),
                    iconPlay: document.getElementById('iconPlay'),
                    btnNextGen: document.getElementById('btnNextGen'),
                    btnMoveRandom: document.getElementById('btnMoveRandom'),
                    btnAutoFruit: document.getElementById('btnAutoFruit'),
                    btnObstacles: document.getElementById('btnObstacles'),
                    btnPredators: document.getElementById('btnPredators'),
                    legendPredator: document.getElementById('legendPredator'),
                    btnSound: document.getElementById('btnSound'),
                    iconSoundOn: document.getElementById('iconSoundOn'),
                    iconSoundOff: document.getElementById('iconSoundOff'),
                    btnReset: document.getElementById('btnReset'),
                    mutationSlider: document.getElementById('mutationSlider'),
                    mutationVal: document.getElementById('mutationVal')
                };

                // Dimensions
                this.width = 800;
                this.height = 500;
                this.dpr = Math.min(window.devicePixelRatio || 1, 2);

                // Simulation state
                this.generation = 1;
                this.genTimer = 0;
                this.simSpeed = 1;
                this.paused = false;
                this.mutationRate = 0.14;
                this.autoMoveFruit = false;
                this.obstaclesEnabled = false;
                this.predatorsEnabled = false;
                this.fruitThemeKey = 'apple';
                this.userMovedFruitOnce = false;
                this.totalFruitsEatenThisGen = 0;
                this.eatenByPredatorsThisGen = 0;
                this.everAteFruit = false;
                this.everChasedMovedFruit = false;
                this.allTimeBestFitness = 0;

                // Entities
                this.creatures = [];
                this.champion = null;
                this.obstacles = [];
                this.predators = [];
                this.particles = [];
                this.ripples = [];
                this.history = []; // { gen, best, avg, eaters }
// ... existing code ... -->
                        for (const c of this.creatures) {
                            c.x = clamp(c.x * scaleX, CONFIG.CREATURE_RADIUS, newW - CONFIG.CREATURE_RADIUS);
                            c.y = clamp(c.y * scaleY, CONFIG.CREATURE_RADIUS, newH - CONFIG.CREATURE_RADIUS);
                        }

                        for (const p of this.predators) {
                            p.x = clamp(p.x * scaleX, CONFIG.PREDATOR_RADIUS, newW - CONFIG.PREDATOR_RADIUS);
                            p.y = clamp(p.y * scaleY, CONFIG.PREDATOR_RADIUS, newH - CONFIG.PREDATOR_RADIUS);
                        }

                        if (this.obstaclesEnabled) {
                            this.buildObstacles();
                        }
// ... existing code ... -->
            initWorld(freshStart = true) {
                const spawn = this.getSpawnPoint();
                this.generation = 1;
                this.genTimer = 0;
                this.totalFruitsEatenThisGen = 0;
                this.eatenByPredatorsThisGen = 0;
                this.everAteFruit = false;
                this.everChasedMovedFruit = false;
                this.allTimeBestFitness = 0;
                this.history = [];
                this.particles = [];
                this.ripples = [];

                // Place initial fruit across from spawn nest
                if (freshStart) {
                    this.fruit.x = this.width * 0.76;
                    this.fruit.y = this.height * 0.5;
                    this.fruit.targetX = this.fruit.x;
                    this.fruit.targetY = this.fruit.y;
                }

                // Create fresh dumb Generation 1 population
                this.creatures = [];
                for (let i = 0; i < CONFIG.POPULATION_SIZE; i++) {
                    this.creatures.push(new Creature(spawn.x, spawn.y));
                }
                this.champion = this.creatures[0];

                if (this.obstaclesEnabled) {
                    this.buildObstacles();
                } else {
                    this.obstacles = [];
                }

                if (this.predatorsEnabled) {
                    this.spawnPredators();
                } else {
                    this.predators = [];
                }

                this.updateUI();
                this.updateStageAndNarrative(0, 0);
            }

            spawnPredators() {
                this.predators = [];
                const spawnSpots = [
                    { x: this.width * 0.86, y: this.height * 0.16, angle: Math.PI * 0.85 },
                    { x: this.width * 0.86, y: this.height * 0.84, angle: -Math.PI * 0.85 }
                ];
                for (let i = 0; i < CONFIG.PREDATOR_COUNT; i++) {
                    const spot = spawnSpots[i % spawnSpots.length];
                    const px = clamp(spot.x + randRange(-25, 25), 36, this.width - 36);
                    const py = clamp(spot.y + randRange(-25, 25), 36, this.height - 36);
                    this.predators.push(new Predator(px, py, spot.angle));
                }
            }
// ... existing code ... -->
                // Barriers / Obstacles toggle
                this.ui.btnObstacles.addEventListener('click', () => {
                    this.obstaclesEnabled = !this.obstaclesEnabled;
                    this.ui.btnObstacles.classList.toggle('active-toggle', this.obstaclesEnabled);
                    this.ui.btnObstacles.querySelector('span').textContent = `Barriers: ${this.obstaclesEnabled ? 'On' : 'Off'}`;
                    if (this.obstaclesEnabled) {
                        this.buildObstacles();
                        this.showToast('Petri Barriers Added — AIs must use feelers!');
                    } else {
                        this.obstacles = [];
                        this.showToast('Petri Barriers Removed');
                    }
                });

                // Predators toggle
                this.ui.btnPredators.addEventListener('click', () => {
                    this.predatorsEnabled = !this.predatorsEnabled;
                    this.ui.btnPredators.classList.toggle('active-danger', this.predatorsEnabled);
                    this.ui.btnPredators.querySelector('span').textContent = `Predators: ${this.predatorsEnabled ? 'On' : 'Off'}`;
                    this.ui.legendPredator.classList.toggle('hidden', !this.predatorsEnabled);
                    this.ui.legendPredator.classList.toggle('flex', this.predatorsEnabled);

                    if (this.predatorsEnabled) {
                        this.spawnPredators();
                        SoundEngine.playBite();
                        this.showToast('Predators Unleashed! AIs must evolve dodge reflexes!');
                    } else {
                        this.predators = [];
                        SoundEngine.playPop();
                        this.showToast('Predators Removed — Safe Petri Dish');
                    }
                    this.updateStageAndNarrative(this.totalFruitsEatenThisGen, this.champion ? this.champion.fitness : 0);
                });

                // Sound toggle
// ... existing code ... -->
                this.creatures = nextGen;
                this.champion = this.creatures[0];
                this.generation++;
                this.genTimer = 0;
                this.totalFruitsEatenThisGen = 0;
                const prevPredatorKills = this.eatenByPredatorsThisGen;
                this.eatenByPredatorsThisGen = 0;

                if (this.predatorsEnabled) {
                    this.spawnPredators();
                } else {
                    this.predators = [];
                }

                SoundEngine.playNextGen(improved);
                this.updateStageAndNarrative(eatersCount, bestFit, prevPredatorKills);
                this.updateUI();
            }

            updateStageAndNarrative(lastEaters, lastBestFit, prevPredatorKills = 0) {
                const badge = this.ui.stageBadge;
                const note = this.ui.evolutionNote;
                const pctEaters = lastEaters / CONFIG.POPULATION_SIZE;

                if (this.predatorsEnabled) {
                    const survived = Math.max(0, CONFIG.POPULATION_SIZE - prevPredatorKills);
                    if (!this.everAteFruit) {
                        badge.textContent = 'Danger Mode: Evolving Survival';
                        badge.className = 'stage-pulse text-xs font-semibold px-2.5 py-0.5 rounded-full bg-red-500/20 text-red-300 border border-red-400/45';
                        note.textContent = `Predators are hunting! AIs have Pred L/R & Danger neurons — watch survivors pass on dodging instincts while searching for fruit.`;
                    } else if (pctEaters < 0.5) {
                        badge.textContent = 'Danger Mode: Nimble Dodgers';
                        badge.className = 'stage-pulse text-xs font-semibold px-2.5 py-0.5 rounded-full bg-orange-500/20 text-orange-300 border border-orange-400/45';
                        note.textContent = `${survived}/${CONFIG.POPULATION_SIZE} survived the predators and ${lastEaters} reached the fruit! Drag the fruit to lure predators or help the swarm escape.`;
                    } else {
                        badge.textContent = 'Apex Survivors';
                        badge.className = 'stage-pulse text-xs font-semibold px-2.5 py-0.5 rounded-full bg-rose-500/20 text-rose-200 border border-rose-400/50';
                        note.textContent = `Incredible adaptation! The swarm weaves past stalking predators (${survived} survived) while hunting the fruit!`;
                    }
                    return;
                }

                if (this.generation === 1 && !this.everAteFruit) {
// ... existing code ... -->
                // Update all creatures
                let bestAlive = null;
                let bestOverall = this.creatures[0];
                let aliveCount = 0;

                const onCreatureEat = (creature) => {
                    this.totalFruitsEatenThisGen++;
                    this.fruit.biteSquish = 1.0;

                    if (!this.everAteFruit) {
                        this.everAteFruit = true;
                        this.showToast('First Fruit Eaten! Evolution Breakthrough!');
                        this.updateStageAndNarrative(1, creature.fitness);
                    }

                    // Visual particles (reduced slightly during Turbo speed)
                    if (this.simSpeed <= 5 || Math.random() < 0.25) {
                        const theme = FRUIT_THEMES[this.fruitThemeKey];
                        this.spawnSparkle(this.fruit.x, this.fruit.y, theme.sparkle, 7);
                        this.ripples.push({
                            x: this.fruit.x,
                            y: this.fruit.y,
                            r: CONFIG.FRUIT_RADIUS,
                            maxR: CONFIG.FRUIT_RADIUS + 42,
                            alpha: 0.65,
                            color: theme.secondary
                        });
                    }
                    SoundEngine.playEat();
                };

                for (let i = 0; i < this.creatures.length; i++) {
                    const c = this.creatures[i];
                    if (c.alive) {
                        c.update(dt, this.fruit, this.width, this.height, this.obstacles, this.predators, this.genTimer, onCreatureEat);
                        aliveCount++;
                        if (!bestAlive || c.fitness > bestAlive.fitness) {
                            bestAlive = c;
                        }
                    }
                    if (c.fitness > bestOverall.fitness) {
                        bestOverall = c;
                    }
                }

                // Update Predators & check catches
                if (this.predatorsEnabled && this.predators.length > 0) {
                    const spawnGrace = this.genTimer < 1.1;
                    const arenaDiag = Math.hypot(this.width, this.height) || 1;
                    const catchDist = CONFIG.PREDATOR_RADIUS + CONFIG.CREATURE_RADIUS - 1;

                    for (let pIdx = 0; pIdx < this.predators.length; pIdx++) {
                        const pred = this.predators[pIdx];
                        pred.update(dt, this.creatures, this.width, this.height, this.obstacles, spawnGrace);

                        // Check if predator caught any living creature
                        for (let cIdx = 0; cIdx < this.creatures.length; cIdx++) {
                            const c = this.creatures[cIdx];
                            if (!c.alive) continue;
                            if (Math.hypot(pred.x - c.x, pred.y - c.y) < catchDist) {
                                c.alive = false;
                                c.wasEaten = true;
                                c.computeFitness(arenaDiag, Math.hypot(this.fruit.x - c.x, this.fruit.y - c.y), true);
                                pred.kills++;
                                pred.chompFlash = 1.0;
                                this.eatenByPredatorsThisGen++;
                                aliveCount--;

                                if (this.simSpeed <= 5 || Math.random() < 0.25) {
                                    this.spawnSparkle(c.x, c.y, '#ef4444', 9);
                                    this.ripples.push({
                                        x: c.x,
                                        y: c.y,
                                        r: 6,
                                        maxR: 32,
                                        alpha: 0.7,
                                        color: '#f87171'
                                    });
                                }
                                SoundEngine.playBite();
                            }
                        }
                    }
                }

                this.champion = bestAlive || bestOverall;

                // Update particles
// ... existing code ... -->
                // Advance to next generation when timer expires or if predators eliminated everyone
                if (this.genTimer >= CONFIG.GEN_DURATION || (this.predatorsEnabled && aliveCount <= 0)) {
                    this.evolveNextGeneration();
                }
            }

            updateUI() {
                this.ui.statGen.textContent = this.generation;
                this.ui.statEaten.textContent = this.totalFruitsEatenThisGen;
                let aliveNow = 0;
                for (let i = 0; i < this.creatures.length; i++) {
                    if (this.creatures[i].alive) aliveNow++;
                }
                this.ui.statAlive.textContent = aliveNow;
                const bestFit = this.champion ? Math.round(this.champion.fitness) : 0;
                this.ui.statBest.textContent = bestFit;
                const timeLeft = Math.max(0, CONFIG.GEN_DURATION - this.genTimer);
                this.ui.statTime.textContent = `${Math.ceil(timeLeft)}s`;
                this.ui.genProgressBar.style.width = `${clamp((timeLeft / CONFIG.GEN_DURATION) * 100, 0, 100)}%`;
                this.ui.brainFitnessTag.textContent = `Fit: ${bestFit}`;
            }
// ... existing code ... -->
                // Draw Champion's Live Sensor Lines (underneath creatures)
                if (this.champion && this.champion.alive) {
                    this.renderChampionSensors(ctx, this.champion);
                }

                // Draw All Living Creatures (Champion drawn last so it stands out on top)
                for (const c of this.creatures) {
                    if (c.alive && c !== this.champion) {
                        this.renderCreature(ctx, c, false);
                    }
                }
                if (this.champion && this.champion.alive) {
                    this.renderCreature(ctx, this.champion, true);
                }

                // Draw Stalking Predators
                for (const p of this.predators) {
                    this.renderPredator(ctx, p);
                }

                // Draw Sparkle Particles
// ... existing code ... -->
                // Left & Right whisker feelers
                const angles = [champ.angle - 0.66, champ.angle + 0.66];
                const readings = [champ.sensorLeft, champ.sensorRight];
                for (let i = 0; i < 2; i++) {
                    const len = CONFIG.SENSOR_RANGE * (1 - readings[i] * 0.7);
                    const ex = champ.x + Math.cos(angles[i]) * len;
                    const ey = champ.y + Math.sin(angles[i]) * len;
                    ctx.beginPath();
                    ctx.moveTo(champ.x, champ.y);
                    ctx.lineTo(ex, ey);
                    ctx.strokeStyle = readings[i] > 0.25 ? 'rgba(251, 113, 133, 0.55)' : 'rgba(56, 189, 248, 0.22)';
                    ctx.lineWidth = 1.3;
                    ctx.stroke();
                }

                // Red predator alert line when a hunter enters danger range
                if (champ.nearestPred && champ.nearestPredDist < CONFIG.DANGER_RANGE) {
                    const urgency = clamp(1 - champ.nearestPredDist / CONFIG.DANGER_RANGE, 0.2, 1);
                    ctx.beginPath();
                    ctx.moveTo(champ.x, champ.y);
                    ctx.lineTo(champ.nearestPred.x, champ.nearestPred.y);
                    ctx.setLineDash([3, 4]);
                    ctx.strokeStyle = `rgba(239, 68, 68, ${0.25 + urgency * 0.55})`;
                    ctx.lineWidth = 1.6;
                    ctx.stroke();
                    ctx.setLineDash([]);
                }
                ctx.restore();
            }

            renderPredator(ctx, p) {
                // Sinister crimson wake trail
                if (p.trail.length > 2) {
                    ctx.save();
                    ctx.beginPath();
                    ctx.moveTo(p.trail[0].x, p.trail[0].y);
                    for (let i = 1; i < p.trail.length; i++) {
                        ctx.lineTo(p.trail[i].x, p.trail[i].y);
                    }
                    ctx.strokeStyle = 'rgba(239, 68, 68, 0.26)';
                    ctx.lineWidth = 4;
                    ctx.lineCap = 'round';
                    ctx.stroke();
                    ctx.restore();
                }

                ctx.save();
                ctx.translate(p.x, p.y);
                ctx.rotate(p.angle);

                const r = CONFIG.PREDATOR_RADIUS * (1 + p.chompFlash * 0.16);

                // Menacing danger aura
                const aura = ctx.createRadialGradient(0, 0, r * 0.4, 0, 0, r * 2.3);
                aura.addColorStop(0, 'rgba(239, 68, 68, 0.35)');
                aura.addColorStop(1, 'rgba(239, 68, 68, 0)');
                ctx.fillStyle = aura;
                ctx.beginPath();
                ctx.arc(0, 0, r * 2.3, 0, Math.PI * 2);
                ctx.fill();

                // Thrashing predator whip-tail
                const tailWiggle = Math.sin(p.tailPhase) * 6.5;
                ctx.beginPath();
                ctx.moveTo(-r * 0.85, 0);
                ctx.quadraticCurveTo(-r * 1.65, tailWiggle, -r * 2.5, -tailWiggle * 0.7);
                ctx.strokeStyle = '#ef4444';
                ctx.lineWidth = 3.2;
                ctx.lineCap = 'round';
                ctx.stroke();

                // Animated chomping mandibles / pincers
                const jawOpen = 0.22 + (Math.sin(p.jawPhase) * 0.5 + 0.5) * 0.34;
                ctx.fillStyle = '#fecaca';
                ctx.strokeStyle = '#991b1b';
                ctx.lineWidth = 1.4;
                for (const dir of [-1, 1]) {
                    ctx.save();
                    ctx.rotate(dir * jawOpen);
                    ctx.beginPath();
                    ctx.moveTo(r * 0.65, dir * 2.5);
                    ctx.lineTo(r * 1.55, dir * 1.2);
                    ctx.lineTo(r * 0.9, dir * 6.2);
                    ctx.closePath();
                    ctx.fill();
                    ctx.stroke();
                    ctx.restore();
                }

                // Spiky Armored Predator Body
                ctx.beginPath();
                const spikes = 10;
                for (let i = 0; i < spikes * 2; i++) {
                    const ang = (i * Math.PI) / spikes;
                    const rad = i % 2 === 0 ? r * 1.15 : r * 0.82;
                    const bx = Math.cos(ang) * rad * 1.08;
                    const by = Math.sin(ang) * rad * 0.92;
                    if (i === 0) ctx.moveTo(bx, by);
                    else ctx.lineTo(bx, by);
                }
                ctx.closePath();

                const bodyGrad = ctx.createRadialGradient(-3, -3, 2, 0, 0, r * 1.2);
                bodyGrad.addColorStop(0, '#fb7185');
                bodyGrad.addColorStop(0.5, '#dc2626');
                bodyGrad.addColorStop(1, '#7f1d1d');
                ctx.fillStyle = bodyGrad;
                ctx.fill();
                ctx.lineWidth = 1.6;
                ctx.strokeStyle = '#fca5a5';
                ctx.stroke();

                // Glowing angry hunter eyes
                ctx.fillStyle = '#fef08a';
                ctx.beginPath();
                ctx.ellipse(r * 0.36, -r * 0.34, 3.2, 2.0, 0.35, 0, Math.PI * 2);
                ctx.ellipse(r * 0.36, r * 0.34, 3.2, 2.0, -0.35, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#450a0a';
                ctx.beginPath();
                ctx.arc(r * 0.44, -r * 0.34, 1.1, 0, Math.PI * 2);
                ctx.arc(r * 0.44, r * 0.34, 1.1, 0, Math.PI * 2);
                ctx.fill();

                ctx.restore();
            }

            renderCreature(ctx, c, isChampion) {
// ... existing code ... -->
                if (!this.champion) return;
                const nn = this.champion.brain;

                const inputLabels = ['Angle L/R', 'Front/Back', 'Scent', 'Speed', 'Wall L', 'Wall R', 'Pred L/R', 'Danger'];
                const outputLabels = ['Thrust', 'Steer'];

                const colX = [w * 0.25, w * 0.56, w * 0.83];

                const getNodePos = (layerIdx, nodeIdx, count) => {
                    const padY = 14;
                    const usableH = h - padY * 2;
                    const step = count > 1 ? usableH / (count - 1) : 0;
                    const y = count > 1 ? padY + nodeIdx * step : h * 0.5;
                    return { x: colX[layerIdx], y };
                };
// ... existing code ... -->
                // Helper to draw a neuron node colored by its live activation
                const drawNeuron = (pos, act) => {
                    const intensity = clamp(Math.abs(act), 0, 1);
                    ctx.beginPath();
                    ctx.arc(pos.x, pos.y, 6.5, 0, Math.PI * 2);
                    ctx.fillStyle = act >= 0
                        ? `rgba(34, 211, 238, ${0.18 + intensity * 0.82})`
                        : `rgba(251, 113, 133, ${0.18 + intensity * 0.82})`;
                    ctx.fill();
                    ctx.lineWidth = 1.4;
                    ctx.strokeStyle = '#e2e8f0';
                    ctx.stroke();
                };

                ctx.font = '600 9.5px Inter, sans-serif';
                ctx.textBaseline = 'middle';

                // Input nodes + labels
                for (let i = 0; i < nn.inputCount; i++) {
                    const pos = getNodePos(0, i, nn.inputCount);
                    drawNeuron(pos, nn.lastInputs[i]);
                    ctx.fillStyle = i >= 6 && this.predatorsEnabled ? '#fca5a5' : '#94a3b8';
                    ctx.textAlign = 'right';
                    ctx.fillText(inputLabels[i], pos.x - 11, pos.y);
                }
// ... existing code ... -->
