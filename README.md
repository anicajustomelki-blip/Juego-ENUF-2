<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Math-Poly-Melki!</title>
    <style>
        :root {
            --enuf-blue: #003366;
            --enuf-gold: #ffcc00;
            --p1-color: #e74c3c;
            --p2-color: #3498db;
            --hint-color: #9b59b6;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Arial, sans-serif;
            background: linear-gradient(rgba(0, 51, 102, 0.9), rgba(0, 51, 102, 0.9)), 
                        url('https://img.freepik.com/vector-gratis/fondo-formulas-matematicas-dibujadas-mano_23-2148154055.jpg');
            background-size: cover;
            background-attachment: fixed;
            display: flex;
            min-height: 100vh;
            padding: 20px;
            box-sizing: border-box;
        }

        #sidebar {
            width: 280px;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 20px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
            margin-right: 20px;
            border-left: 8px solid var(--enuf-gold);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        #main-game {
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        /* Marcadores de Turno y Tiempos Colectados */
        .turn-card {
            padding: 15px;
            border-radius: 12px;
            font-weight: bold;
            color: white;
            text-align: center;
            width: 140px;
            transition: 0.3s;
        }
        .active-p1 { background: var(--p1-color); box-shadow: 0 0 20px var(--p1-color); transform: scale(1.05); }
        .active-p2 { background: var(--p2-color); box-shadow: 0 0 20px var(--p2-color); transform: scale(1.05); }
        .inactive { background: #7f8c8d; opacity: 0.5; transform: scale(0.95); }

        .time-display {
            font-size: 1.4rem;
            display: block;
            margin-top: 5px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 5px;
            padding: 2px;
        }

        #dice-container {
            width: 80px; height: 80px;
            background: white;
            border: 4px solid var(--enuf-blue);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            margin: 0 auto 10px auto;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            font-weight: bold;
        }

        #board-wrapper {
            position: relative;
            background: rgba(255, 255, 255, 0.95);
            padding: 12px;
            border-radius: 15px;
            box-shadow: 0 10px 50px rgba(0,0,0,0.5);
        }

        .panel {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 15px;
            text-align: center;
            width: 100%;
            max-width: 650px;
            border-bottom: 4px solid var(--enuf-gold);
        }

        #card {
            position: absolute;
            top: 50%; left: 50%;
            transform: translate(-50%, -50%);
            width: 400px;
            background: white;
            border-radius: 25px;
            padding: 30px;
            box-shadow: 0 0 120px rgba(0,0,0,0.9);
            display: none;
            z-index: 100;
            text-align: center;
            border: 6px solid var(--enuf-blue);
        }

        button {
            background: var(--enuf-blue);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 10px;
            font-size: 1rem;
            cursor: pointer;
            margin: 5px;
            font-weight: bold;
        }
        button:hover { filter: brightness(1.2); }
        button:disabled { background: #bdc3c7; cursor: not-allowed; }
        
        .btn-hint { background: var(--hint-color); font-size: 0.8rem; }
        #hint-text { display: none; margin-top: 10px; color: var(--hint-color); font-style: italic; font-weight: bold; }
        .ranking-item { display: flex; justify-content: space-between; padding: 6px; border-bottom: 1px solid #ddd; font-size: 0.9rem;}
    </style>
</head>
<body>

<div id="sidebar">
    <div>
        <h2 style="color: var(--enuf-blue); text-align: center; margin-top: 0;">🏆 Tabla de Velocidad</h2>
        <div id="leaderboard-list"></div>
    </div>
    <div style="font-size: 0.8rem; color: gray; text-align: center; border-top: 1px solid #ddd; padding-top: 10px;">
        ENUF - Lic. en Enseñanza de las Matemáticas
    </div>
</div>

<div id="main-game">
    <!-- Registro -->
    <div id="registration" class="panel">
        <h1 style="color: var(--enuf-blue); margin: 0 0 10px 0;">Math-Poly ⚔️</h1>
        <p style="margin: 0 0 20px 0; color: gray;">Tiempo Individual por Turno</p>
        <div style="display: flex; justify-content: space-around; margin-bottom: 15px;">
            <input type="text" id="p1Name" placeholder="Nombre Jugador 1" style="padding:10px; width:40%; border: 2px solid var(--p1-color); border-radius:8px;">
            <input type="text" id="p2Name" placeholder="Nombre Jugador 2" style="padding:10px; width:40%; border: 2px solid var(--p2-color); border-radius:8px;">
        </div>
        <button onclick="initGame()">¡Iniciar Carrera!</button>
    </div>

    <!-- Controles Dinámicos -->
    <div id="game-controls" class="panel" style="display:none">
        <div style="display:flex; justify-content: space-around; align-items: center;">
            <div id="p1-card" class="turn-card active-p1">
                <span id="lblP1">J1</span>
                <span id="p1-timer" class="time-display">00:00</span>
            </div>
            
            <div style="text-align: center;">
                <div id="dice-container">?</div>
                <button id="diceBtn" onclick="rollDice()">Lanzar Dado 🎲</button>
            </div>

            <div id="p2-card" class="turn-card inactive">
                <span id="lblP2">J2</span>
                <span id="p2-timer" class="time-display">00:00</span>
            </div>
        </div>
    </div>

    <!-- Tablero -->
    <div id="board-wrapper">
        <canvas id="gameCanvas" width="720" height="720"></canvas>
        
        <div id="card">
            <h2 id="cardTitle">TIPO</h2>
            <h4 id="currentPlayerCard" style="margin: 0;">Turno de: X</h4>
            <p id="cardText" style="font-size: 1.1rem; line-height: 1.4; margin: 15px 0;"></p>
            
            <div id="mathInput" style="display:none">
                <input type="number" id="userAnswer" style="padding:10px; width:80px; font-size: 1.1rem; text-align: center;">
                <button onclick="checkAnswer('numeric')">Validar</button>
            </div>

            <div id="optionButtons" style="display:none">
                <button onclick="checkAnswer(true)" style="background: #2ecc71;">VERDADERO</button>
                <button onclick="checkAnswer(false)" style="background: #e74c3c;">FALSO</button>
            </div>

            <button id="btnHint" class="btn-hint" onclick="showHint()">💡 Pedir una pista</button>
            <p id="hint-text"></p>
            
            <button id="closeBtn" onclick="closeCard()" style="display:none; margin-top:15px; background: #2ecc71;">Continuar Turno</button>
        </div>
    </div>
</div>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const boardSize = 8;
    const totalCells = (boardSize * 4) - 4;
    
    // Configuración de Audio API
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    
    function playSound(freq, type = 'sine', duration = 0.1) {
        try {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
            gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + duration);
        } catch(e){}
    }

    let game = {
        p1: { name: '', pos: 0, color: '#e74c3c', seconds: 0 },
        p2: { name: '', pos: 0, color: '#3498db', seconds: 0 },
        turn: 1, 
        timerInterval: null,
        isMoving: false,
        records: JSON.parse(localStorage.getItem('enuf_versus_individual_records')) || []
    };

    const cellTypes = ['INICIO', 'PROBLEMA', 'TEORÍA', 'RETROCEDE', 'FALSO/VERDAD', 'VUELVE TIRAR', 'RETO FÍSICO', 'PROBLEMA'];

    function initGame() {
        const n1 = document.getElementById('p1Name').value;
        const n2 = document.getElementById('p2Name').value;
        if(!n1 || !n2) return alert("Ambos jugadores deben registrar su nombre.");
        
        game.p1.name = n1; game.p2.name = n2;
        document.getElementById('lblP1').innerText = n1;
        document.getElementById('lblP2').innerText = n2;
        document.getElementById('registration').style.display = 'none';
        document.getElementById('game-controls').style.display = 'block';
        
        playSound(523.25, 'sine', 0.3); // Sonido de inicio

        // Arrancar el cronómetro individual
        startIndividualTimer();
        updateLeaderboard();
        draw();
    }

    function startIndividualTimer() {
        if(game.timerInterval) clearInterval(game.timerInterval);
        game.timerInterval = setInterval(() => {
            if(game.turn === 1) {
                game.p1.seconds++;
                formatTime('p1-timer', game.p1.seconds);
            } else {
                game.p2.seconds++;
                formatTime('p2-timer', game.p2.seconds);
            }
        }, 1000);
    }

    function formatTime(id, totalSecs) {
        const m = Math.floor(totalSecs / 60).toString().padStart(2, '0');
        const s = (totalSecs % 60).toString().padStart(2, '0');
        document.getElementById(id).innerText = `${m}:${s}`;
    }

    function getCoords(i) {
        const s = canvas.width / boardSize;
        if (i < boardSize) return { x: i * s, y: 0 };
        if (i < boardSize * 2 - 1) return { x: (boardSize - 1) * s, y: (i - (boardSize - 1)) * s };
        if (i < boardSize * 3 - 2) return { x: (boardSize * 3 - 3 - i) * s, y: (boardSize - 1) * s };
        return { x: 0, y: (totalCells - i) * s };
    }

    function draw() {
        ctx.clearRect(0,0,canvas.width, canvas.height);
        const s = canvas.width / boardSize;
        
        for(let i=0; i<totalCells; i++) {
            const {x, y} = getCoords(i);
            ctx.fillStyle = i===0 ? '#2ecc71' : 'white';
            ctx.strokeStyle = '#003366';
            ctx.lineWidth = 3;
            ctx.fillRect(x,y,s,s);
            ctx.strokeRect(x,y,s,s);
            ctx.fillStyle = '#333';
            ctx.font = "bold 10px Arial";
            ctx.fillText(i===0 ? 'INICIO' : cellTypes[i % cellTypes.length], x+5, y+25);
            ctx.fillStyle = 'gray';
            ctx.fillText(`#${i}`, x+5, y+s-10);
        }

        const p1Coord = getCoords(game.p1.pos);
        const p2Coord = getCoords(game.p2.pos);
        const sSize = s;

        // Ficha P1
        ctx.fillStyle = game.p1.color;
        ctx.beginPath(); ctx.arc(p1Coord.x + sSize/3, p1Coord.y + sSize/2, 16, 0, Math.PI*2); ctx.fill();
        ctx.strokeStyle = "white"; ctx.lineWidth = 3; ctx.stroke();

        // Ficha P2
        ctx.fillStyle = game.p2.color;
        ctx.beginPath(); ctx.arc(p2Coord.x + (sSize*2)/3, p2Coord.y + sSize/2, 16, 0, Math.PI*2); ctx.fill();
        ctx.strokeStyle = "white"; ctx.lineWidth = 3; ctx.stroke();
    }

    function rollDice() {
        if(game.isMoving) return;
        game.isMoving = true;
        document.getElementById('diceBtn').disabled = true;
        
        let roll = 0;
        let shuffle = setInterval(() => {
            roll = Math.floor(Math.random()*6)+1;
            document.getElementById('dice-container').innerText = roll;
            playSound(150 + (roll * 40), 'triangle', 0.05); // Efecto ráfaga de dado
        }, 600 / 12);

        setTimeout(() => {
            clearInterval(shuffle);
            playSound(400, 'square', 0.15); // Fin de giro dado
            let steps = 0;
            let activePlayer = game.turn === 1 ? game.p1 : game.p2;

            let walk = setInterval(() => {
                activePlayer.pos++;
                playSound(280 + (steps * 30), 'sine', 0.08); // Sonido de avance paso a paso
                
                if(activePlayer.pos >= totalCells) { 
                    activePlayer.pos = totalCells-1; 
                    clearInterval(walk); 
                    draw(); 
                    win(activePlayer); 
                    return; 
                }
                
                draw(); 
                steps++;
                if(steps >= roll) { 
                    clearInterval(walk); 
                    handleLanding(activePlayer); 
                }
            }, 250);
        }, 600);
    }

    function handleLanding(player) {
        const type = cellTypes[player.pos % cellTypes.length];
        const card = document.getElementById('card');
        
        card.style.display = 'block';
        document.getElementById('currentPlayerCard').innerText = `Responde: ${player.name}`;
        document.getElementById('currentPlayerCard').style.color = game.turn === 1 ? game.p1.color : game.p2.color;
        document.getElementById('hint-text').style.display = 'none';
        document.getElementById('btnHint').style.display = 'inline-block';
        document.getElementById('closeBtn').style.display = 'none';
        document.getElementById('mathInput').style.display = 'none';
        document.getElementById('optionButtons').style.display = 'none';

        window.extraTurn = false;

        if(type === 'PROBLEMA') {
            playSound(600, 'sine', 0.1);
            const isMCD = Math.random() > 0.5;
            const n1 = (Math.floor(Math.random()*3)+2)*4;
            const n2 = (Math.floor(Math.random()*3)+2)*6;
            document.getElementById('cardTitle').innerText = isMCD ? "Calcula MCD" : "Calcula mcm";
            document.getElementById('cardText').innerText = `¿Cuál es el ${isMCD ? 'MCD' : 'mcm'} de ${n1} y ${n2}?`;
            document.getElementById('mathInput').style.display = 'block';
            
            const gcd = (a, b) => b === 0 ? a : gcd(b, a % b);
            window.ans = isMCD ? gcd(n1, n2) : (n1*n2)/gcd(n1, n2);
            window.hint = isMCD ? "Pista: ¿Cuál es el número más grande que divide exactamente a ambos?" : "Pista: Es el primer número donde coinciden sus tablas de multiplicar.";
        } 
        else if(type === 'TEORÍA') {
            playSound(600, 'sine', 0.1);
            document.getElementById('cardTitle').innerText = "📚 Pregunta de Teoría";
            const q = [
                {t: "Si dos números no comparten divisores excepto el 1, ¿su MCD es...?", a: 1, h: "A este tipo de números se les conoce como primos entre sí."},
                {t: "El mcm de 5 y 3 es...", a: 15, h: "Como ambos son números primos, su múltiplo menor es su multiplicación directa."}
            ];
            const sel = q[Math.floor(Math.random()*q.length)];
            document.getElementById('cardText').innerText = sel.t;
            document.getElementById('mathInput').style.display = 'block';
            window.ans = sel.a; window.hint = sel.h;
        }
        else if(type === 'FALSO/VERDAD') {
            playSound(600, 'sine', 0.1);
            document.getElementById('cardTitle').innerText = "🤔 ¿Verdad o Mentira?";
            const q = [
                {t: "El MCD de 10 y 20 es 20.", a: false, h: "Pista: Un divisor no puede ser mayor que el menor de los números originales (10)."},
                {t: "El mcm de 4 y 8 es 8.", a: true, h: "Pista: El número 8 contiene exactamente una vez al 8 y dos veces al 4."}
            ];
            const sel = q[Math.floor(Math.random()*q.length)];
            document.getElementById('cardText').innerText = sel.t;
            document.getElementById('optionButtons').style.display = 'block';
            window.ans = sel.a; window.hint = sel.h;
        }
        else if(type === 'RETO FÍSICO') {
            playSound(440, 'triangle', 0.15);
            document.getElementById('cardTitle').innerText = "🏃 ¡Reto Físico!";
            document.getElementById('cardText').innerText = "¡Haz 5 sentadillas rápidas para mantener tu posición en la casilla!";
            document.getElementById('btnHint').style.display = 'none';
            document.getElementById('closeBtn').style.display = 'inline-block';
        }
        else {
            if(type === 'RETROCEDE') {
                playSound(180, 'sawtooth', 0.3); // Sonido triste / castigo
                document.getElementById('cardTitle').innerText = "⚠️ ¡Mala Suerte!";
                document.getElementById('cardText').innerText = "¡Oh no! Caes en zona inestable y retrocedes 2 casillas.";
                setTimeout(() => { player.pos = Math.max(0, player.pos - 2); draw(); }, 1200);
            } else {
                playSound(880, 'sine', 0.2); // Sonido alegre
                document.getElementById('cardTitle').innerText = "✨ ¡Casilla Extra!";
                document.getElementById('cardText').innerText = "¡Increíble! Conservas el dado para un lanzamiento extra inmediato.";
                window.extraTurn = true;
            }
            document.getElementById('btnHint').style.display = 'none';
            document.getElementById('closeBtn').style.display = 'inline-block';
        }
    }

    function checkAnswer(input) {
        let user;
        if(input === 'numeric') {
            user = parseInt(document.getElementById('userAnswer').value);
            if(user === window.ans) success(); else { playSound(120, 'sawtooth', 0.2); alert("¡Oh, error! Inténtalo de nuevo o revisa la pista."); }
        } else {
            if(input === window.ans) success(); else { playSound(120, 'sawtooth', 0.2); alert("¡Incorrecto! Analiza la regla teórica."); }
        }
    }

    function success() {
        playSound(987.77, 'sine', 0.15); // Sonido de acierto agudo
        setTimeout(() => playSound(1318.51, 'sine', 0.2), 100);
        alert("¡Excelente! Respuesta correcta.");
        document.getElementById('closeBtn').style.display = 'inline-block';
        document.getElementById('mathInput').style.display = 'none';
        document.getElementById('optionButtons').style.display = 'none';
    }

    function showHint() {
        playSound(550, 'sine', 0.05);
        document.getElementById('hint-text').innerText = window.hint;
        document.getElementById('hint-text').style.display = 'block';
    }

    function closeCard() {
        document.getElementById('card').style.display = 'none';
        document.getElementById('userAnswer').value = '';
        
        if(!window.extraTurn) {
            // Cambiar turno
            game.turn = game.turn === 1 ? 2 : 1;
            
            // Cambiar iluminación visual de las tarjetas superiores
            if(game.turn === 1) {
                document.getElementById('p1-card').className = "turn-card active-p1";
                document.getElementById('p2-card').className = "turn-card inactive";
            } else {
                document.getElementById('p1-card').className = "turn-card inactive";
                document.getElementById('p2-card').className = "turn-card active-p2";
            }
        }
        
        game.isMoving = false;
        document.getElementById('diceBtn').disabled = false;
    }

    function updateLeaderboard() {
        const container = document.getElementById('leaderboard-list');
        container.innerHTML = "";
        game.records.sort((a,b) => a.sec - b.sec).slice(0,5).forEach(r => {
            container.innerHTML += `<div class="ranking-item"><span>🥇 ${r.winner}</span><b>${r.time}</b></div>`;
        });
    }

    function win(player) {
        clearInterval(game.timerInterval);
        
        // Melodía de victoria
        playSound(523, 'sine', 0.15);
        setTimeout(() => playSound(659, 'sine', 0.15), 150);
        setTimeout(() => playSound(783, 'sine', 0.15), 300);
        setTimeout(() => playSound(1046, 'sine', 0.4), 450);

        const m = Math.floor(player.seconds / 60).toString().padStart(2, '0');
        const s = (player.seconds % 60).toString().padStart(2, '0');
        const timeStr = `${m}:${s}`;
        
        game.records.push({winner: player.name, time: timeStr, sec: player.seconds});
        localStorage.setItem('enuf_versus_individual_records', JSON.stringify(game.records));
        
        alert(`🎉 ¡TENEMOS UN GANADOR!\n\n${player.name} ha ganado el juego usando un tiempo neto de pensamiento de ${timeStr}.`);
        location.reload();
    }

    updateLeaderboard();
</script>
</body>
</html>
