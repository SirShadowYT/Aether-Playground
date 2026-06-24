<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aether Playground: Steampunk Arena</title>
    <style>
        body {
            margin: 0;
            background-color: #0f0f14;
            font-family: 'Courier New', Courier, monospace;
            color: #d5a6bd;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            user-select: none;
        }
        h1 {
            color: #e67e22;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin: 5px;
            text-shadow: 0 0 10px rgba(230, 126, 34, 0.5);
        }
        #game-wrapper {
            display: flex;
            gap: 20px;
            background: #1a1a24;
            padding: 20px;
            border-radius: 12px;
            border: 2px solid #3e2723;
            box-shadow: 0 0 30px rgba(0,0,0,0.8);
        }
        canvas {
            background-color: #2c1d11; /* Roestbruine fabrieksvloer */
            border: 3px solid #e67e22;
            cursor: crosshair;
        }
        .sidebar {
            width: 250px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }
        .panel {
            background: #2d2d3d;
            border: 1px solid #e67e22;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 10px;
        }
        .panel h3 { margin-top: 0; color: #f1c40f; }
        .stat { font-size: 16px; margin: 8px 0; color: #fff; }
        .shop-btn {
            width: 100%;
            background: #e67e22;
            color: #000;
            border: none;
            padding: 10px;
            font-weight: bold;
            font-family: inherit;
            margin-top: 8px;
            cursor: pointer;
            border-radius: 4px;
            transition: 0.2s;
        }
        .shop-btn:hover { background: #f39c12; }
        .instructions {
            font-size: 12px;
            color: #95a5a6;
            line-height: 1.4;
        }
    </style>
</head>
<body>

    <h1>⚡ Aether Playground ⚡</h1>
    
    <div id="game-wrapper">
        <canvas id="arena" width="800" height="600"></canvas>

        <div class="sidebar">
            <div class="panel">
                <h3>⚙️ STATUS</h3>
                <div class="stat">Aether Geoogst: <span id="ui-aether">0</span>%</div>
                <div class="stat">Schroeven: <span id="ui-scraps">0</span>🔧</div>
                <div class="stat">Super Vochtigheid: <span id="ui-super">0</span>%</div>
            </div>

            <div class="panel">
                <h3>🛠️ SMEDERIJ (SHOP)</h3>
                <button class="shop-btn" onclick="buyUpgrade('dmg')">💥 +4 Schade (Kosten: 30 🔧)</button>
                <button class="shop-btn" onclick="buyUpgrade('hp')">🛡️ +25 Max HP (Kosten: 40 🔧)</button>
                <button class="shop-btn" onclick="buyUpgrade('speed')">⚡ Snelheid (Kosten: 50 🔧)</button>
            </div>

            <div class="panel instructions">
                <h3>🎮 BESTURING</h3>
                <b>Lopen:</b> W, A, S, D of Pijltoetsen<br>
                <b>Mikken:</b> Muis bewegen<br>
                <b>Schieten:</b> Linkermuisknop<br>
                <b>⚡ SUPER:</b> Spatiebalk (balk onder tank vol)<br><br>
                <i>Doel: Sta in de paarse gloed in het midden om de Reactor te oogsten tot 100%!</i>
            </div>
        </div>
    </div>

<script>
const canvas = document.getElementById("arena");
const ctx = canvas.getContext("2d");

// Game variabelen
let player = {
    x: 150, y: 300,
    speed: 3,
    hp: 150, maxHp: 150,
    scraps: 0, aetherProgress: 0,
    dmgBonus: 0,
    superCharge: 0, maxSuper: 100,
    angle: 0
};

let enemies = [];
let bullets = [];
let particles = [];
let keys = {};
let mouse = { x: 0, y: 0 };
let reactor = { x: 400, y: 300, radius: 60, pulse: 0, angle: 0 };
let spawnTimer = 0;
let shootCooldown = 0;

// Inputs registreren
window.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;
    if (e.key === " " || e.key === "Spacebar") useSuperAbility();
});
window.addEventListener("keyup", e => keys[e.key.toLowerCase()] = false);
canvas.addEventListener("mousemove", e => {
    const rect = canvas.getBoundingClientRect();
    mouse.x = e.clientX - rect.left;
    mouse.y = e.clientY - rect.top;
});
canvas.addEventListener("mousedown", () => fireWeapon());

// Shop Systeem
function buyUpgrade(type) {
    if (type === 'dmg' && player.scraps >= 30) {
        player.scraps -= 30; player.dmgBonus += 4;
    } else if (type === 'hp' && player.scraps >= 40) {
        player.scraps -= 40; player.maxHp += 25; player.hp = player.maxHp;
    } else if (type === 'speed' && player.scraps >= 50) {
        player.scraps -= 50; player.speed += 0.4;
    } else {
        alert("Niet genoeg schroeven 🔧 of upgrade maximaal!");
    }
    updateUI();
}

function updateUI() {
    document.getElementById("ui-aether").innerText = Math.floor(player.aetherProgress);
    document.getElementById("ui-scraps").innerText = player.scraps;
    document.getElementById("ui-super").innerText = Math.floor(player.superCharge);
}

// Hulppartikels voor explosies/lasers
function createParticle(x, y, color) {
    for (let i = 0; i < 5; i++) {
        particles.push({
            x: x, y: y,
            vx: (Math.random() - 0.5) * 4,
            vy: (Math.random() - 0.5) * 4,
            life: 20,
            color: color
        });
    }
}

function fireWeapon() {
    if (shootCooldown > 0) return;
    
    let angle = Math.atan2(mouse.y - player.y, mouse.x - player.x);
    // Voeg een blauwe elektrische kogel toe
    bullets.push({
        x: player.x + Math.cos(angle) * 20,
        y: player.y + Math.sin(angle) * 20,
        vx: Math.cos(angle) * 9,
        vy: Math.sin(angle) * 9,
        dmg: 12 + player.dmgBonus,
        isSuper: false,
        size: 4
    });
    shootCooldown = 20; // Schietsnelheid
}

function useSuperAbility() {
    if (player.superCharge < player.maxSuper) return;
    player.superCharge = 0;
    
    let angle = Math.atan2(mouse.y - player.y, mouse.x - player.x);
    // Mega Overload Beam (Grote vuurstraal die doorloopt)
    for (let i = 0; i < 40; i++) {
        bullets.push({
            x: player.x + Math.cos(angle) * (i * 15),
            y: player.y + Math.sin(angle) * (i * 15),
            vx: Math.cos(angle) * 14,
            vy: Math.sin(angle) * 14,
            dmg: 45 + player.dmgBonus,
            isSuper: true,
            size: 16
        });
    }
}

function update() {
    // 1. Beweging Speler
    let mx = 0, my = 0;
    if (keys["w"] || keys["arrowup"]) my -= 1;
    if (keys["s"] || keys["arrowdown"]) my += 1;
    if (keys["a"] || keys["arrowleft"]) mx -= 1;
    if (keys["d"] || keys["arrowright"]) mx += 1;

    if (mx !== 0 && my !== 0) { mx *= 0.707; my *= 0.707; } // Diagonaal balanceren
    player.x += mx * player.speed;
    player.y += my * player.speed;

    // Grenzen bewaken
    player.x = Math.max(30, Math.min(canvas.width - 30, player.x));
    player.y = Math.max(30, Math.min(canvas.height - 30, player.y));

    // Draaihoek speler berekenen op basis van muis
    player.angle = Math.atan2(mouse.y - player.y, mouse.x - player.x);

    if (shootCooldown > 0) shootCooldown--;

    // 2. Reactor zone logica (King of the hill concept)
    reactor.pulse += 0.05;
    reactor.angle += 0.01;
    let distToReactor = Math.hypot(player.x - reactor.x, player.y - reactor.y);
    if (distToReactor < reactor.radius) {
        player.aetherProgress += 0.05; // Oogsten
        if (player.aetherProgress >= 100) {
            alert("VICTORIE! Je hebt de Aether Reactor volledig overgenomen!");
            resetGame();
        }
        updateUI();
    }

    // 3. Spawn Mechanische Vijanden
    spawnTimer++;
    if (spawnTimer > 100) {
        let side = Math.random() < 0.5;
        let ex = side ? 0 : canvas.width;
        let ey = Math.random() * canvas.height;
        
        let type = Math.random() < 0.3 ? "golem" : "drone"; // 2 unieke soorten vijanden

        enemies.push({
            x: ex, y: ey,
            type: type,
            hp: type === "golem" ? 60 : 20,
            maxHp: type === "golem" ? 60 : 20,
            speed: type === "golem" ? 1.2 : 2.5,
            size: type === "golem" ? 22 : 14,
            rotation: 0
        });
        spawnTimer = 0;
    }

    // 4. Update Kogels
    bullets.forEach((b, bIdx) => {
        b.x += b.vx; b.y += b.vy;
        if (b.x < 0 || b.x > canvas.width || b.y < 0 || b.y > canvas.height) {
            bullets.splice(bIdx, 1);
        }
    });

    // 5. Update Vijanden & Botsingen
    enemies.forEach((e, eIdx) => {
        let angleToPlayer = Math.atan2(player.y - e.y, player.x - e.x);
        e.x += Math.cos(angleToPlayer) * e.speed;
        e.y += Math.sin(angleToPlayer) * e.speed;
        e.rotation += 0.05;

        // Geraakt door kogel?
        bullets.forEach((b, bIdx) => {
            if (Math.hypot(e.x - b.x, e.y - b.y) < e.size + b.size) {
                e.hp -= b.dmg;
                createParticle(b.x, b.y, "#f1c40f");
                if (!b.isSuper) bullets.splice(bIdx, 1);

                player.superCharge = Math.min(player.maxSuper, player.superCharge + 5);
                updateUI();

                if (e.hp <= 0) {
                    player.scraps += e.type === "golem" ? 15 : 6; // Valuta verdienen
                    createParticle(e.x, e.y, "#e67e22");
                    enemies.splice(eIdx, 1);
                    updateUI();
                }
            }
        });

        // Vijand raakt speler?
        if (Math.hypot(player.x - e.x, player.y - e.y) < e.size + 20) {
            player.hp -= e.type === "golem" ? 1 : 0.4;
            if (player.hp <= 0) {
                alert("Je Tesla Mech is vernietigd! Game Over.");
                resetGame();
            }
        }
    });

    // Partikels updaten
    particles.forEach((p, idx) => {
        p.x += p.vx; p.y += p.vy; p.life--;
        if (p.life <= 0) particles.splice(idx, 1);
    });
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Gridtekening op de vloer (Steampunk fabriek stijl)
    ctx.strokeStyle = "#3e2723"; ctx.lineWidth = 1;
    for(let i=0; i<canvas.width; i+=40) {
        ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i, canvas.height); ctx.stroke();
    }
    for(let j=0; j<canvas.height; j+=40) {
        ctx.beginPath(); ctx.moveTo(0, j); ctx.lineTo(canvas.width, j); ctx.stroke();
    }

    // --- TEKENING CENTRAL REACTOR ---
    let pulseRadius = reactor.radius + Math.sin(reactor.pulse) * 8;
    ctx.fillStyle = "rgba(155, 89, 182, 0.2)";
    ctx.beginPath(); ctx.arc(reactor.x, reactor.y, pulseRadius, 0, Math.PI*2); ctx.fill();

    ctx.save();
    ctx.translate(reactor.x, reactor.y);
    ctx.rotate(reactor.angle);
    ctx.strokeStyle = "#9b59b6"; ctx.lineWidth = 4;
    ctx.strokeRect(-25, -25, 50, 50); // Draaiende kern-onderdelen
    ctx.fillStyle = "#8e44ad";
    ctx.beginPath(); ctx.arc(0, 0, 12, 0, Math.PI*2); ctx.fill();
    ctx.restore();


    // --- TEKENING SPELER (Tesla Shock Trooper Tank) ---
    ctx.save();
    ctx.translate(player.x, player.y);
    
    // Rupsbanden links/rechts
    ctx.fillStyle = "#1e1e24";
    ctx.fillRect(-18, -16, 36, 6);
    ctx.fillRect(-18, 10, 36, 6);
    // Koperen Body
    ctx.fillStyle = "#d35400";
    ctx.fillRect(-12, -12, 24, 24);
    
    // Draaiende Koepel richting muis
    ctx.rotate(player.angle);
    ctx.fillStyle = "#e67e22";
    ctx.fillRect(0, -4, 22, 8); // Loop van het geweer
    ctx.fillStyle = "#3498db"; // Blauwe gloeiende tesla core
    ctx.beginPath(); ctx.arc(0, 0, 7, 0, Math.PI*2); ctx.fill();
    ctx.restore();

    // Speler HP Balk & Super Balk
    ctx.fillStyle = "#555"; ctx.fillRect(player.x - 25, player.y - 32, 50, 5);
    ctx.fillStyle = "#2ecc71"; ctx.fillRect(player.x - 25, player.y - 32, (player.hp / player.maxHp) * 50, 5);
    ctx.fillStyle = player.superCharge >= player.maxSuper ? "#f1c40f" : "#34495e";
    ctx.fillRect(player.x - 25, player.y - 25, (player.superCharge / player.maxSuper) * 50, 3);


    // --- TEKENING VIJANDEN (Geen simpele rondjes) ---
    enemies.forEach(e => {
        ctx.save();
        ctx.translate(e.x, e.y);
        ctx.rotate(e.rotation);

        if (e.type === "drone") {
            // Driehoekige vliegende drone met 'vleugels'
            ctx.fillStyle = "#95a5a6";
            ctx.beginPath();
            ctx.moveTo(15, 0); ctx.lineTo(-10, -12); ctx.lineTo(-10, 12);
            ctx.closePath(); ctx.fill();
            ctx.fillStyle = "#e74c3c"; // Oog van de drone
            ctx.beginPath(); ctx.arc(4, 0, 3, 0, Math.PI*2); ctx.fill();
        } else {
            // Gilded Golem: Zware metalen achthoek
            ctx.fillStyle = "#f39c12"; // Messing kleur
            ctx.lineWidth = 2; ctx.strokeStyle = "#ba4a00";
            ctx.beginPath();
            for (let i = 0; i < 8; i++) {
                let angle = (i * Math.PI) / 4;
                ctx.lineTo(Math.cos(angle) * e.size, Math.sin(angle) * e.size);
            }
            ctx.closePath(); ctx.fill(); ctx.stroke();
            // Energiebanen op de golem
            ctx.fillStyle = "#e74c3c"; ctx.fillRect(-4, -4, 8, 8);
        }
        ctx.restore();

        // Vijand HP balk
        ctx.fillStyle = "#555"; ctx.fillRect(e.x - 15, e.y - e.size - 8, 30, 3);
        ctx.fillStyle = "#e74c3c"; ctx.fillRect(e.x - 15, e.y - e.size - 8, (e.hp / e.maxHp) * 30, 3);
    });

    // --- TEKENING KOGELS & EFFECTEN ---
    bullets.forEach(b => {
        ctx.fillStyle = b.isSuper ? "#e67e22" : "#5dade2";
        ctx.shadowBlur = b.isSuper ? 15 : 5; ctx.shadowColor = ctx.fillStyle;
        ctx.beginPath(); ctx.arc(b.x, b.y, b.size, 0, Math.PI*2); ctx.fill();
        ctx.shadowBlur = 0;
    });

    // Partikels
    particles.forEach(p => {
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x, p.y, 3, 3);
    });
}

function resetGame() {
    player.hp = 150; player.maxHp = 150; player.speed = 3;
    player.scraps = 0; player.aetherProgress = 0; player.superCharge = 0; player.dmgBonus = 0;
    player.x = 150; player.y = 300;
    enemies = []; bullets = []; particles = [];
    updateUI();
}

function gameLoop() {
    update();
    draw();
    requestAnimationFrame(gameLoop);
}

// Kickstart het spel
updateUI();
gameLoop();
</script>

</body>
</html>
