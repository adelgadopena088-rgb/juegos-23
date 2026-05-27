<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Juegos para perder tiempo</title>
    <style>
        :root {
            --bg-oscuro: #090d16;
            --bg-consola: #141b2d;
            --neon-azul: #00f2ff;
            --neon-verde: #39ff14;
            --neon-rosa: #ff007f;
            --neon-amarillo: #ffea00;
            --texto: #e2e8f0;
        }

        body {
            background-color: var(--bg-oscuro);
            color: var(--texto);
            font-family: 'Courier New', Courier, monospace;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 90vh;
        }

        h1 {
            color: var(--neon-rosa);
            text-shadow: 0 0 10px rgba(255, 0, 127, 0.5);
            margin-bottom: 5px;
            font-size: 2rem;
            text-align: center;
        }

        p {
            color: #64748b;
            margin-top: 0;
            margin-bottom: 25px;
            font-size: 0.9rem;
            text-align: center;
        }

        .menu-juegos {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn-juego {
            background: #1e293b;
            border: 2px solid #334155;
            color: var(--texto);
            padding: 10px 15px;
            font-size: 0.9rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 5px;
            transition: all 0.3s ease;
        }

        .btn-juego:hover {
            border-color: var(--neon-azul);
        }

        .btn-juego.activo {
            background: var(--bg-consola);
            border-color: var(--neon-azul);
            color: var(--neon-azul);
            box-shadow: 0 0 15px rgba(0, 242, 255, 0.4);
        }

        .pantalla-consola {
            background: var(--bg-consola);
            border: 4px solid #334155;
            border-radius: 10px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.7);
            position: relative;
        }

        #marcador {
            font-size: 1.5rem;
            margin-bottom: 15px;
            font-weight: bold;
            letter-spacing: 2px;
        }

        #contenedor-canvas {
            position: relative;
            width: 400px;
            height: 400px;
        }

        canvas {
            background: #000;
            border: 2px solid #1e293b;
            position: absolute;
            top: 0;
            left: 0;
        }

        #cuenta-regresiva {
            position: absolute;
            top: 0;
            left: 0;
            width: 400px;
            height: 400px;
            background: rgba(0, 0, 0, 0.85);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 5rem;
            color: var(--neon-azul);
            font-weight: bold;
            z-index: 10;
            display: none;
        }

        .instrucciones {
            margin-top: 15px;
            font-size: 0.8rem;
            color: #94a3b8;
            text-align: center;
            max-width: 380px;
        }
    </style>
