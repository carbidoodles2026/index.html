<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SECTOR C: RESONANCE — 3D Tactical Sci-Fi FPS</title>
    <!-- Three.js r128 -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Chakra+Petch:ital,wght@0,400;0,600;0,700;1,600&family=Share+Tech+Mono&display=swap');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
        }

        body, html {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #080a0c;
            font-family: 'Chakra Petch', sans-serif;
            color: #ff9d00;
        }

        #game-canvas {
            display: block;
            width: 100vw;
            height: 100vh;
            position: fixed;
            top: 0;
            left: 0;
            z-index: 1;
        }

        /* Scanline & Vignette Overlay */
        .crt-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 5;
            background: radial-gradient(circle at center, transparent 58%, rgba(0, 0, 0, 0.72) 100%),
                        repeating-linear-gradient(0deg, rgba(0, 0, 0, 0.12) 0px, rgba(0, 0, 0, 0.12) 1px, transparent 1px, transparent 3px);
        }

        /* Damage Flash & Directional Vignette */
        #damage-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 6;
            opacity: 0;
            transition: opacity 0.18s ease-out;
            background: radial-gradient(circle at center, transparent 40%, rgba(220, 20, 20, 0.65) 100%);
        }

        #heal-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 6;
            opacity: 0;
            transition: opacity 0.25s ease-out;
            background: radial-gradient(circle at center, transparent 50%, rgba(255, 165, 0, 0.35) 100%);
        }

        /* Half-Life HEV Suit HUD */
        #hud {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 10;
            display: none;
        }

        .hud-glow {
            text-shadow: 0 0 8px rgba(255, 157, 0, 0.75), 0 0 18px rgba(255, 110, 0, 0.35);
        }

        .hud-danger {
            color: #ff3322 !important;
            text-shadow: 0 0 10px rgba(255, 40, 20, 0.9) !important;
            animation: pulseDanger 0.7s infinite alternate;
        }

        @keyframes pulseDanger {
            from { opacity: 0.65; }
            to { opacity: 1; }
        }

        /* Top Objective Banner */
        #objective-box {
            position: absolute;
            top: 22px;
            left: 28px;
            background: rgba(12, 14, 16, 0.72);
            border-left: 3px solid #ff9d00;
            padding: 8px 16px;
            backdrop-filter: blur(4px);
            border-radius: 2px;
        }

        #objective-label {
            font-family: 'Share Tech Mono', monospace;
            font-size: 11px;
            letter-spacing: 2px;
            color: #b87a1e;
            text-transform: uppercase;
        }

        #objective-text {
            font-size: 16px;
            font-weight: 600;
            letter-spacing: 0.5px;
            color: #ffb740;
        }

        /* Weapon Selector Bar (Top Center) */
        #weapon-slots {
            position: absolute;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 10px;
        }

        .w-slot {
            background: rgba(12, 14, 16, 0.68);
            border: 1px solid rgba(255, 157, 0, 0.25);
            padding: 6px 14px;
            border-radius: 3px;
            font-family: 'Share Tech Mono', monospace;
            font-size: 13px;
            color: rgba(255, 157, 0, 0.5);
            transition: all 0.15s ease;
        }

        .w-slot.active {
            background: rgba(255, 157, 0, 0.18);
            border-color: #ff9d00;
            color: #ffbe55;
            box-shadow: 0 0 12px rgba(255, 157, 0, 0.35);
            transform: translateY(2px);
        }

        /* Interaction Prompt */
        #interact-prompt {
            position: absolute;
            top: 58%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(10, 12, 14, 0.85);
            border: 1px solid #ff9d00;
            padding: 8px 18px;
            border-radius: 4px;
            font-family: 'Share Tech Mono', monospace;
            font-size: 15px;
            letter-spacing: 1px;
            color: #ffcc70;
            display: none;
            box-shadow: 0 0 15px rgba(255, 157, 0, 0.3);
        }

        /* Dynamic Crosshair & Hitmarker */
        #crosshair-container {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 48px;
            height: 48px;
        }

        .ch-line {
            position: absolute;
            background: rgba(255, 175, 40, 0.88);
            box-shadow: 0 0 4px rgba(255, 140, 0, 0.6);
            transition: transform 0.06s ease-out;
        }

        #ch-top { width: 2px; height: 8px; left: 23px; top: 8px; }
        #ch-bottom { width: 2px; height: 8px; left: 23px; bottom: 8px; }
        #ch-left { width: 8px; height: 2px; top: 23px; left: 8px; }
        #ch-right { width: 8px; height: 2px; top: 23px; right: 8px; }
        #ch-dot {
            position: absolute;
            width: 3px;
            height: 3px;
            background: #ffbe55;
            border-radius: 50%;
            top: 22.5px;
            left: 22.5px;
        }

        #hitmarker {
            position: absolute;
            inset: 0;
            opacity: 0;
            transition: opacity 0.12s ease-out;
        }

        .hm-diag {
            position: absolute;
            width: 10px;
            height: 2px;
            background: #ff3b2f;
            box-shadow: 0 0 6px #ff3b2f;
            top: 23px;
            left: 19px;
        }

        /* Bottom Left: Health & Suit Power */
        #vitals-panel {
            position: absolute;
            bottom: 28px;
            left: 32px;
            display: flex;
            align-items: flex-end;
            gap: 28px;
            background: linear-gradient(90deg, rgba(14, 16, 18, 0.82) 0%, rgba(14, 16, 18, 0.35) 100%);
            padding: 12px 24px;
            border-left: 4px solid #ff9d00;
            border-radius: 2px;
        }

        .vital-block {
            display: flex;
            align-items: baseline;
            gap: 10px;
        }

        .vital-icon {
            font-size: 22px;
            font-weight: 700;
            opacity: 0.9;
        }

        .vital-value {
            font-family: 'Share Tech Mono', monospace;
            font-size: 42px;
            line-height: 1;
            font-weight: 700;
        }

        .vital-label {
            font-size: 11px;
            letter-spacing: 1.5px;
            opacity: 0.75;
            text-transform: uppercase;
        }

        .divider-v {
            width: 2px;
            height: 36px;
            background: rgba(255, 157, 0, 0.3);
        }

        /* Bottom Right: Weapon & Ammo */
        #ammo-panel {
            position: absolute;
            bottom: 28px;
            right: 32px;
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            background: linear-gradient(270deg, rgba(14, 16, 18, 0.82) 0%, rgba(14, 16, 18, 0.35) 100%);
            padding: 12px 24px;
            border-right: 4px solid #ff9d00;
            border-radius: 2px;
        }

        #weapon-title {
            font-family: 'Share Tech Mono', monospace;
            font-size: 13px;
            letter-spacing: 2px;
            color: #d68918;
            text-transform: uppercase;
            margin-bottom: 4px;
        }

        #ammo-readout {
            display: flex;
            align-items: baseline;
            gap: 10px;
        }

        #ammo-clip {
            font-family: 'Share Tech Mono', monospace;
            font-size: 42px;
            line-height: 1;
            font-weight: 700;
        }

        #ammo-reserve {
            font-family: 'Share Tech Mono', monospace;
            font-size: 22px;
            opacity: 0.75;
        }

        /* Pickup Feed */
        #pickup-feed {
            position: absolute;
            right: 32px;
            bottom: 125px;
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 6px;
        }

        .pickup-msg {
            background: rgba(15, 18, 20, 0.78);
            border-right: 3px solid #ff9d00;
            padding: 5px 12px;
            font-family: 'Share Tech Mono', monospace;
            font-size: 13px;
            color: #ffc266;
            animation: fadeSlide 2.6s forwards;
        }

        @keyframes fadeSlide {
            0% { opacity: 0; transform: translateX(18px); }
            12% { opacity: 1; transform: translateX(0); }
            80% { opacity: 1; }
            100% { opacity: 0; transform: translateY(-8px); }
        }

        /* Start / Pause / Game Over Menus */
        .overlay-screen {
            position: fixed;
            inset: 0;
            z-index: 25;
            background: radial-gradient(circle at center, rgba(16, 20, 24, 0.88) 0%, rgba(6, 8, 10, 0.97) 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 24px;
            backdrop-filter: blur(6px);
        }

        .lambda-emblem {
            width: 78px;
            height: 78px;
            border: 3px solid #ff9d00;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 44px;
            font-weight: 700;
            color: #ff9d00;
            box-shadow: 0 0 28px rgba(255, 157, 0, 0.45), inset 0 0 18px rgba(255, 157, 0, 0.25);
            margin-bottom: 16px;
        }

        .menu-title {
            font-size: clamp(32px, 5vw, 56px);
            font-weight: 700;
            letter-spacing: 5px;
            text-transform: uppercase;
            text-align: center;
            margin-bottom: 6px;
        }

        .menu-subtitle {
            font-family: 'Share Tech Mono', monospace;
            font-size: 14px;
            letter-spacing: 3px;
            color: #b87a1e;
            margin-bottom: 28px;
            text-align: center;
        }

        .menu-card {
            background: rgba(18, 22, 26, 0.9);
            border: 1px solid rgba(255, 157, 0, 0.35);
            border-radius: 6px;
            padding: 24px 30px;
            max-width: 560px;
            width: 100%;
            box-shadow: 0 18px 45px rgba(0, 0, 0, 0.75);
        }

        .controls-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px 20px;
            font-family: 'Share Tech Mono', monospace;
            font-size: 13px;
            margin-bottom: 22px;
            color: #d4a359;
        }

        .key-badge {
            display: inline-block;
            background: rgba(255, 157, 0, 0.15);
            border: 1px solid rgba(255, 157, 0, 0.5);
            color: #ffbe55;
            padding: 2px 7px;
            border-radius: 3px;
            margin-right: 6px;
            font-weight: 700;
        }

        .slider-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 24px;
            padding-top: 14px;
            border-top: 1px solid rgba(255, 157, 0, 0.2);
            font-family: 'Share Tech Mono', monospace;
            font-size: 14px;
        }

        input[type="range"] {
            accent-color: #ff9d00;
            width: 180px;
            cursor: pointer;
        }

        .hev-btn {
            width: 100%;
            padding: 15px 24px;
            background: linear-gradient(180deg, rgba(255, 157, 0, 0.25) 0%, rgba(255, 120, 0, 0.12) 100%);
            border: 2px solid #ff9d00;
            color: #ffcc70;
            font-family: 'Chakra Petch', sans-serif;
            font-size: 18px;
            font-weight: 700;
            letter-spacing: 3px;
            text-transform: uppercase;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.18s ease;
            box-shadow: 0 0 18px rgba(255, 157, 0, 0.25);
        }

        .hev-btn:hover {
            background: #ff9d00;
            color: #0b0d0f;
            box-shadow: 0 0 28px rgba(255, 157, 0, 0.75);
            transform: translateY(-1px);
        }

        .stats-summary {
            font-family: 'Share Tech Mono', monospace;
            font-size: 15px;
            line-height: 1.8;
            color: #e0b060;
            margin-bottom: 22px;
            text-align: center;
        }
    </style>