</head>
<body>

    <h1>🕹️ JUEGOS PARA PERDER TIEMPO</h1>
    <p>Para cuando tienes cosas más importantes que hacer...</p>

    <div class="menu-juegos">
        <button class="btn-juego" id="btnSnake" onclick="cambiarJuego('snake')">🐍 Culebrita</button>
        <button class="btn-juego" id="btnPong" onclick="cambiarJuego('pong')">🏓 Pong</button>
        <button class="btn-juego" id="btnDisparos" onclick="cambiarJuego('disparos')">🚀 Disparos</button>
    </div>

    <div class="pantalla-consola">
        <div id="marcador" style="color: var(--neon-verde);">PUNTOS: 0</div>
        
        <div id="contenedor-canvas">
            <div id="cuenta-regresiva">3</div>
            <canvas id="arcadeCanvas" width="400" height="400"></canvas>
        </div>

        <div class="instrucciones" id="textoControles">Cargando...</div>
    </div>

    <script>
        const canvas = document.getElementById("arcadeCanvas");
        const ctx = canvas.getContext("2d");
        const marcador = document.getElementById("marcador");
        const textoControles = document.getElementById("textoControles");
        const divContador = document.getElementById("cuenta-regresiva");

        let juegoActual = ''; 
        let bucleJuego = null;

        // VARIABLES CULEBRITA
        const tamCuadro = 20;
        let culebrita, comida, dx, dy, puntosSnake;

        // VARIABLES PONG
        let jugadorY, pcY, bolaX, bolaY, bolaDX, bolaDY, puntosJugador, puntosPC;
        const altoPaleta = 60, anchoPaleta = 10, radioBola = 6;

        // VARIABLES DISPAROS
        let naveX, disparos, enemigos, puntosDisparos, frecuenciaEnemigos, contadorMarcos;
        const anchoNave = 30, altoNave = 20;

        // Iniciar con la culebrita al cargar la página
        cambiarJuego('snake');

        function cambiarJuego(tipo) {
            if (bucleJuego !== null) {
                clearInterval(bucleJuego);
                bucleJuego = null;
            }
            
            juegoActual = tipo;
            divContador.style.display = "none";

            document.getElementById("btnSnake").classList.remove("activo");
            document.getElementById("btnPong").classList.remove("activo");
            document.getElementById("btnDisparos").classList.remove("activo");

            if (tipo === 'snake') {
                document.getElementById("btnSnake").classList.add("activo");
                marcador.style.color = "var(--neon-verde)";
                textoControles.innerText = "Usa las FLECHAS para moverte. Cuenta regresiva en marcha...";
                prepararSnake();
            } else if (tipo === 'pong') {
                document.getElementById("btnPong").classList.add("activo");
                marcador.style.color = "var(--neon-rosa)";
                textoControles.innerText = "Usa las flechas ARRIBA y ABAJO para mover tu paleta blanca.";
                iniciarPong();
            } else if (tipo === 'disparos') {
                document.getElementById("btnDisparos").classList.add("activo");
                marcador.style.color = "var(--neon-amarillo)";
                textoControles.innerText = "FLECHAS Izquierda/Derecha para moverte. BARRA ESPACIADORA para disparar.";
                iniciarDisparos();
            }
        }

        // ==========================================
        //  1. CULEBRITA
        // ==========================================
        function prepararSnake() {
            culebrita = [{ x: 160, y: 160 }];
            dx = tamCuadro; dy = 0; puntosSnake = 0;
            marcador.innerText = "PUNTOS: " + puntosSnake;
            colocarComida();

            ctx.fillStyle = "black"; ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "red"; ctx.fillRect(comida.x, comida.y, tamCuadro - 2, tamCuadro - 2);
            ctx.fillStyle = "#39ff14"; ctx.fillRect(culebrita[0].x, culebrita[0].y, tamCuadro - 2, tamCuadro - 2);

            let tiempoRestante = 3;
            divContador.innerText = tiempoRestante;
            divContador.style.display = "flex";

            let intervaloContador = setInterval(() => {
                tiempoRestante--;
                if (tiempoRestante > 0) {
                    divContador.innerText = tiempoRestante;
                } else {
                    clearInterval(intervaloContador);
                    divContador.style.display = "none";
                    if(bucleJuego === null && juegoActual === 'snake') {
                        bucleJuego = setInterval(jugarSnake, 120); 
                    }
                }
            }, 1000);
        }

        function jugarSnake() {
            const cabeza = culebrita[0];
            if (cabeza.x < 0 || cabeza.x >= canvas.width || cabeza.y < 0 || cabeza.y >= canvas.height ||
                culebrita.slice(1).some(s => s.x === cabeza.x && s.y === cabeza.y)) {
                clearInterval(bucleJuego); bucleJuego = null;
                alert("Game Over. Puntos: " + puntosSnake);
                prepararSnake();
                return;
            }

            ctx.fillStyle = "black"; ctx.fillRect(0, 0, canvas.width, canvas.height);
            const nuevaCabeza = { x: cabeza.x + dx, y: cabeza.y + dy };
            culebrita.unshift(nuevaCabeza);

            if (nuevaCabeza.x === comida.x && nuevaCabeza.y === comida.y) {
                puntosSnake += 10; marcador.innerText = "PUNTOS: " + puntosSnake; colocarComida();
            } else { culebrita.pop(); }

            ctx.fillStyle = "red"; ctx.fillRect(comida.x, comida.y, tamCuadro - 2, tamCuadro - 2);
            ctx.fillStyle = "#39ff14"; culebrita.forEach(s => ctx.fillRect(s.x, s.y, tamCuadro - 2, tamCuadro - 2));
        }

        function colocarComida() {
            comida = {
                x: Math.floor(Math.random() * (canvas.width / tamCuadro)) * tamCuadro,
                y: Math.floor(Math.random() * (canvas.height / tamCuadro)) * tamCuadro
            };
        }

        // ==========================================
        //  2. PONG
        // ==========================================
        function iniciarPong() {
            jugadorY = 170; pcY = 170; bolaX = 200; bolaY = 200; bolaDX = 4; bolaDY = 4;
            puntosJugador = 0; puntosPC = 0;
            marcador.innerText = `${puntosJugador} - ${puntosPC}`;
            bucleJuego = setInterval(jugarPong, 1000 / 60);
        }

        function jugarPong() {
            bolaX += bolaDX; bolaY += bolaDY;
            if (bolaY - radioBola < 0 || bolaY + radioBola > canvas.height) bolaDY = -bolaDY;
            if (pcY + altoPaleta / 2 < bolaY) pcY += 3.5; else pcY -= 3.5;

            if (bolaX - radioBola <= anchoPaleta && bolaY >= jugadorY && bolaY <= jugadorY + altoPaleta) {
                bolaDX = -bolaDX; bolaX = anchoPaleta + radioBola;
            }
            if (bolaX + radioBola >= canvas.width - anchoPaleta && bolaY >= pcY && bolaY <= pcY + altoPaleta) {
                bolaDX = -bolaDX; bolaX = canvas.width - anchoPaleta - radioBola;
            }

            if (bolaX < 0) { puntosPC++; reiniciarBola(); }
            if (bolaX > canvas.width) { puntosJugador++; reiniciarBola(); }

            marcador.innerText = `${puntosJugador} - ${puntosPC}`;

            ctx.fillStyle = "black"; ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "white"; ctx.setLineDash([5, 15]);
            ctx.beginPath(); ctx.moveTo(200, 0); ctx.lineTo(200, 400); ctx.strokeStyle = "#334155"; ctx.stroke();
            ctx.fillRect(0, jugadorY, anchoPaleta, altoPaleta);
            ctx.fillStyle = "var(--neon-rosa)"; ctx.fillRect(canvas.width - anchoPaleta, pcY, anchoPaleta, altoPaleta);
            ctx.fillStyle = "var(--neon-azul)"; ctx.beginPath(); ctx.arc(bolaX, bolaY, radioBola, 0, Math.PI * 2); ctx.fill();
        }

        function reiniciarBola() { bolaX = 200; bolaY = 200; bolaDX = -bolaDX; }

        // ==========================================
        //  3. JUEGO DE DISPAROS (NUEVO)
        // ==========================================
        function iniciarDisparos() {
            naveX = 185;
            disparos = [];
            enemigos = [];
            puntosDisparos = 0;
            frecuenciaEnemigos = 40; // Cada cuántos cuadros sale un meteorito
            contadorMarcos = 0;
            marcador.innerText = "PUNTOS: " + puntosDisparos;
            bucleJuego = setInterval(jugarDisparos, 1000 / 60);
        }

        function jugarDisparos() {
            contadorMarcos++;
            ctx.fillStyle = "black"; ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Generar meteoritos enemigos
            if (contadorMarcos % frecuenciaEnemigos === 0) {
                let tamEnemigo = Math.random() * 20 + 15;
                enemigos.push({
                    x: Math.random() * (canvas.width - tamEnemigo),
                    y: -tamEnemigo,
                    w: tamEnemigo,
                    h: tamEnemigo,
                    v: Math.random() * 2 + 2
                });
            }

            // Mover y dibujar disparos (láseres)
            ctx.fillStyle = "var(--neon-azul)";
            for (let i = disparos.length - 1; i >= 0; i--) {
                disparos[i].y -= 6;
                ctx.fillRect(disparos[i].x, disparos[i].y, 4, 12);
                if (disparos[i].y < 0) disparos.splice(i, 1);
            }

            // Mover y dibujar enemigos (meteoritos)
            for (let i = enemigos.length - 1; i >= 0; i--) {
                enemigos[i].y += enemigos[i].v;
                
                // Dibujar meteorito (un cuadrado naranja/rojo brillante)
                ctx.fillStyle = "var(--neon-rosa)";
                ctx.fillRect(enemigos[i].x, enemigos[i].y, enemigos[i].w, enemigos[i].h);

                // Choque de enemigo con la Base/Nave (Game Over)
                if (enemigos[i].y + enemigos[i].h >= canvas.height - altoNave - 10 &&
                    enemigos[i].x + enemigos[i].w >= naveX && enemigos[i].x <= naveX + anchoNave) {
                    clearInterval(bucleJuego); bucleJuego = null;
                    alert("¡Tu nave fue destruida! Puntuación: " + puntosDisparos);
                    iniciarDisparos();
                    return;
                }

                // Si pasa de largo la pantalla
                if (enemigos[i].y > canvas.height) {
                    enemigos.splice(i, 1);
                    continue;
                }

                // Choque de láser con enemigo
                for (let j = disparos.length - 1; j >= 0; j--) {
                    if (disparos[j].x >= enemigos[i].x && disparos[j].x <= enemigos[i].x + enemigos[i].w &&
                        disparos[j].y >= enemigos[i].y && disparos[j].y <= enemigos[i].y + enemigos[i].h) {
                        
                        enemigos.splice(i, 1);
                        disparos.splice(j, 1);
                        puntosDisparos += 10;
                        marcador.innerText = "PUNTOS: " + puntosDisparos;
                        
                        // Subir dificultad gradualmente
                        if(puntosDisparos % 100 === 0 && frecuenciaEnemigos > 15) {
                            frecuenciaEnemigos -= 4;
                        }
                        break;
                    }
                }
            }

            // Dibujar Nave Jugador (Triángulo futurista)
            ctx.fillStyle = "var(--neon-amarillo)";
            ctx.beginPath();
            ctx.moveTo(naveX + anchoNave / 2, canvas.height - 30); // Punta
            ctx.lineTo(naveX, canvas.height - 10);                // Esquina izquierda
            ctx.lineTo(naveX + anchoNave, canvas.height - 10);     // Esquina derecha
            ctx.closePath();
            ctx.fill();
        }

        // ==========================================
        //  CONTROLES GLOBALES
        // ==========================================
        window.addEventListener("keydown", e => {
            if (juegoActual === 'snake') {
                if (e.key === "ArrowUp" && dy === 0) { dx = 0; dy = -tamCuadro; }
                if (e.key === "ArrowDown" && dy === 0) { dx = 0; dy = tamCuadro; }
                if (e.key === "ArrowLeft" && dx === 0) { dx = -tamCuadro; dy = 0; }
                if (e.key === "ArrowRight" && dx === 0) { dx = tamCuadro; dy = 0; }
            } else if (juegoActual === 'pong') {
                if (e.key === "ArrowUp" && jugadorY > 0) jugadorY -= 25;
                if (e.key === "ArrowDown" && jugadorY < canvas.height - altoPaleta) jugadorY += 25;
            } else if (juegoActual === 'disparos') {
                if (e.key === "ArrowLeft" && naveX > 0) naveX -= 20;
                if (e.key === "ArrowRight" && naveX < canvas.width - anchoNave) naveX += 20;
                if (e.key === " " || e.code === "Space") { // Barra espaciadora
                    disparos.push({ x: naveX + anchoNave / 2 - 2, y: canvas.height - 35 });
                    e.preventDefault(); // Evita que la página salte hacia abajo al pulsar espacio
                }
            }
        });
    </script>
</body>
</html>