</head>
<body>

    <canvas id="game-canvas"></canvas>
    <div class="crt-overlay"></div>
    <div id="damage-overlay"></div>
    <div id="heal-overlay"></div>

    <!-- IN-GAME HEV HUD -->
    <div id="hud">
        <div id="objective-box">
            <div id="objective-label">HEV MARK IV // DIRECTIVE</div>
            <div id="objective-text">Locate Sector C Power Override Switch</div>
        </div>

        <div id="weapon-slots">
            <div class="w-slot active" id="slot-1">[1] CROWBAR</div>
            <div class="w-slot" id="slot-2">[2] 9MM PISTOL</div>
            <div class="w-slot" id="slot-3">[3] MP5 SMG</div>
        </div>

        <div id="interact-prompt">[E] ACTIVATE POWER OVERRIDE</div>

        <div id="crosshair-container">
            <div id="ch-top" class="ch-line"></div>
            <div id="ch-bottom" class="ch-line"></div>
            <div id="ch-left" class="ch-line"></div>
            <div id="ch-right" class="ch-line"></div>
            <div id="ch-dot"></div>
            <div id="hitmarker">
                <div class="hm-diag" style="transform: rotate(45deg);"></div>
                <div class="hm-diag" style="transform: rotate(-45deg);"></div>
            </div>
        </div>

        <div id="pickup-feed"></div>

        <div id="vitals-panel" class="hud-glow">
            <div class="vital-block" id="health-block">
                <span class="vital-icon">+</span>
                <div>
                    <div class="vital-value" id="hud-health">100</div>
                    <div class="vital-label">HEALTH</div>
                </div>
            </div>
            <div class="divider-v"></div>
            <div class="vital-block" id="armor-block">
                <span class="vital-icon">◈</span>
                <div>
                    <div class="vital-value" id="hud-armor">50</div>
                    <div class="vital-label">SUIT POWER</div>
                </div>
            </div>
        </div>

        <div id="ammo-panel" class="hud-glow">
            <div id="weapon-title">ISSUE CROWBAR</div>
            <div id="ammo-readout">
                <div id="ammo-clip">INF</div>
                <div id="ammo-reserve"></div>
            </div>
        </div>
    </div>

    <!-- START / PAUSE SCREEN -->
    <div id="start-screen" class="overlay-screen">
        <div class="lambda-emblem">λ</div>
        <h1 class="menu-title hud-glow">SECTOR C: RESONANCE</h1>
        <div class="menu-subtitle">BLACK MESA SUBSURFACE RESEARCH FACILITY // LEVEL 3</div>

        <div class="menu-card">
            <div class="controls-grid">
                <div><span class="key-badge">W A S D</span> Move</div>
                <div><span class="key-badge">MOUSE / DRAG</span> Aim / Look</div>
                <div><span class="key-badge">LMB / F</span> Fire / Swing</div>
                <div><span class="key-badge">R</span> Reload Weapon</div>
                <div><span class="key-badge">SHIFT</span> Sprint</div>
                <div><span class="key-badge">SPACE</span> Jump</div>
                <div><span class="key-badge">1 / 2 / 3</span> Switch Weapon</div>
                <div><span class="key-badge">E</span> Use / Interact</div>
            </div>

            <div class="slider-row">
                <label for="sens-slider">MOUSE SENSITIVITY: <span id="sens-val">1.0</span></label>
                <input type="range" id="sens-slider" min="0.2" max="2.5" step="0.1" value="1.0">
            </div>

            <button id="start-btn" class="hev-btn">ENTER FACILITY</button>
        </div>
    </div>

    <!-- END SCREEN (DEATH OR VICTORY) -->
    <div id="end-screen" class="overlay-screen" style="display: none;">
        <div class="lambda-emblem" id="end-emblem">λ</div>
        <h1 class="menu-title hud-glow" id="end-title">SUBJECT TERMINATED</h1>
        <div class="menu-subtitle" id="end-subtitle">HEV SUIT VITAL SIGNS CRITICAL</div>

        <div class="menu-card">
            <div class="stats-summary" id="end-stats">
                Hostiles Neutralized: 0<br>
                Time Elapsed: 00:00
            </div>
            <button id="restart-btn" class="hev-btn">REINITIALIZE SIMULATION</button>
        </div>
    </div>

    <script>
    /**
     * ============================================================================
     * SECTOR C: RESONANCE — COMPLETE 3D FIRST-PERSON SHOOTER ENGINE
     * ============================================================================
     * Architecture:
     * 1. SoundEngine: Pure Web Audio API procedural synthesizer (gunfire, metallic
     *    crowbar clangs, reloads, alien screeches, explosions, footsteps, ambience).
     * 2. TextureGenerator: Procedural PBR diffuse, bump, and roughness canvas maps
     *    (industrial concrete with hazard stripes, grated steel, crates, barrels).
     * 3. LevelBuilder: Grid-to-3D facility construction with AABB collision boxes,
     *    dynamic point lights, locked blast doors, power switch, elevator, barrels,
     *    crates, and pickups.
     * 4. ViewmodelController: First-person HEV arms + Crowbar, 9mm Pistol, and MP5
     *    SMG with spring-damper look sway, stride bobbing, recoil kick, muzzle
     *    flash, shell ejection, and multi-stage reload animations.
     * 5. EnemyManager: Articulated Headcrab Parasites (leaping telegraph & pounce)
     *    and HECU Hazard Troopers (limb gait cycle, line-of-sight AI state machine,
     *    hit-flinch, and collapse physics).
     * 6. Core Simulation Loop: Pointer-lock FPS controller with gravity, jumping,
     *    sliding wall collisions, raycast ballistics, and particle systems.
     */

    // ------------------------------------------------------------------------
    // 1. PROCEDURAL WEB AUDIO API SOUND ENGINE
    // ------------------------------------------------------------------------
    class SoundEngine {
        constructor() {
            this.ctx = null;
            this.masterGain = null;
            this.noiseBuffer = null;
            this.ambienceStarted = false;
        }

        init() {
            if (!this.ctx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                this.ctx = new AudioCtx();
                this.masterGain = this.ctx.createGain();
                this.masterGain.gain.value = 0.45;
                this.masterGain.connect(this.ctx.destination);

                // Pre-generate white noise buffer for gunfire, explosions & footsteps
                const bufferSize = this.ctx.sampleRate * 2;
                this.noiseBuffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
                const data = this.noiseBuffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    data[i] = Math.random() * 2 - 1;
                }
            }
            if (this.ctx.state === 'suspended') {
                this.ctx.resume();
            }
            if (!this.ambienceStarted) {
                this.startFacilityAmbience();
                this.ambienceStarted = true;
            }
        }

        startFacilityAmbience() {
            // Deep subterranean reactor drone
            const osc1 = this.ctx.createOscillator();
            const osc2 = this.ctx.createOscillator();
            const filter = this.ctx.createBiquadFilter();
            const gain = this.ctx.createGain();

            osc1.type = 'sawtooth';
            osc1.frequency.value = 48;
            osc2.type = 'triangle';
            osc2.frequency.value = 72.5;

            filter.type = 'lowpass';
            filter.frequency.value = 115;
            gain.gain.value = 0.14;

            osc1.connect(filter);
            osc2.connect(filter);
            filter.connect(gain);
            gain.connect(this.masterGain);

            osc1.start();
            osc2.start();
        }

        playNoise(duration, filterFreq, filterType = 'lowpass', gainVal = 0.4, decay = true) {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const src = this.ctx.createBufferSource();
            src.buffer = this.noiseBuffer;

            const filter = this.ctx.createBiquadFilter();
            filter.type = filterType;
            filter.frequency.setValueAtTime(filterFreq, now);
            if (decay) {
                filter.frequency.exponentialRampToValueAtTime(Math.max(40, filterFreq * 0.15), now + duration);
            }

            const gain = this.ctx.createGain();
            gain.gain.setValueAtTime(gainVal, now);
            if (decay) {
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
            }

            src.connect(filter);
            filter.connect(gain);
            gain.connect(this.masterGain);

            src.start(now);
            src.stop(now + duration);
        }

        playCrowbarSwing() {
            this.playNoise(0.16, 650, 'bandpass', 0.35, true);
        }

        playCrowbarClang() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            // Iconic Half-Life metallic harmonic ring
            const freqs = [920, 1480, 2340, 3190];
            freqs.forEach((f, idx) => {
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = idx % 2 === 0 ? 'triangle' : 'sine';
                osc.frequency.setValueAtTime(f, now);
                osc.frequency.exponentialRampToValueAtTime(f * 0.96, now + 0.32);

                gain.gain.setValueAtTime(0.24 / (idx + 1), now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);

                osc.connect(gain);
                gain.connect(this.masterGain);
                osc.start(now);
                osc.stop(now + 0.33);
            });
            this.playNoise(0.07, 2500, 'highpass', 0.45);
        }

        playPistolShot() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            // Punchy transient
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(220, now);
            osc.frequency.exponentialRampToValueAtTime(42, now + 0.11);
            gain.gain.setValueAtTime(0.55, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
            osc.connect(gain);
            gain.connect(this.masterGain);
            osc.start(now);
            osc.stop(now + 0.12);

            // Crisp gunshot crack + echo
            this.playNoise(0.24, 2800, 'lowpass', 0.65);
        }

        playSMGShot() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'square';
            osc.frequency.setValueAtTime(280 + Math.random() * 35, now);
            osc.frequency.exponentialRampToValueAtTime(55, now + 0.08);
            gain.gain.setValueAtTime(0.38, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
            osc.connect(gain);
            gain.connect(this.masterGain);
            osc.start(now);
            osc.stop(now + 0.09);

            this.playNoise(0.16, 3400, 'lowpass', 0.52);
        }

        playReloadClick(pitch = 1200) {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'square';
            osc.frequency.setValueAtTime(pitch, now);
            osc.frequency.exponentialRampToValueAtTime(pitch * 0.5, now + 0.045);
            gain.gain.setValueAtTime(0.22, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);
            osc.connect(gain);
            gain.connect(this.masterGain);
            osc.start(now);
            osc.stop(now + 0.05);
        }

        playFootstep(isSprint = false) {
            const vol = isSprint ? 0.22 : 0.13;
            this.playNoise(0.065, 520 + Math.random() * 140, 'bandpass', vol);
        }

        playExplosion() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(110, now);
            osc.frequency.exponentialRampToValueAtTime(18, now + 0.85);
            gain.gain.setValueAtTime(0.95, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.9);
            osc.connect(gain);
            gain.connect(this.masterGain);
            osc.start(now);
            osc.stop(now + 0.9);

            this.playNoise(0.95, 950, 'lowpass', 0.95);
        }

        playHeadcrabScreech() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(950, now);
            osc.frequency.linearRampToValueAtTime(1650, now + 0.09);
            osc.frequency.exponentialRampToValueAtTime(420, now + 0.28);
            gain.gain.setValueAtTime(0.25, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.29);
            osc.connect(gain);
            gain.connect(this.masterGain);
            osc.start(now);
            osc.stop(now + 0.3);
        }

        playPickup() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            [520, 780].forEach((freq, i) => {
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, now + i * 0.07);
                gain.gain.setValueAtTime(0.22, now + i * 0.07);
                gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.07 + 0.12);
                osc.connect(gain);
                gain.connect(this.masterGain);
                osc.start(now + i * 0.07);
                osc.stop(now + i * 0.07 + 0.13);
            });
        }

        playPowerSwitch() {
            if (!this.ctx) return;
            const now = this.ctx.currentTime;
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(110, now);
            osc.frequency.exponentialRampToValueAtTime(440, now + 0.65);
            gain.gain.setValueAtTime(0.35, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.7);
            osc.connect(gain);
            gain.connect(this.masterGain);
            osc.start(now);
            osc.stop(now + 0.7);
        }
    }

    // ------------------------------------------------------------------------
    // 2. PROCEDURAL PBR TEXTURE GENERATOR (BLACK MESA INDUSTRIAL STYLE)
    // ------------------------------------------------------------------------
    class TextureGenerator {
        static createConcreteWallTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 512;
            const ctx = canvas.getContext('2d');

            // Base industrial concrete grey-blue
            ctx.fillStyle = '#474d54';
            ctx.fillRect(0, 0, 512, 512);

            // Subtle concrete grain noise
            for (let i = 0; i < 14000; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                const v = 55 + Math.floor(Math.random() * 36);
                ctx.fillStyle = `rgb(${v},${v + 4},${v + 8})`;
                ctx.fillRect(x, y, 2, 2);
            }

            // Lower steel wainscoting panel
            ctx.fillStyle = '#2d333a';
            ctx.fillRect(0, 340, 512, 172);

            // Iconic Black Mesa yellow/black hazard stripe trim
            ctx.save();
            ctx.beginPath();
            ctx.rect(0, 316, 512, 24);
            ctx.clip();
            ctx.fillStyle = '#d99018';
            ctx.fillRect(0, 316, 512, 24);
            ctx.fillStyle = '#181a1c';
            for (let x = -40; x < 560; x += 36) {
                ctx.beginPath();
                ctx.moveTo(x, 316);
                ctx.lineTo(x + 18, 316);
                ctx.lineTo(x + 6, 340);
                ctx.lineTo(x - 12, 340);
                ctx.closePath();
                ctx.fill();
            }
            ctx.restore();

            // Vertical panel seams & rivets
            ctx.strokeStyle = '#1e2226';
            ctx.lineWidth = 4;
            ctx.strokeRect(2, 2, 252, 508);
            ctx.strokeRect(258, 2, 252, 508);

            // Grime streaks
            const grad = ctx.createLinearGradient(0, 0, 0, 120);
            grad.addColorStop(0, 'rgba(15,18,20,0.45)');
            grad.addColorStop(1, 'rgba(15,18,20,0)');
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, 512, 120);

            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = THREE.RepeatWrapping;
            tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        static createMetalFloorTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 512;
            const ctx = canvas.getContext('2d');

            ctx.fillStyle = '#262b30';
            ctx.fillRect(0, 0, 512, 512);

            // Tile grid
            ctx.strokeStyle = '#14171a';
            ctx.lineWidth = 5;
            for (let x = 0; x <= 512; x += 128) {
                ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, 512);
                ctx.stroke();
            }
            for (let y = 0; y <= 512; y += 128) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(512, y);
                ctx.stroke();
            }

            // Diamond tread marks
            ctx.fillStyle = '#363d44';
            for (let gx = 16; gx < 512; gx += 32) {
                for (let gy = 16; gy < 512; gy += 32) {
                    ctx.fillRect(gx - 4, gy - 1, 8, 2);
                    ctx.fillRect(gx - 1, gy - 4, 2, 8);
                }
            }

            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = THREE.RepeatWrapping;
            tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(14, 14);
            return tex;
        }

        static createCrateTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 256;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');

            ctx.fillStyle = '#6e5233';
            ctx.fillRect(0, 0, 256, 256);

            // Wood planks
            ctx.strokeStyle = '#3d2b18';
            ctx.lineWidth = 4;
            for (let y = 0; y <= 256; y += 64) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(256, y);
                ctx.stroke();
            }

            // Outer frame & diagonal brace
            ctx.lineWidth = 18;
            ctx.strokeStyle = '#523b22';
            ctx.strokeRect(9, 9, 238, 238);
            ctx.beginPath();
            ctx.moveTo(12, 12);
            ctx.lineTo(244, 244);
            ctx.stroke();

            // Stencil marking
            ctx.fillStyle = 'rgba(255, 175, 40, 0.75)';
            ctx.font = 'bold 26px monospace';
            ctx.fillText('SUPPLY', 72, 118);
            ctx.font = 'bold 18px monospace';
            ctx.fillText('SECTOR-C', 76, 146);

            return new THREE.CanvasTexture(canvas);
        }

        static createBarrelTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 256;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');

            // Industrial crimson red
            ctx.fillStyle = '#9e1c16';
            ctx.fillRect(0, 0, 256, 256);

            // Ribbed barrel rings
            ctx.fillStyle = '#63100c';
            ctx.fillRect(0, 74, 256, 14);
            ctx.fillRect(0, 168, 256, 14);

            // Yellow hazard band
            ctx.fillStyle = '#e09b19';
            ctx.fillRect(0, 102, 256, 52);

            ctx.fillStyle = '#111';
            ctx.font = 'bold 22px monospace';
            ctx.fillText('FLAMMABLE', 64, 135);

            return new THREE.CanvasTexture(canvas);
        }
    }

    // ------------------------------------------------------------------------
    // 3. FIRST-PERSON VIEWMODEL & PROCEDURAL ANIMATION RIG
    // ------------------------------------------------------------------------
    class ViewmodelRig {
        constructor(camera, sound) {
            this.camera = camera;
            this.sound = sound;
            this.root = new THREE.Group();
            this.camera.add(this.root);

            // Spring-damper physics state for smooth weapon sway & recoil
            this.swayPos = new THREE.Vector3();
            this.swayVel = new THREE.Vector3();
            this.recoilOffset = 0;
            this.recoilPitch = 0;
            this.bobTimer = 0;

            // Animation timers
            this.swingTimer = 0;
            this.isSwinging = false;
            this.reloadTimer = 0;
            this.reloadDuration = 1.4;
            this.isReloading = false;
            this.muzzleFlashTimer = 0;

            // Shell casings pool
            this.shells = [];

            this.buildWeapons();
            this.equip(0);
        }

        buildWeapons() {
            const hevOrangeMat = new THREE.MeshStandardMaterial({
                color: 0xd97414,
                roughness: 0.45,
                metalness: 0.3
            });
            const gloveMat = new THREE.MeshStandardMaterial({
                color: 0x22262b,
                roughness: 0.7
            });
            const gunMetalMat = new THREE.MeshStandardMaterial({
                color: 0x2a2f36,
                roughness: 0.32,
                metalness: 0.85
            });
            const darkSteelMat = new THREE.MeshStandardMaterial({
                color: 0x16191d,
                roughness: 0.4,
                metalness: 0.9
            });

            // --- WEAPON 0: ICONIC RED CROWBAR ---
            this.crowbarGroup = new THREE.Group();
            const cbArm = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.11, 0.42), hevOrangeMat);
            cbArm.position.set(0.24, -0.22, -0.22);
            cbArm.rotation.x = 0.25;
            this.crowbarGroup.add(cbArm);

            const cbHand = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.1, 0.12), gloveMat);
            cbHand.position.set(0.24, -0.16, -0.42);
            this.crowbarGroup.add(cbHand);

            const crowbarMat = new THREE.MeshStandardMaterial({
                color: 0xb81d18,
                roughness: 0.35,
                metalness: 0.75
            });
            const crowbarTipMat = new THREE.MeshStandardMaterial({
                color: 0x9aa3ad,
                roughness: 0.25,
                metalness: 0.92
            });

            const shaft = new THREE.Mesh(new THREE.CylinderGeometry(0.016, 0.016, 0.56, 10), crowbarMat);
            shaft.position.set(0.24, 0.04, -0.45);
            shaft.rotation.x = -0.22;
            this.crowbarGroup.add(shaft);

            const hook = new THREE.Mesh(new THREE.TorusGeometry(0.055, 0.015, 8, 14, Math.PI * 0.85), crowbarTipMat);
            hook.position.set(0.24, 0.31, -0.44);
            hook.rotation.y = Math.PI / 2;
            this.crowbarGroup.add(hook);

            this.root.add(this.crowbarGroup);

            // --- WEAPON 1: 9MM TACTICAL PISTOL ---
            this.pistolGroup = new THREE.Group();
            const pArmR = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.1, 0.4), hevOrangeMat);
            pArmR.position.set(0.2, -0.22, -0.22);
            this.pistolGroup.add(pArmR);

            const pArmL = new THREE.Mesh(new THREE.BoxGeometry(0.09, 0.09, 0.38), hevOrangeMat);
            pArmL.position.set(-0.08, -0.24, -0.24);
            pArmL.rotation.y = -0.42;
            this.pistolGroup.add(pArmL);

            const pGrip = new THREE.Mesh(new THREE.BoxGeometry(0.045, 0.13, 0.065), darkSteelMat);
            pGrip.position.set(0.14, -0.15, -0.42);
            pGrip.rotation.x = 0.22;
            this.pistolGroup.add(pGrip);

            this.pistolSlide = new THREE.Mesh(new THREE.BoxGeometry(0.048, 0.052, 0.24), gunMetalMat);
            this.pistolSlide.position.set(0.14, -0.08, -0.46);
            this.pistolGroup.add(this.pistolSlide);

            // Muzzle flash sprite/mesh
            const flashMat = new THREE.MeshBasicMaterial({
                color: 0xffc845,
                transparent: true,
                opacity: 0
            });
            this.pistolFlash = new THREE.Mesh(new THREE.OctahedronGeometry(0.075, 0), flashMat);
            this.pistolFlash.position.set(0.14, -0.075, -0.62);
            this.pistolGroup.add(this.pistolFlash);

            this.root.add(this.pistolGroup);

            // --- WEAPON 2: MP5 SUBMACHINE GUN ---
            this.smgGroup = new THREE.Group();
            const sArmR = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.1, 0.4), hevOrangeMat);
            sArmR.position.set(0.22, -0.23, -0.2);
            this.smgGroup.add(sArmR);

            const sArmL = new THREE.Mesh(new THREE.BoxGeometry(0.09, 0.09, 0.44), hevOrangeMat);
            sArmL.position.set(-0.06, -0.21, -0.32);
            sArmL.rotation.y = -0.38;
            this.smgGroup.add(sArmL);

            const receiver = new THREE.Mesh(new THREE.BoxGeometry(0.062, 0.085, 0.36), gunMetalMat);
            receiver.position.set(0.15, -0.11, -0.44);
            this.smgGroup.add(receiver);

            const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.015, 0.015, 0.16, 10), darkSteelMat);
            barrel.rotation.x = Math.PI / 2;
            barrel.position.set(0.15, -0.095, -0.67);
            this.smgGroup.add(barrel);

            this.smgMag = new THREE.Mesh(new THREE.BoxGeometry(0.036, 0.17, 0.055), darkSteelMat);
            this.smgMag.position.set(0.15, -0.21, -0.46);
            this.smgMag.rotation.x = -0.22;
            this.smgGroup.add(this.smgMag);

            this.smgFlash = new THREE.Mesh(new THREE.OctahedronGeometry(0.11, 0), flashMat.clone());
            this.smgFlash.position.set(0.15, -0.095, -0.78);
            this.smgGroup.add(this.smgFlash);

            this.root.add(this.smgGroup);

            // Dynamic muzzle light attached to camera
            this.muzzleLight = new THREE.PointLight(0xffaa33, 0, 9);
            this.muzzleLight.position.set(0.15, -0.05, -0.85);
            this.camera.add(this.muzzleLight);

            this.weaponModels = [this.crowbarGroup, this.pistolGroup, this.smgGroup];
        }

        equip(index) {
            this.isReloading = false;
            this.reloadTimer = 0;
            this.isSwinging = false;
            this.weaponModels.forEach((m, i) => {
                m.visible = (i === index);
            });
            // Equip draw dip animation
            this.recoilOffset = 0.08;
            this.recoilPitch = -0.28;
        }

        addLookSway(dx, dy) {
            this.swayVel.x -= dx * 0.00045;
            this.swayVel.y += dy * 0.00045;
        }

        triggerCrowbarSwing() {
            this.isSwinging = true;
            this.swingTimer = 0;
            this.sound.playCrowbarSwing();
        }

        triggerFire(weaponIndex, scene, playerPos, playerQuat) {
            this.recoilOffset = weaponIndex === 1 ? 0.065 : 0.045;
            this.recoilPitch = weaponIndex === 1 ? 0.14 : 0.085;
            this.muzzleFlashTimer = 0.045;
            this.muzzleLight.intensity = 3.2;

            if (weaponIndex === 1) {
                this.pistolFlash.material.opacity = 0.95;
                this.pistolFlash.rotation.z = Math.random() * Math.PI;
                this.pistolSlide.position.z = -0.40;
            } else if (weaponIndex === 2) {
                this.smgFlash.material.opacity = 0.95;
                this.smgFlash.rotation.z = Math.random() * Math.PI;
            }

            // Spawn physical brass shell casing
            const shellGeo = new THREE.CylinderGeometry(0.008, 0.008, 0.028, 6);
            const shellMat = new THREE.MeshStandardMaterial({ color: 0xe6b422, metalness: 0.9, roughness: 0.2 });
            const shell = new THREE.Mesh(shellGeo, shellMat);

            const spawnOffset = new THREE.Vector3(0.22, -0.08, -0.45).applyQuaternion(playerQuat);
            shell.position.copy(playerPos).add(spawnOffset);

            const rightVec = new THREE.Vector3(1, 0.6, 0).applyQuaternion(playerQuat);
            shell.userData.vel = rightVec.multiplyScalar(2.4 + Math.random() * 1.2);
            shell.userData.rotVel = new THREE.Vector3(Math.random() * 18, Math.random() * 18, Math.random() * 18);
            shell.userData.life = 1.6;

            scene.add(shell);
            this.shells.push(shell);
        }

        triggerReload(weaponIndex) {
            if (weaponIndex === 0 || this.isReloading) return false;
            this.isReloading = true;
            this.reloadTimer = 0;
            this.reloadDuration = weaponIndex === 1 ? 1.15 : 1.45;
            this.sound.playReloadClick(880);
            return true;
        }

        update(dt, moveSpeed, isGrounded, isSprinting, activeWeaponIndex, scene) {
            // 1. Spring-Damper Sway Recovery
            const stiffness = 140;
            const damping = 16;
            const forceX = -stiffness * this.swayPos.x - damping * this.swayVel.x;
            const forceY = -stiffness * this.swayPos.y - damping * this.swayVel.y;
            this.swayVel.x += forceX * dt;
            this.swayVel.y += forceY * dt;
            this.swayPos.x = THREE.MathUtils.clamp(this.swayPos.x + this.swayVel.x * dt, -0.05, 0.05);
            this.swayPos.y = THREE.MathUtils.clamp(this.swayPos.y + this.swayVel.y * dt, -0.05, 0.05);

            // 2. Stride View-Bobbing
            let bobX = 0;
            let bobY = 0;
            if (isGrounded && moveSpeed > 0.2) {
                const freq = isSprinting ? 14.5 : 10.0;
                const amp = isSprinting ? 0.022 : 0.012;
                this.bobTimer += dt * freq;
                bobX = Math.cos(this.bobTimer * 0.5) * amp;
                bobY = Math.abs(Math.sin(this.bobTimer)) * amp;
            } else {
                this.bobTimer = 0;
            }

            // 3. Recoil & Slide Recovery
            this.recoilOffset = THREE.MathUtils.lerp(this.recoilOffset, 0, dt * 18);
            this.recoilPitch = THREE.MathUtils.lerp(this.recoilPitch, 0, dt * 16);
            this.pistolSlide.position.z = THREE.MathUtils.lerp(this.pistolSlide.position.z, -0.46, dt * 24);

            // 4. Muzzle Flash Decay
            if (this.muzzleFlashTimer > 0) {
                this.muzzleFlashTimer -= dt;
                if (this.muzzleFlashTimer <= 0) {
                    this.pistolFlash.material.opacity = 0;
                    this.smgFlash.material.opacity = 0;
                    this.muzzleLight.intensity = 0;
                }
            }

            // Apply base transform to root viewmodel
            this.root.position.set(
                this.swayPos.x + bobX,
                this.swayPos.y - bobY,
                this.recoilOffset
            );
            this.root.rotation.set(this.recoilPitch, -this.swayPos.x * 1.6, 0);

            // 5. Crowbar Swing Arc Animation
            if (this.isSwinging) {
                this.swingTimer += dt;
                const progress = this.swingTimer / 0.34;
                if (progress >= 1) {
                    this.isSwinging = false;
                    this.crowbarGroup.rotation.set(0, 0, 0);
                    this.crowbarGroup.position.set(0, 0, 0);
                } else {
                    // Wind-up then fast diagonal slash
                    const curve = Math.sin(progress * Math.PI);
                    this.crowbarGroup.rotation.x = -curve * 1.15;
                    this.crowbarGroup.rotation.y = curve * 0.65;
                    this.crowbarGroup.rotation.z = curve * 0.55;
                    this.crowbarGroup.position.set(-curve * 0.14, curve * 0.05, -curve * 0.18);
                }
            }

            // 6. Procedural Reload Animation (Tilt, Mag Drop, Insert, Chamber)
            if (this.isReloading) {
                this.reloadTimer += dt;
                const p = this.reloadTimer / this.reloadDuration;
                const activeGroup = this.weaponModels[activeWeaponIndex];

                if (p < 0.25) {
                    // Tilt weapon sideways
                    const t = p / 0.25;
                    activeGroup.rotation.z = t * 0.55;
                    activeGroup.rotation.x = -t * 0.28;
                    activeGroup.position.y = -t * 0.07;
                } else if (p < 0.7) {
                    // Magazine drop & insert
                    const t = (p - 0.25) / 0.45;
                    activeGroup.rotation.z = 0.55;
                    activeGroup.rotation.x = -0.28;
                    activeGroup.position.y = -0.07;
                    if (activeWeaponIndex === 2) {
                        this.smgMag.position.y = -0.21 - Math.sin(t * Math.PI) * 0.16;
                    }
                    if (Math.abs(p - 0.55) < dt) {
                        this.sound.playReloadClick(1350);
                    }
                } else if (p < 1.0) {
                    // Return to ready stance & rack bolt
                    const t = (p - 0.7) / 0.3;
                    activeGroup.rotation.z = (1 - t) * 0.55;
                    activeGroup.rotation.x = -(1 - t) * 0.28;
                    activeGroup.position.y = -(1 - t) * 0.07;
                    this.smgMag.position.y = -0.21;
                } else {
                    this.isReloading = false;
                    activeGroup.rotation.set(0, 0, 0);
                    activeGroup.position.set(0, 0, 0);
                    this.sound.playReloadClick(1650);
                }
            }

            // 7. Update Ejected Shell Casings
            for (let i = this.shells.length - 1; i >= 0; i--) {
                const s = this.shells[i];
                s.userData.life -= dt;
                s.userData.vel.y -= 14 * dt;
                s.position.addScaledVector(s.userData.vel, dt);
                s.rotation.x += s.userData.rotVel.x * dt;
                s.rotation.y += s.userData.rotVel.y * dt;

                if (s.position.y < 0.03) {
                    s.position.y = 0.03;
                    s.userData.vel.y *= -0.45;
                    s.userData.vel.x *= 0.6;
                    s.userData.vel.z *= 0.6;
                }
                if (s.userData.life <= 0) {
                    scene.remove(s);
                    this.shells.splice(i, 1);
                }
            }
        }
    }

    // ------------------------------------------------------------------------
    // 4. LEVEL BUILDER ("SECTOR C - SUBSURFACE")
    // ------------------------------------------------------------------------
    class LevelBuilder {
        constructor(scene) {
            this.scene = scene;
            this.TILE = 4.0;
            this.WALL_HEIGHT = 4.4;
            this.colliders = [];      // Static AABB boxes { minX, maxX, minZ, maxZ, tag }
            this.barrels = [];        // Explosive barrels
            this.crates = [];         // Breakable supply crates
            this.pickups = [];        // Floating health/armor/ammo items
            this.interactables = [];  // Power switch, locked door, elevator
            this.doorMesh = null;
            this.doorCollider = null;
            this.doorOpen = false;
            this.powerRestored = false;
            this.switchLever = null;
            this.switchLight = null;
            this.elevatorLight = null;

            // 18x22 Facility Blueprint:
            // # = Concrete Wall, . = Floor, B = Explosive Barrel, C = Supply Crate
            // D = Security Blast Door, S = Power Override Switch, E = Surface Elevator
            // L = Ceiling Light, H = Headcrab, T = Security Trooper
            this.grid = [
                "##################",
                "#..L....#....L...#",
                "#..C....#..B.....#",
                "#.......#.....H..#",
                "#...#####..C.....#",
                "#.......D........#",
                "#...#####..T.....#",
                "#.......#.....B..#",
                "#..H....#..L.....#",
                "####.########.####",
                "#......L.........#",
                "#..C.......B.....#",
                "#.....T.......H..#",
                "#..B......C......#",
                "####.########.####",
                "#..L....#....L...#",
                "#..H....#..T.....#",
                "#.......#.....C..#",
                "#...S...#..B.....#",
                "#.......#........#",
                "#.......#....E...#",
                "##################"
            ];
        }

        build() {
            const wallTex = TextureGenerator.createConcreteWallTexture();
            const floorTex = TextureGenerator.createMetalFloorTexture();
            const crateTex = TextureGenerator.createCrateTexture();
            const barrelTex = TextureGenerator.createBarrelTexture();

            const wallMat = new THREE.MeshStandardMaterial({
                map: wallTex,
                roughness: 0.72,
                metalness: 0.18
            });
            const floorMat = new THREE.MeshStandardMaterial({
                map: floorTex,
                roughness: 0.48,
                metalness: 0.55
            });
            const ceilingMat = new THREE.MeshStandardMaterial({
                color: 0x1b1f24,
                roughness: 0.85
            });

            const rows = this.grid.length;
            const cols = this.grid[0].length;
            const totalW = cols * this.TILE;
            const totalD = rows * this.TILE;

            // Continuous Floor & Ceiling
            const floor = new THREE.Mesh(new THREE.PlaneGeometry(totalW, totalD), floorMat);
            floor.rotation.x = -Math.PI / 2;
            floor.position.set(totalW / 2 - this.TILE / 2, 0, totalD / 2 - this.TILE / 2);
            this.scene.add(floor);

            const ceiling = new THREE.Mesh(new THREE.PlaneGeometry(totalW, totalD), ceilingMat);
            ceiling.rotation.x = Math.PI / 2;
            ceiling.position.set(totalW / 2 - this.TILE / 2, this.WALL_HEIGHT, totalD / 2 - this.TILE / 2);
            this.scene.add(ceiling);

            const enemySpawns = [];
            let playerSpawn = new THREE.Vector3(2 * this.TILE, 1.7, 2 * this.TILE);

            const wallGeo = new THREE.BoxGeometry(this.TILE, this.WALL_HEIGHT, this.TILE);

            for (let r = 0; r < rows; r++) {
                for (let c = 0; c < cols; c++) {
                    const ch = this.grid[r][c];
                    const wx = c * this.TILE;
                    const wz = r * this.TILE;

                    if (ch === '#') {
                        const wall = new THREE.Mesh(wallGeo, wallMat);
                        wall.position.set(wx, this.WALL_HEIGHT / 2, wz);
                        this.scene.add(wall);
                        this.addCollider(wx, wz, this.TILE * 0.5, this.TILE * 0.5, 'wall');
                    } else if (ch === 'L') {
                        this.createCeilingLight(wx, wz);
                    } else if (ch === 'B') {
                        this.createBarrel(wx, wz, barrelTex);
                    } else if (ch === 'C') {
                        this.createCrate(wx, wz, crateTex);
                    } else if (ch === 'D') {
                        this.createSecurityDoor(wx, wz);
                    } else if (ch === 'S') {
                        this.createPowerSwitch(wx, wz);
                    } else if (ch === 'E') {
                        this.createElevatorZone(wx, wz);
                    } else if (ch === 'H') {
                        enemySpawns.push({ type: 'headcrab', pos: new THREE.Vector3(wx, 0, wz) });
                    } else if (ch === 'T') {
                        enemySpawns.push({ type: 'trooper', pos: new THREE.Vector3(wx, 0, wz) });
                    }
                }
            }

            // Spawn initial weapon/ammo pickups in starting sector
            this.spawnPickup(new THREE.Vector3(3 * this.TILE, 0.5, 3 * this.TILE), 'pistol');
            this.spawnPickup(new THREE.Vector3(14 * this.TILE, 0.5, 3 * this.TILE), 'smg');
            this.spawnPickup(new THREE.Vector3(2 * this.TILE, 0.5, 7 * this.TILE), 'armor');

            return { playerSpawn, enemySpawns };
        }

        addCollider(x, z, halfW, halfD, tag = 'solid', ref = null) {
            const col = {
                minX: x - halfW,
                maxX: x + halfW,
                minZ: z - halfD,
                maxZ: z + halfD,
                tag,
                ref,
                active: true
            };
            this.colliders.push(col);
            return col;
        }

        createCeilingLight(x, z) {
            const fixture = new THREE.Mesh(
                new THREE.BoxGeometry(1.4, 0.14, 0.5),
                new THREE.MeshBasicMaterial({ color: 0xffe6b3 })
            );
            fixture.position.set(x, this.WALL_HEIGHT - 0.08, z);
            this.scene.add(fixture);

            const light = new THREE.PointLight(0xffcf87, 1.35, 18, 1.6);
            light.position.set(x, this.WALL_HEIGHT - 0.45, z);
            this.scene.add(light);
        }

        createBarrel(x, z, tex) {
            const geo = new THREE.CylinderGeometry(0.45, 0.45, 1.3, 14);
            const mat = new THREE.MeshStandardMaterial({
                map: tex,
                roughness: 0.45,
                metalness: 0.6
            });
            const mesh = new THREE.Mesh(geo, mat);
            mesh.position.set(x, 0.65, z);
            this.scene.add(mesh);

            const col = this.addCollider(x, z, 0.48, 0.48, 'barrel');
            const barrelObj = { mesh, col, hp: 30, exploded: false };
            col.ref = barrelObj;
            mesh.userData.entity = barrelObj;
            mesh.userData.entityType = 'barrel';
            this.barrels.push(barrelObj);
        }

        createCrate(x, z, tex) {
            const size = 1.15;
            const geo = new THREE.BoxGeometry(size, size, size);
            const mat = new THREE.MeshStandardMaterial({
                map: tex,
                roughness: 0.78
            });
            const mesh = new THREE.Mesh(geo, mat);
            mesh.position.set(x, size / 2, z);
            this.scene.add(mesh);

            const col = this.addCollider(x, z, size * 0.52, size * 0.52, 'crate');
            const crateObj = { mesh, col, hp: 25, broken: false };
            col.ref = crateObj;
            mesh.userData.entity = crateObj;
            mesh.userData.entityType = 'crate';
            this.crates.push(crateObj);
        }

        createSecurityDoor(x, z) {
            const doorMat = new THREE.MeshStandardMaterial({
                color: 0x3b444d,
                roughness: 0.35,
                metalness: 0.85
            });
            this.doorMesh = new THREE.Mesh(
                new THREE.BoxGeometry(0.5, this.WALL_HEIGHT, this.TILE),
                doorMat
            );
            this.doorMesh.position.set(x, this.WALL_HEIGHT / 2, z);
            this.scene.add(this.doorMesh);

            // Security status stripe
            this.doorStripe = new THREE.Mesh(
                new THREE.BoxGeometry(0.56, 0.25, this.TILE * 0.85),
                new THREE.MeshBasicMaterial({ color: 0xff2a1f })
            );
            this.doorStripe.position.set(x, 2.1, z);
            this.scene.add(this.doorStripe);

            this.doorCollider = this.addCollider(x, z, 0.35, this.TILE * 0.5, 'door');
            this.interactables.push({
                type: 'door',
                pos: new THREE.Vector3(x, 1.5, z),
                radius: 3.2
            });
        }

        createPowerSwitch(x, z) {
            const consoleMesh = new THREE.Mesh(
                new THREE.BoxGeometry(1.1, 1.5, 0.8),
                new THREE.MeshStandardMaterial({ color: 0x262c33, metalness: 0.7, roughness: 0.4 })
            );
            consoleMesh.position.set(x, 0.75, z);
            this.scene.add(consoleMesh);

            this.switchLever = new THREE.Mesh(
                new THREE.BoxGeometry(0.14, 0.55, 0.14),
                new THREE.MeshStandardMaterial({ color: 0xff9d00, emissive: 0x663300 })
            );
            this.switchLever.position.set(x, 1.55, z);
            this.switchLever.rotation.x = -0.5;
            this.scene.add(this.switchLever);

            this.switchLight = new THREE.PointLight(0xff3311, 1.8, 10);
            this.switchLight.position.set(x, 2.3, z);
            this.scene.add(this.switchLight);

            this.addCollider(x, z, 0.6, 0.45, 'console');
            this.interactables.push({
                type: 'switch',
                pos: new THREE.Vector3(x, 1.5, z),
                radius: 3.0
            });
        }

        createElevatorZone(x, z) {
            // Glowing green extraction pad
            const pad = new THREE.Mesh(
                new THREE.CylinderGeometry(1.65, 1.75, 0.12, 24),
                new THREE.MeshStandardMaterial({
                    color: 0x1e3824,
                    emissive: 0x0f5c22,
                    roughness: 0.4
                })
            );
            pad.position.set(x, 0.06, z);
            this.scene.add(pad);

            this.elevatorLight = new THREE.PointLight(0x22ff66, 2.0, 12);
            this.elevatorLight.position.set(x, 2.6, z);
            this.scene.add(this.elevatorLight);

            this.interactables.push({
                type: 'elevator',
                pos: new THREE.Vector3(x, 1.5, z),
                radius: 2.6
            });
        }

        spawnPickup(pos, kind) {
            const colors = {
                health: 0x22e559,
                armor: 0xff9d00,
                ammo: 0x45aaff,
                pistol: 0xd0d8e0,
                smg: 0x8ea4b8
            };
            const geo = (kind === 'pistol' || kind === 'smg')
                ? new THREE.BoxGeometry(0.55, 0.24, 0.22)
                : new THREE.BoxGeometry(0.42, 0.32, 0.42);

            const mat = new THREE.MeshStandardMaterial({
                color: colors[kind] || 0xffaa00,
                emissive: colors[kind] || 0xffaa00,
                emissiveIntensity: 0.35,
                roughness: 0.3,
                metalness: 0.6
            });
            const mesh = new THREE.Mesh(geo, mat);
            mesh.position.copy(pos);
            mesh.position.y = 0.45;
            this.scene.add(mesh);

            this.pickups.push({ mesh, kind, baseY: 0.45, phase: Math.random() * 6 });
        }

        update(dt) {
            // Animate security blast door opening
            if (this.doorOpen && this.doorMesh && this.doorMesh.position.y < this.WALL_HEIGHT * 1.42) {
                this.doorMesh.position.y += dt * 3.2;
                this.doorStripe.position.y += dt * 3.2;
            }

            // Animate floating pickups
            for (const p of this.pickups) {
                p.phase += dt * 2.8;
                p.mesh.rotation.y += dt * 1.8;
                p.mesh.position.y = p.baseY + Math.sin(p.phase) * 0.08;
            }
        }
    }

    // ------------------------------------------------------------------------
    // 5. ARTICULATED ENEMIES & AI STATE MACHINE
    // ------------------------------------------------------------------------
    class EnemyManager {
        constructor(scene, sound, level) {
            this.scene = scene;
            this.sound = sound;
            this.level = level;
            this.enemies = [];
            this.enemyTracers = [];
        }

        spawnAll(spawnList) {
            spawnList.forEach(s => {
                if (s.type === 'headcrab') {
                    this.createHeadcrab(s.pos);
                } else {
                    this.createTrooper(s.pos);
                }
            });
        }

        createHeadcrab(pos) {
            const group = new THREE.Group();
            group.position.copy(pos);

            const fleshMat = new THREE.MeshStandardMaterial({
                color: 0xc98a63,
                roughness: 0.65
            });
            const clawMat = new THREE.MeshStandardMaterial({
                color: 0x3b1f18,
                roughness: 0.5
            });

            // Bulbous cranial body
            const body = new THREE.Mesh(new THREE.SphereGeometry(0.32, 12, 10), fleshMat);
            body.scale.set(1.0, 0.72, 1.25);
            body.position.y = 0.28;
            group.add(body);

            // 4 Articulated scuttling legs
            const legs = [];
            const legOffsets = [
                [-0.26, 0.22], [0.26, 0.22],
                [-0.28, -0.22], [0.28, -0.22]
            ];
            legOffsets.forEach(([lx, lz]) => {
                const pivot = new THREE.Group();
                pivot.position.set(lx, 0.24, lz);
                const legMesh = new THREE.Mesh(new THREE.BoxGeometry(0.07, 0.34, 0.07), clawMat);
                legMesh.position.y = -0.14;
                legMesh.rotation.z = lx > 0 ? -0.35 : 0.35;
                pivot.add(legMesh);
                group.add(pivot);
                legs.push(pivot);
            });

            this.scene.add(group);

            const enemy = {
                type: 'headcrab',
                group,
                body,
                legs,
                hp: 35,
                maxHp: 35,
                state: 'PATROL',
                vel: new THREE.Vector3(),
                animPhase: Math.random() * 6,
                attackCooldown: 0,
                telegraphTimer: 0,
                isLeaping: false,
                dead: false,
                deathTimer: 0
            };

            // Tag meshes for raycast hit detection
            group.traverse(child => {
                if (child.isMesh) {
                    child.userData.entity = enemy;
                    child.userData.entityType = 'enemy';
                }
            });

            this.enemies.push(enemy);
        }

        createTrooper(pos) {
            const group = new THREE.Group();
            group.position.copy(pos);

            const armorMat = new THREE.MeshStandardMaterial({
                color: 0x3a4d3f, // HECU olive urban camo
                roughness: 0.55,
                metalness: 0.25
            });
            const vestMat = new THREE.MeshStandardMaterial({
                color: 0x1e2421,
                roughness: 0.65
            });
            const visorMat = new THREE.MeshBasicMaterial({
                color: 0xff3b1f // Glowing red gas-mask lenses
            });
            const gunMat = new THREE.MeshStandardMaterial({
                color: 0x181a1d,
                metalness: 0.85,
                roughness: 0.3
            });

            // Torso
            const torso = new THREE.Mesh(new THREE.BoxGeometry(0.52, 0.72, 0.3), armorMat);
            torso.position.y = 1.15;
            group.add(torso);

            const vest = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.55, 0.34), vestMat);
            vest.position.y = 1.18;
            group.add(vest);

            // Head + Gas Mask Visor
            const head = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.34, 0.32), vestMat);
            head.position.y = 1.72;
            group.add(head);

            const visor = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.08, 0.05), visorMat);
            visor.position.set(0, 1.74, 0.16);
            group.add(visor);

            // Articulated Legs
            const legL = new THREE.Group();
            legL.position.set(-0.15, 0.8, 0);
            const meshLegL = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.78, 0.2), armorMat);
            meshLegL.position.y = -0.38;
            legL.add(meshLegL);
            group.add(legL);

            const legR = new THREE.Group();
            legR.position.set(0.15, 0.8, 0);
            const meshLegR = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.78, 0.2), armorMat);
            meshLegR.position.y = -0.38;
            legR.add(meshLegR);
            group.add(legR);

            // Articulated Arms + Rifle
            const armR = new THREE.Group();
            armR.position.set(0.34, 1.4, 0);
            const meshArmR = new THREE.Mesh(new THREE.BoxGeometry(0.15, 0.56, 0.16), armorMat);
            meshArmR.position.set(0, -0.18, 0.16);
            meshArmR.rotation.x = -1.25;
            armR.add(meshArmR);

            const rifle = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.12, 0.65), gunMat);
            rifle.position.set(-0.08, -0.22, 0.42);
            armR.add(rifle);
            group.add(armR);

            const armL = new THREE.Group();
            armL.position.set(-0.34, 1.4, 0);
            const meshArmL = new THREE.Mesh(new THREE.BoxGeometry(0.15, 0.56, 0.16), armorMat);
            meshArmL.position.set(0.12, -0.2, 0.24);
            meshArmL.rotation.x = -1.15;
            meshArmL.rotation.z = -0.35;
            armL.add(meshArmL);
            group.add(armL);

            this.scene.add(group);

            const enemy = {
                type: 'trooper',
                group,
                torso,
                head,
                legL,
                legR,
                armR,
                armL,
                hp: 85,
                maxHp: 85,
                state: 'PATROL',
                animPhase: Math.random() * 6,
                attackCooldown: 0.8 + Math.random() * 0.6,
                flinchTimer: 0,
                dead: false,
                deathTimer: 0
            };

            group.traverse(child => {
                if (child.isMesh) {
                    child.userData.entity = enemy;
                    child.userData.entityType = 'enemy';
                    if (child === head || child === visor) {
                        child.userData.isHead = true;
                    }
                }
            });

            this.enemies.push(enemy);
        }

        hasLineOfSight(fromPos, toPos) {
            const dir = new THREE.Vector3().subVectors(toPos, fromPos);
            const dist = dir.length();
            dir.normalize();

            // Raymarch against level wall/door AABBs
            const step = 0.6;
            for (let d = 0.8; d < dist; d += step) {
                const px = fromPos.x + dir.x * d;
                const pz = fromPos.z + dir.z * d;
                for (const col of this.level.colliders) {
                    if (!col.active) continue;
                    if (col.tag === 'wall' || col.tag === 'door') {
                        if (px >= col.minX && px <= col.maxX && pz >= col.minZ && pz <= col.maxZ) {
                            return false;
                        }
                    }
                }
            }
            return true;
        }

        resolveEnemyCollision(pos, radius = 0.45) {
            for (const col of this.level.colliders) {
                if (!col.active) continue;
                const closestX = THREE.MathUtils.clamp(pos.x, col.minX, col.maxX);
                const closestZ = THREE.MathUtils.clamp(pos.z, col.minZ, col.maxZ);
                const dx = pos.x - closestX;
                const dz = pos.z - closestZ;
                const distSq = dx * dx + dz * dz;
                if (distSq < radius * radius) {
                    const dist = Math.sqrt(distSq) || 0.001;
                    const push = (radius - dist);
                    pos.x += (dx / dist) * push;
                    pos.z += (dz / dist) * push;
                }
            }
        }

        damageEnemy(enemy, amount, onKillCallback) {
            if (enemy.dead) return;
            enemy.hp -= amount;
            enemy.state = 'PURSUE';
            enemy.flinchTimer = 0.16;

            if (enemy.hp <= 0) {
                enemy.dead = true;
                enemy.deathTimer = 0;
                // Disable raycast hits on dead bodies
                enemy.group.traverse(c => {
                    if (c.isMesh) c.userData.entityType = 'corpse';
                });
                if (enemy.type === 'trooper') {
                    this.level.spawnPickup(enemy.group.position.clone(), 'ammo');
                }
                if (onKillCallback) onKillCallback(enemy);
            }
        }

        update(dt, playerPos, onPlayerDamage) {
            for (const e of this.enemies) {
                // Death collapse animation
                if (e.dead) {
                    e.deathTimer += dt;
                    if (e.deathTimer < 0.55) {
                        e.group.rotation.x = THREE.MathUtils.lerp(e.group.rotation.x, -Math.PI / 2, dt * 10);
                        e.group.position.y = THREE.MathUtils.lerp(e.group.position.y, 0.22, dt * 10);
                    }
                    continue;
                }

                const toPlayer = new THREE.Vector3().subVectors(playerPos, e.group.position);
                toPlayer.y = 0;
                const dist = toPlayer.length();
                const dir = toPlayer.clone().normalize();

                // Sense player if within range and line of sight
                if (dist < 24 && this.hasLineOfSight(e.group.position, playerPos)) {
                    if (e.state === 'PATROL' && e.type === 'headcrab') {
                        this.sound.playHeadcrabScreech();
                    }
                    e.state = 'PURSUE';
                }

                if (e.state === 'PATROL') {
                    // Subtle idle breathing / scanning
                    e.animPhase += dt * 2.0;
                    if (e.type === 'trooper') {
                        e.group.rotation.y += Math.sin(e.animPhase * 0.5) * 0.008;
                    }
                    continue;
                }

                // Face player smoothly
                const targetAngle = Math.atan2(dir.x, dir.z);
                e.group.rotation.y = targetAngle;

                if (e.type === 'headcrab') {
                    this.updateHeadcrab(e, dt, dist, dir, onPlayerDamage);
                } else {
                    this.updateTrooper(e, dt, dist, dir, playerPos, onPlayerDamage);
                }
            }

            // Update enemy projectile tracers
            for (let i = this.enemyTracers.length - 1; i >= 0; i--) {
                const t = this.enemyTracers[i];
                t.life -= dt;
                t.mesh.position.addScaledVector(t.vel, dt);
                if (t.life <= 0) {
                    this.scene.remove(t.mesh);
                    this.enemyTracers.splice(i, 1);
                }
            }
        }

        updateHeadcrab(e, dt, dist, dir, onPlayerDamage) {
            e.attackCooldown = Math.max(0, e.attackCooldown - dt);

            if (e.isLeaping) {
                e.vel.y -= 22 * dt;
                e.group.position.addScaledVector(e.vel, dt);
                this.resolveEnemyCollision(e.group.position, 0.35);

                // Check mid-air bite hit
                if (dist < 1.35 && e.attackCooldown <= 0) {
                    onPlayerDamage(14);
                    e.attackCooldown = 1.1;
                }

                if (e.group.position.y <= 0) {
                    e.group.position.y = 0;
                    e.isLeaping = false;
                    e.vel.set(0, 0, 0);
                }
                return;
            }

            // Telegraph crouch before pouncing
            if (e.telegraphTimer > 0) {
                e.telegraphTimer -= dt;
                e.body.scale.set(1.25, 0.45, 1.35);
                if (e.telegraphTimer <= 0) {
                    e.body.scale.set(1.0, 0.72, 1.25);
                    e.isLeaping = true;
                    e.vel.copy(dir).multiplyScalar(11.5);
                    e.vel.y = 6.2;
                    this.sound.playHeadcrabScreech();
                }
                return;
            }

            // Scuttle toward player
            if (dist > 4.2) {
                e.group.position.addScaledVector(dir, 4.4 * dt);
                this.resolveEnemyCollision(e.group.position, 0.35);
                e.animPhase += dt * 18;
                e.legs.forEach((leg, idx) => {
                    leg.rotation.x = Math.sin(e.animPhase + idx * Math.PI * 0.5) * 0.65;
                });
            } else if (e.attackCooldown <= 0) {
                // Begin leap telegraph
                e.telegraphTimer = 0.32;
                e.attackCooldown = 1.45;
            }
        }

        updateTrooper(e, dt, dist, dir, playerPos, onPlayerDamage) {
            e.attackCooldown = Math.max(0, e.attackCooldown - dt);

            // Hit-flinch reaction
            if (e.flinchTimer > 0) {
                e.flinchTimer -= dt;
                e.torso.rotation.x = -0.25;
            } else {
                e.torso.rotation.x = THREE.MathUtils.lerp(e.torso.rotation.x, 0, dt * 12);
            }

            const hasLOS = this.hasLineOfSight(e.group.position, playerPos);

            // Advance if too far or blocked by corner
            if (dist > 8.5 || !hasLOS) {
                e.group.position.addScaledVector(dir, 3.6 * dt);
                this.resolveEnemyCollision(e.group.position, 0.48);

                // Articulated running leg stride
                e.animPhase += dt * 11;
                e.legL.rotation.x = Math.sin(e.animPhase) * 0.65;
                e.legR.rotation.x = -Math.sin(e.animPhase) * 0.65;
            } else {
                // Combat firing stance
                e.legL.rotation.x = THREE.MathUtils.lerp(e.legL.rotation.x, 0, dt * 10);
                e.legR.rotation.x = THREE.MathUtils.lerp(e.legR.rotation.x, 0, dt * 10);

                if (e.attackCooldown <= 0 && hasLOS) {
                    e.attackCooldown = 0.75 + Math.random() * 0.55;
                    this.sound.playSMGShot();
                    e.armR.rotation.x = -0.18; // Visual gun recoil

                    // Spawn glowing tracer bolt
                    const tracer = new THREE.Mesh(
                        new THREE.BoxGeometry(0.05, 0.05, 0.55),
                        new THREE.MeshBasicMaterial({ color: 0xffaa22 })
                    );
                    const startPos = e.group.position.clone().add(new THREE.Vector3(0, 1.35, 0));
                    tracer.position.copy(startPos);
                    tracer.lookAt(playerPos);

                    const shotDir = new THREE.Vector3().subVectors(playerPos, startPos).normalize();
                    this.scene.add(tracer);
                    this.enemyTracers.push({
                        mesh: tracer,
                        vel: shotDir.multiplyScalar(36),
                        life: 0.45
                    });

                    // Accuracy check
                    if (Math.random() < 0.58) {
                        onPlayerDamage(9);
                    }
                }
            }
            e.armR.rotation.x = THREE.MathUtils.lerp(e.armR.rotation.x, 0, dt * 14);
        }
    }

    // ------------------------------------------------------------------------
    // 6. MAIN GAME CONTROLLER & SIMULATION LOOP
    // ------------------------------------------------------------------------
    class SectorCGame {
        constructor() {
            this.canvas = document.getElementById('game-canvas');
            this.renderer = new THREE.WebGLRenderer({ canvas: this.canvas, antialias: true });
            this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            this.renderer.setSize(window.innerWidth, window.innerHeight);

            this.scene = new THREE.Scene();
            this.scene.background = new THREE.Color(0x0a0d10);
            this.scene.fog = new THREE.FogExp2(0x0b0e12, 0.036);

            this.camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 100);
            this.camera.rotation.order = 'YXZ';
            this.scene.add(this.camera);

            // Base hemisphere + ambient facility illumination
            const hemiLight = new THREE.HemisphereLight(0x8899aa, 0x22262b, 0.55);
            this.scene.add(hemiLight);

            this.sound = new SoundEngine();
            this.viewmodel = new ViewmodelRig(this.camera, this.sound);
            this.level = new LevelBuilder(this.scene);
            this.enemyManager = new EnemyManager(this.scene, this.sound, this.level);

            // Particle effects list (sparks, debris, explosions)
            this.particles = [];

            // Player state
            this.player = {
                pos: new THREE.Vector3(8, 1.7, 8),
                vel: new THREE.Vector3(),
                yaw: 0,
                pitch: 0,
                hp: 100,
                armor: 50,
                grounded: true,
                stepTimer: 0,
                sensitivity: 1.0
            };

            // Arsenal state
            this.weapons = [
                { name: 'ISSUE CROWBAR', unlocked: true, clip: Infinity, maxClip: Infinity, reserve: Infinity, rate: 0.42, damage: 35 },
                { name: '9MM TACTICAL PISTOL', unlocked: true, clip: 15, maxClip: 15, reserve: 45, rate: 0.22, damage: 26 },
                { name: 'MP5 SUBMACHINE GUN', unlocked: false, clip: 30, maxClip: 30, reserve: 90, rate: 0.095, damage: 18 }
            ];
            this.activeWeapon = 0;
            this.fireCooldown = 0;
            this.crosshairSpread = 0;

            // Input & Game Progression
            this.keys = {};
            this.mouseDown = false;
            this.isPlaying = false;
            this.useFallbackLook = false;
            this.lastMouseX = null;
            this.lastMouseY = null;
            this.gameEnded = false;
            this.kills = 0;
            this.elapsedTime = 0;

            this.raycaster = new THREE.Raycaster();
            this.bindEvents();
            this.initWorld();

            this.lastTime = performance.now();
            this.animate = this.animate.bind(this);
            requestAnimationFrame(this.animate);
        }

        initWorld() {
            const { playerSpawn, enemySpawns } = this.level.build();
            this.player.pos.copy(playerSpawn);
            this.camera.position.copy(this.player.pos);
            this.enemyManager.spawnAll(enemySpawns);
            this.updateHUD();
        }

        bindEvents() {
            window.addEventListener('resize', () => {
                this.camera.aspect = window.innerWidth / window.innerHeight;
                this.camera.updateProjectionMatrix();
                this.renderer.setSize(window.innerWidth, window.innerHeight);
            });

            // Start & Restart Buttons
            const startBtn = document.getElementById('start-btn');
            startBtn.addEventListener('click', () => {
                this.sound.init();
                this.enterGame();
            });

            document.getElementById('restart-btn').addEventListener('click', () => {
                window.location.reload();
            });

            const sensSlider = document.getElementById('sens-slider');
            sensSlider.addEventListener('input', (e) => {
                this.player.sensitivity = parseFloat(e.target.value);
                document.getElementById('sens-val').textContent = this.player.sensitivity.toFixed(1);
            });

            // Pointer Lock State Changes
            document.addEventListener('pointerlockchange', () => {
                if (this.useFallbackLook) return;
                const locked = (document.pointerLockElement === this.canvas);
                if (this.gameEnded) return;
                this.isPlaying = locked;
                document.getElementById('start-screen').style.display = locked ? 'none' : 'flex';
                document.getElementById('hud').style.display = locked ? 'block' : 'none';
                if (!locked) {
                    this.mouseDown = false;
                    startBtn.textContent = 'RESUME SIMULATION';
                }
            });

            document.addEventListener('pointerlockerror', () => {
                this.activateFallbackMode();
            });

            // Mouse Look (Supports both Pointer Lock & Sandboxed Iframe Fallback)
            document.addEventListener('mousemove', (e) => {
                if (!this.isPlaying) return;

                let dx = e.movementX || 0;
                let dy = e.movementY || 0;

                if (this.useFallbackLook) {
                    if (this.lastMouseX !== null && this.lastMouseY !== null) {
                        dx = e.clientX - this.lastMouseX;
                        dy = e.clientY - this.lastMouseY;
                    }
                    this.lastMouseX = e.clientX;
                    this.lastMouseY = e.clientY;
                }

                const sens = 0.0022 * this.player.sensitivity;
                this.player.yaw -= dx * sens;
                this.player.pitch = THREE.MathUtils.clamp(
                    this.player.pitch - dy * sens,
                    -Math.PI * 0.47,
                    Math.PI * 0.47
                );
                this.viewmodel.addLookSway(dx, dy);
            });

            // Mouse Fire / Swing
            document.addEventListener('mousedown', (e) => {
                if (!this.isPlaying || e.button !== 0) return;
                if (this.useFallbackLook) {
                    this.lastMouseX = e.clientX;
                    this.lastMouseY = e.clientY;
                }
                this.mouseDown = true;
                this.attemptAttack();
            });

            document.addEventListener('mouseup', (e) => {
                if (e.button === 0) this.mouseDown = false;
            });

            // Scroll Wheel Weapon Switch
            document.addEventListener('wheel', (e) => {
                if (!this.isPlaying) return;
                const dir = e.deltaY > 0 ? 1 : -1;
                let next = (this.activeWeapon + dir + 3) % 3;
                while (!this.weapons[next].unlocked) {
                    next = (next + dir + 3) % 3;
                }
                this.switchWeapon(next);
            });

            // Keyboard Controls
            document.addEventListener('keydown', (e) => {
                this.keys[e.code] = true;

                if (e.code === 'Escape' && this.useFallbackLook && this.isPlaying && !this.gameEnded) {
                    this.isPlaying = false;
                    this.mouseDown = false;
                    document.getElementById('start-screen').style.display = 'flex';
                    document.getElementById('hud').style.display = 'none';
                    document.getElementById('start-btn').textContent = 'RESUME SIMULATION';
                    return;
                }

                if (!this.isPlaying) return;

                if (e.code === 'Digit1') this.switchWeapon(0);
                if (e.code === 'Digit2') this.switchWeapon(1);
                if (e.code === 'Digit3') this.switchWeapon(2);
                if (e.code === 'KeyR') this.reloadWeapon();
                if (e.code === 'KeyE') this.interact();
                if (e.code === 'KeyF') this.attemptAttack();
            });

            document.addEventListener('keyup', (e) => {
                this.keys[e.code] = false;
            });
        }

        enterGame() {
            if (this.useFallbackLook) {
                this.activateFallbackMode();
                return;
            }
            try {
                const promise = this.canvas.requestPointerLock();
                if (promise && typeof promise.catch === 'function') {
                    promise.catch(() => {
                        this.activateFallbackMode();
                    });
                }
            } catch (err) {
                this.activateFallbackMode();
            }
        }

        activateFallbackMode() {
            this.useFallbackLook = true;
            this.isPlaying = true;
            this.lastMouseX = null;
            this.lastMouseY = null;
            document.getElementById('start-screen').style.display = 'none';
            document.getElementById('hud').style.display = 'block';
            this.addPickupMessage('SANDBOX AIM MODE ACTIVE (MOVE MOUSE TO AIM, F OR CLICK TO FIRE, ESC TO PAUSE)');
        }

        switchWeapon(index) {
            if (index === this.activeWeapon || !this.weapons[index].unlocked) return;
            this.activeWeapon = index;
            this.viewmodel.equip(index);
            this.sound.playReloadClick(1050);
            this.updateHUD();
        }

        reloadWeapon() {
            const w = this.weapons[this.activeWeapon];
            if (this.activeWeapon === 0 || w.clip === w.maxClip || w.reserve <= 0) return;
            if (this.viewmodel.triggerReload(this.activeWeapon)) {
                setTimeout(() => {
                    if (this.gameEnded) return;
                    const needed = w.maxClip - w.clip;
                    const load = Math.min(needed, w.reserve);
                    w.clip += load;
                    w.reserve -= load;
                    this.updateHUD();
                }, this.viewmodel.reloadDuration * 850);
            }
        }

        attemptAttack() {
            if (this.fireCooldown > 0 || this.viewmodel.isReloading) return;
            const w = this.weapons[this.activeWeapon];

            // Crowbar Melee
            if (this.activeWeapon === 0) {
                this.fireCooldown = w.rate;
                this.viewmodel.triggerCrowbarSwing();
                this.crosshairSpread = 12;

                this.raycaster.setFromCamera(new THREE.Vector2(0, 0), this.camera);
                this.raycaster.far = 2.75;
                const hits = this.raycaster.intersectObjects(this.scene.children, true);

                for (const hit of hits) {
                    if (this.isPartOfViewmodel(hit.object)) continue;
                    this.sound.playCrowbarClang();
                    this.spawnImpactSparks(hit.point, 0xffcc44, 10);
                    this.handleHitObject(hit.object, w.damage, hit.point);
                    break;
                }
                return;
            }

            // Firearms (Pistol / SMG)
            if (w.clip <= 0) {
                this.sound.playReloadClick(520);
                this.reloadWeapon();
                return;
            }

            w.clip--;
            this.fireCooldown = w.rate;
            this.crosshairSpread = Math.min(22, this.crosshairSpread + (this.activeWeapon === 1 ? 9 : 6));

            if (this.activeWeapon === 1) this.sound.playPistolShot();
            else this.sound.playSMGShot();

            this.viewmodel.triggerFire(this.activeWeapon, this.scene, this.player.pos, this.camera.quaternion);
            this.updateHUD();

            // Slight accuracy spread
            const spread = (this.activeWeapon === 1 ? 0.008 : 0.022);
            const aimCoords = new THREE.Vector2(
                (Math.random() - 0.5) * spread,
                (Math.random() - 0.5) * spread
            );

            this.raycaster.setFromCamera(aimCoords, this.camera);
            this.raycaster.far = 85;
            const hits = this.raycaster.intersectObjects(this.scene.children, true);

            for (const hit of hits) {
                if (this.isPartOfViewmodel(hit.object)) continue;
                this.spawnImpactSparks(hit.point, 0xffaa33, 6);
                this.handleHitObject(hit.object, w.damage, hit.point);
                break;
            }
        }

        isPartOfViewmodel(obj) {
            let curr = obj;
            while (curr) {
                if (curr === this.viewmodel.root) return true;
                curr = curr.parent;
            }
            return false;
        }

        handleHitObject(mesh, baseDamage, hitPoint) {
            const type = mesh.userData.entityType;
            const entity = mesh.userData.entity;

            if (type === 'enemy' && entity && !entity.dead) {
                const isHeadshot = Boolean(mesh.userData.isHead);
                const finalDmg = isHeadshot ? baseDamage * 2.2 : baseDamage;
                this.showHitmarker(isHeadshot);
                this.spawnImpactSparks(hitPoint, 0xcc1111, 10);

                this.enemyManager.damageEnemy(entity, finalDmg, () => {
                    this.kills++;
                    this.addPickupMessage('HOSTILE NEUTRALIZED');
                });
            } else if (type === 'barrel' && entity && !entity.exploded) {
                entity.hp -= baseDamage;
                this.showHitmarker(false);
                if (entity.hp <= 0) {
                    this.detonateBarrel(entity);
                }
            } else if (type === 'crate' && entity && !entity.broken) {
                entity.hp -= baseDamage;
                this.showHitmarker(false);
                if (entity.hp <= 0) {
                    this.breakCrate(entity);
                }
            }
        }

        detonateBarrel(barrel) {
            if (barrel.exploded) return;
            barrel.exploded = true;
            barrel.col.active = false;
            const pos = barrel.mesh.position.clone();
            this.scene.remove(barrel.mesh);

            this.sound.playExplosion();
            this.spawnImpactSparks(pos, 0xff6600, 34);

            // Dynamic explosion flash light
            const blastLight = new THREE.PointLight(0xff5500, 8, 18);
            blastLight.position.copy(pos).add(new THREE.Vector3(0, 1, 0));
            this.scene.add(blastLight);
            setTimeout(() => this.scene.remove(blastLight), 180);

            const blastRadius = 6.5;

            // Damage nearby enemies
            for (const e of this.enemyManager.enemies) {
                if (e.dead) continue;
                const d = e.group.position.distanceTo(pos);
                if (d < blastRadius) {
                    this.enemyManager.damageEnemy(e, 140 * (1 - d / blastRadius), () => {
                        this.kills++;
                    });
                }
            }

            // Chain-react other barrels
            for (const other of this.level.barrels) {
                if (!other.exploded && other.mesh.position.distanceTo(pos) < blastRadius) {
                    setTimeout(() => this.detonateBarrel(other), 120);
                }
            }

            // Break nearby crates
            for (const c of this.level.crates) {
                if (!c.broken && c.mesh.position.distanceTo(pos) < blastRadius) {
                    this.breakCrate(c);
                }
            }

            // Damage player if too close
            const pDist = this.player.pos.distanceTo(pos);
            if (pDist < blastRadius) {
                this.damagePlayer(Math.round(55 * (1 - pDist / blastRadius)));
            }
        }

        breakCrate(crate) {
            if (crate.broken) return;
            crate.broken = true;
            crate.col.active = false;
            const pos = crate.mesh.position.clone();
            this.scene.remove(crate.mesh);
            this.spawnImpactSparks(pos, 0x9e7340, 16);

            // Drop random useful supply
            const drops = ['health', 'ammo', 'armor'];
            const pick = drops[Math.floor(Math.random() * drops.length)];
            this.level.spawnPickup(pos, pick);
        }

        spawnImpactSparks(pos, colorHex, count) {
            const geo = new THREE.BoxGeometry(0.06, 0.06, 0.06);
            const mat = new THREE.MeshBasicMaterial({ color: colorHex });
            for (let i = 0; i < count; i++) {
                const p = new THREE.Mesh(geo, mat);
                p.position.copy(pos);
                const vel = new THREE.Vector3(
                    (Math.random() - 0.5) * 7,
                    Math.random() * 5 + 1.5,
                    (Math.random() - 0.5) * 7
                );
                this.scene.add(p);
                this.particles.push({ mesh: p, vel, life: 0.38 + Math.random() * 0.25 });
            }
        }

        showHitmarker(critical) {
            const hm = document.getElementById('hitmarker');
            hm.style.opacity = '1';
            hm.querySelectorAll('.hm-diag').forEach(el => {
                el.style.background = critical ? '#ffbe2e' : '#ff3b2f';
            });
            clearTimeout(this.hmTimeout);
            this.hmTimeout = setTimeout(() => {
                hm.style.opacity = '0';
            }, 130);
        }

        interact() {
            for (const item of this.level.interactables) {
                if (this.player.pos.distanceTo(item.pos) <= item.radius) {
                    if (item.type === 'switch' && !this.level.powerRestored) {
                        this.level.powerRestored = true;
                        this.level.doorOpen = true;
                        this.level.doorCollider.active = false;
                        this.level.switchLever.rotation.x = 0.55;
                        this.level.switchLight.color.setHex(0x22ff55);
                        this.level.doorStripe.material.color.setHex(0x22ff55);
                        this.sound.playPowerSwitch();

                        document.getElementById('objective-text').textContent =
                            'Blast Door Unlocked — Reach the Surface Elevator';
                        this.addPickupMessage('SECTOR C POWER RESTORED');
                    } else if (item.type === 'door' && !this.level.powerRestored) {
                        this.sound.playReloadClick(340);
                        this.addPickupMessage('ACCESS DENIED: RESTORE POWER AT OVERRIDE SWITCH');
                    } else if (item.type === 'elevator') {
                        if (this.level.powerRestored) {
                            this.endGame(true);
                        } else {
                            this.addPickupMessage('ELEVATOR OFFLINE: RESTORE SECTOR POWER FIRST');
                        }
                    }
                }
            }
        }

        damagePlayer(amount) {
            if (this.gameEnded) return;
            // HEV Suit absorbs 60% of incoming damage
            let remaining = amount;
            if (this.player.armor > 0) {
                const absorbed = Math.min(this.player.armor, Math.ceil(amount * 0.6));
                this.player.armor -= absorbed;
                remaining -= absorbed;
            }
            this.player.hp = Math.max(0, this.player.hp - remaining);

            const dmgOverlay = document.getElementById('damage-overlay');
            dmgOverlay.style.opacity = '1';
            setTimeout(() => { dmgOverlay.style.opacity = '0'; }, 220);

            this.updateHUD();

            if (this.player.hp <= 0) {
                this.endGame(false);
            }
        }

        flashHealOverlay() {
            const ov = document.getElementById('heal-overlay');
            ov.style.opacity = '1';
            setTimeout(() => { ov.style.opacity = '0'; }, 240);
        }

        addPickupMessage(text) {
            const feed = document.getElementById('pickup-feed');
            const msg = document.createElement('div');
            msg.className = 'pickup-msg';
            msg.textContent = `+ ${text}`;
            feed.appendChild(msg);
            setTimeout(() => msg.remove(), 2600);
        }

        updateHUD() {
            const hpEl = document.getElementById('hud-health');
            const armorEl = document.getElementById('hud-armor');
            hpEl.textContent = this.player.hp;
            armorEl.textContent = this.player.armor;

            if (this.player.hp <= 25) hpEl.classList.add('hud-danger');
            else hpEl.classList.remove('hud-danger');

            const w = this.weapons[this.activeWeapon];
            document.getElementById('weapon-title').textContent = w.name;
            document.getElementById('ammo-clip').textContent = w.clip === Infinity ? 'INF' : w.clip;
            document.getElementById('ammo-reserve').textContent = w.reserve === Infinity ? '' : `/ ${w.reserve}`;

            // Slot highlights
            for (let i = 0; i < 3; i++) {
                const slot = document.getElementById(`slot-${i + 1}`);
                slot.style.opacity = this.weapons[i].unlocked ? '1' : '0.28';
                slot.classList.toggle('active', i === this.activeWeapon);
            }
        }

        endGame(victory) {
            this.gameEnded = true;
            this.isPlaying = false;
            document.exitPointerLock();

            document.getElementById('hud').style.display = 'none';
            const endScreen = document.getElementById('end-screen');
            endScreen.style.display = 'flex';

            const title = document.getElementById('end-title');
            const sub = document.getElementById('end-subtitle');
            if (victory) {
                title.textContent = 'SURFACE REACHED';
                title.style.color = '#44ff77';
                sub.textContent = 'SECTOR C CONTAINMENT BREACH SURVIVED';
            } else {
                title.textContent = 'SUBJECT TERMINATED';
                title.style.color = '#ff3b2f';
                sub.textContent = 'HEV MARK IV VITAL SIGNS FLATLINED';
            }

            const mins = String(Math.floor(this.elapsedTime / 60)).padStart(2, '0');
            const secs = String(Math.floor(this.elapsedTime % 60)).padStart(2, '0');
            document.getElementById('end-stats').innerHTML =
                `Hostiles Neutralized: <b>${this.kills}</b><br>` +
                `Mission Duration: <b>${mins}:${secs}</b>`;
        }

        updatePlayerMovement(dt) {
            const forward = new THREE.Vector3(-Math.sin(this.player.yaw), 0, -Math.cos(this.player.yaw));
            const right = new THREE.Vector3(Math.cos(this.player.yaw), 0, -Math.sin(this.player.yaw));

            const wishDir = new THREE.Vector3();
            if (this.keys['KeyW']) wishDir.add(forward);
            if (this.keys['KeyS']) wishDir.sub(forward);
            if (this.keys['KeyD']) wishDir.add(right);
            if (this.keys['KeyA']) wishDir.sub(right);
            if (wishDir.lengthSq() > 0) wishDir.normalize();

            const isSprinting = Boolean(this.keys['ShiftLeft'] || this.keys['ShiftRight']);
            const speed = isSprinting ? 9.6 : 6.2;

            this.player.vel.x = wishDir.x * speed;
            this.player.vel.z = wishDir.z * speed;

            // Jump & Gravity
            if (this.keys['Space'] && this.player.grounded) {
                this.player.vel.y = 7.4;
                this.player.grounded = false;
            }
            this.player.vel.y -= 20.0 * dt;

            // Integrate Position
            this.player.pos.x += this.player.vel.x * dt;
            this.player.pos.z += this.player.vel.z * dt;
            this.player.pos.y += this.player.vel.y * dt;

            // Floor clamp
            if (this.player.pos.y <= 1.7) {
                this.player.pos.y = 1.7;
                this.player.vel.y = 0;
                this.player.grounded = true;
            }

            // Smooth Circle-vs-AABB Sliding Wall Collisions
            const radius = 0.52;
            for (const col of this.level.colliders) {
                if (!col.active) continue;
                const closestX = THREE.MathUtils.clamp(this.player.pos.x, col.minX, col.maxX);
                const closestZ = THREE.MathUtils.clamp(this.player.pos.z, col.minZ, col.maxZ);
                const dx = this.player.pos.x - closestX;
                const dz = this.player.pos.z - closestZ;
                const distSq = dx * dx + dz * dz;

                if (distSq < radius * radius) {
                    const dist = Math.sqrt(distSq) || 0.001;
                    const push = radius - dist;
                    this.player.pos.x += (dx / dist) * push;
                    this.player.pos.z += (dz / dist) * push;
                }
            }

            // Footstep Audio Synthesizer
            const horizSpeed = Math.hypot(this.player.vel.x, this.player.vel.z);
            if (this.player.grounded && horizSpeed > 0.5) {
                this.player.stepTimer += dt * (isSprinting ? 14.5 : 10.0);
                if (this.player.stepTimer >= Math.PI) {
                    this.player.stepTimer = 0;
                    this.sound.playFootstep(isSprinting);
                }
            }

            // Apply Camera Transform
            this.camera.position.copy(this.player.pos);
            this.camera.rotation.y = this.player.yaw;
            this.camera.rotation.x = this.player.pitch;

            // Check Pickups
            for (let i = this.level.pickups.length - 1; i >= 0; i--) {
                const p = this.level.pickups[i];
                if (this.player.pos.distanceTo(p.mesh.position) < 1.55) {
                    let collected = false;
                    if (p.kind === 'health' && this.player.hp < 100) {
                        this.player.hp = Math.min(100, this.player.hp + 25);
                        this.addPickupMessage('MEDKIT +25 HP');
                        this.flashHealOverlay();
                        collected = true;
                    } else if (p.kind === 'armor' && this.player.armor < 100) {
                        this.player.armor = Math.min(100, this.player.armor + 25);
                        this.addPickupMessage('HEV BATTERY +25 SUIT');
                        this.flashHealOverlay();
                        collected = true;
                    } else if (p.kind === 'ammo') {
                        this.weapons[1].reserve += 15;
                        this.weapons[2].reserve += 30;
                        this.addPickupMessage('AMMUNITION ACQUIRED');
                        collected = true;
                    } else if (p.kind === 'pistol') {
                        this.weapons[1].unlocked = true;
                        this.weapons[1].reserve += 30;
                        this.switchWeapon(1);
                        this.addPickupMessage('9MM TACTICAL PISTOL');
                        collected = true;
                    } else if (p.kind === 'smg') {
                        this.weapons[2].unlocked = true;
                        this.weapons[2].reserve += 60;
                        this.switchWeapon(2);
                        this.addPickupMessage('MP5 SUBMACHINE GUN');
                        collected = true;
                    }

                    if (collected) {
                        this.sound.playPickup();
                        this.scene.remove(p.mesh);
                        this.level.pickups.splice(i, 1);
                        this.updateHUD();
                    }
                }
            }

            // Check Nearby Interactable Prompts
            const promptEl = document.getElementById('interact-prompt');
            let nearPrompt = null;
            for (const item of this.level.interactables) {
                if (this.player.pos.distanceTo(item.pos) <= item.radius) {
                    if (item.type === 'switch' && !this.level.powerRestored) {
                        nearPrompt = '[E] ACTIVATE POWER OVERRIDE';
                    } else if (item.type === 'door' && !this.level.powerRestored) {
                        nearPrompt = '[LOCKED] REQUIRES SECTOR POWER';
                    } else if (item.type === 'elevator') {
                        nearPrompt = this.level.powerRestored
                            ? '[E] ACTIVATE SURFACE ELEVATOR'
                            : '[OFFLINE] RESTORE SECTOR POWER';
                    }
                }
            }
            if (nearPrompt) {
                promptEl.textContent = nearPrompt;
                promptEl.style.display = 'block';
            } else {
                promptEl.style.display = 'none';
            }
        }

        animate(now) {
            requestAnimationFrame(this.animate);
            const dt = Math.min((now - this.lastTime) / 1000, 0.05);
            this.lastTime = now;

            if (this.isPlaying) {
                this.elapsedTime += dt;
                this.fireCooldown = Math.max(0, this.fireCooldown - dt);

                // Automatic SMG sustained fire
                if (this.mouseDown && this.activeWeapon === 2) {
                    this.attemptAttack();
                }

                this.updatePlayerMovement(dt);
                this.level.update(dt);
                this.enemyManager.update(dt, this.player.pos, (dmg) => this.damagePlayer(dmg));

                const horizSpeed = Math.hypot(this.player.vel.x, this.player.vel.z);
                const isSprinting = Boolean(this.keys['ShiftLeft'] || this.keys['ShiftRight']);
                this.viewmodel.update(
                    dt,
                    horizSpeed,
                    this.player.grounded,
                    isSprinting,
                    this.activeWeapon,
                    this.scene
                );

                // Dynamic Crosshair Expansion
                this.crosshairSpread = THREE.MathUtils.lerp(
                    this.crosshairSpread,
                    horizSpeed > 0.5 ? 6 : 0,
                    dt * 14
                );
                const sp = this.crosshairSpread;
                document.getElementById('ch-top').style.transform = `translateY(${-sp}px)`;
                document.getElementById('ch-bottom').style.transform = `translateY(${sp}px)`;
                document.getElementById('ch-left').style.transform = `translateX(${-sp}px)`;
                document.getElementById('ch-right').style.transform = `translateX(${sp}px)`;
            }

            // Update Impact Sparks & Explosion Particles
            for (let i = this.particles.length - 1; i >= 0; i--) {
                const pt = this.particles[i];
                pt.life -= dt;
                pt.vel.y -= 15 * dt;
                pt.mesh.position.addScaledVector(pt.vel, dt);
                if (pt.life <= 0) {
                    this.scene.remove(pt.mesh);
                    this.particles.splice(i, 1);
                }
            }

            this.renderer.render(this.scene, this.camera);
        }
    }

    window.onload = () => {
        new SectorCGame();
    };
    </script>
</body>
</html>
