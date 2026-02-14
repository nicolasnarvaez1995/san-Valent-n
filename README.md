<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flor de los Mensajes · San Valentín</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        body {
            background: #120b1f;
            overflow: hidden;
            font-family: 'Segoe UI', 'Brush Script MT', cursive, sans-serif;
        }

        #mensaje-inicial {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 30% 40%, #2d1b3a, #0a0518);
            color: white;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 100;
            cursor: pointer;
            text-align: center;
            transition: opacity 0.8s ease;
            border: 3px solid #ff99cc;
            box-shadow: inset 0 0 100px #ff1493;
        }

        #mensaje-inicial h1 {
            font-size: clamp(3rem, 12vw, 5.5rem);
            background: linear-gradient(135deg, #ffe6f0, #ffb6c1, #ff69b4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: latido 2s infinite;
            text-shadow: 0 0 40px #ff1493;
        }

        @keyframes latido {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.08); }
        }

        #contenedor-principal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 50;
            opacity: 0;
            transition: opacity 1.2s ease;
            pointer-events: none;
        }

        #contenedor-principal.visible {
            opacity: 1;
            pointer-events: auto;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
            background: radial-gradient(ellipse at center, #1f1335, #0c0717);
        }

        /* Mensajes flotantes que salen de cada pétalo */
        .mensaje-petalo {
            position: absolute;
            background: rgba(255, 240, 250, 0.98);
            padding: 1rem 2rem;
            border-radius: 60px 60px 60px 10px;
            box-shadow: 0 0 50px #ff69b4, 0 15px 25px rgba(0,0,0,0.5);
            z-index: 200;
            text-align: center;
            font-weight: bold;
            border: 3px solid #ffb6c1;
            backdrop-filter: blur(8px);
            animation: aparecer 0.5s cubic-bezier(0.34, 1.56, 0.64, 1), flotar-msg 3s infinite alternate;
            transform-origin: left;
            max-width: min(280px, 70vw);
            pointer-events: none;
            white-space: nowrap;
        }

        @keyframes aparecer {
            0% { transform: scale(0) rotate(-10deg); opacity: 0; }
            100% { transform: scale(1) rotate(0deg); opacity: 1; }
        }

        @keyframes flotar-msg {
            from { transform: translateY(0px) rotate(-2deg); }
            to { transform: translateY(-20px) rotate(2deg); }
        }

        .mensaje-petalo span {
            font-size: clamp(1.2rem, 4vw, 1.8rem);
            background: linear-gradient(135deg, #d4145a, #a83279);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-family: 'Brush Script MT', cursive, sans-serif;
            font-weight: bold;
            letter-spacing: 1px;
        }

        .contador-destacado {
            position: absolute;
            top: 20px;
            left: 20px;
            background: rgba(255, 105, 180, 0.3);
            backdrop-filter: blur(8px);
            padding: 10px 25px;
            border-radius: 50px;
            border: 2px solid #ffb6c1;
            color: white;
            font-size: 1.5rem;
            font-weight: bold;
            z-index: 70;
            box-shadow: 0 0 30px #ff1493;
        }

        .instruccion-flotante {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            color: white;
            font-size: 1.3rem;
            background: rgba(180, 60, 120, 0.5);
            padding: 10px 30px;
            border-radius: 60px;
            border: 2px dashed #ffb6c1;
            backdrop-filter: blur(5px);
            animation: rebote 2s infinite;
            z-index: 70;
            white-space: nowrap;
        }

        @keyframes rebote {
            0%, 100% { transform: translateX(-50%) translateY(0); }
            50% { transform: translateX(-50%) translateY(-12px); }
        }

        #mensaje-final {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0);
            background: radial-gradient(circle at 30% 30%, #fff9f0, #ffe4ec);
            padding: 2.5rem 4rem;
            border-radius: 80px 20px 80px 20px;
            box-shadow: 0 0 100px #ff69b4, 0 20px 50px black;
            z-index: 300;
            text-align: center;
            transition: transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
            border: 5px solid #ff99cc;
            max-width: 85%;
        }

        #mensaje-final.mostrar {
            transform: translate(-50%, -50%) scale(1);
        }

        #mensaje-final h2 {
            font-size: clamp(2.5rem, 7vw, 4rem);
            color: #b3285a;
            text-shadow: 3px 3px 0 #ffb6c1;
        }

        #mensaje-final p {
            font-size: clamp(1.5rem, 5vw, 2.5rem);
            background: linear-gradient(135deg, #ff4d6d, #c9184a);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div id="mensaje-inicial">
        <h1>🌹 San Valentín 🌹</h1>
        <p style="font-size: 2rem; margin-top: 20px; color: #ffb6c1;">✨ descubre los mensajes ✨</p>
    </div>

    <div id="contenedor-principal">
        <div class="contador-destacado" id="contador-msj">💌 0/8 mensajes</div>
        <div class="instruccion-flotante">🌸 presiona cada pétalo 🌸</div>
        
        <!-- Contenedor para los mensajes dinámicos -->
        <div id="mensajes-container" style="position: absolute; top:0; left:0; width:100%; height:100%; pointer-events: none; z-index:150;"></div>
        
        <div id="mensaje-final">
            <h2>🌸 ¡Gracias! 🌸</h2>
            <p>Eres la razón de mi sonrisa</p>
            <p style="font-size: 1.2rem; margin-top: 20px;">❤️ Feliz San Valentín ❤️</p>
        </div>
        
        <canvas id="canvas-flor"></canvas>
    </div>

    <script>
        (function() {
            // --- Elementos DOM ---
            const mensajeInicial = document.getElementById('mensaje-inicial');
            const contenedorPrincipal = document.getElementById('contenedor-principal');
            const canvas = document.getElementById('canvas-flor');
            const ctx = canvas.getContext('2d');
            const mensajesContainer = document.getElementById('mensajes-container');
            const mensajeFinal = document.getElementById('mensaje-final');
            const contadorMsj = document.getElementById('contador-msj');

            // --- Variables globales ---
            let width, height;
            let centroFlor = { x: 0, y: 0 };
            let petalos = [];
            let centro = null;
            let petalosPresionados = 0;
            let animacionActiva = false;
            let mensajesActivos = []; // para rastrear mensajes mostrados

            // --- Configuración de la flor ---
            const NUM_PETALOS = 8;
            const RADIO_FLOR = 200;
            const RADIO_CENTRO = 60;

            // --- Mensajes románticos para cada pétalo ---
            const mensajesRomanticos = [
                "💕 Eres mi sueño hecho realidad",
                "🌹 Tu sonrisa ilumina mis días",
                "💖 Contigo todo es mejor",
                "🌸 Eres poesía hecha persona",
                "✨ Mi persona favorita",
                "💞 Cada momento a tu lado es mágico",
                "🌺 Eres la flor más bella",
                "💓 Te elijo hoy y siempre"
            ];

            // --- Inicio ---
            mensajeInicial.addEventListener('click', () => {
                mensajeInicial.style.opacity = '0';
                setTimeout(() => {
                    mensajeInicial.style.display = 'none';
                    contenedorPrincipal.classList.add('visible');
                    iniciarFlor();
                }, 800);
            });

            function iniciarFlor() {
                if (!width || !height) {
                    width = window.innerWidth;
                    height = window.innerHeight;
                    canvas.width = width;
                    canvas.height = height;
                }
                
                centroFlor.x = width / 2;
                centroFlor.y = height / 2 - 40; 
                
                crearPetalos();
                animacionActiva = true;
                animate();
                
                canvas.addEventListener('mousedown', handleClick);
                canvas.addEventListener('touchstart', handleTouch, { passive: false });
            }

            function crearPetalos() {
                petalos = [];
                petalosPresionados = 0;
                contadorMsj.textContent = `💌 0/${NUM_PETALOS} mensajes`;
                
                for (let i = 0; i < NUM_PETALOS; i++) {
                    let angulo = (i / NUM_PETALOS) * Math.PI * 2;
                    let distancia = RADIO_FLOR;
                    
                    let x = centroFlor.x + Math.cos(angulo) * distancia;
                    let y = centroFlor.y + Math.sin(angulo) * distancia;
                    
                    petalos.push({
                        id: i,
                        angulo: angulo,
                        distancia: distancia,
                        x: x,
                        y: y,
                        targetX: x,
                        targetY: y,
                        originalX: x,
                        originalY: y,
                        size: 70,
                        presionado: false,
                        alpha: 1,
                        velocidad: { x: 0, y: 0 },
                        rotacion: 0,
                        mensajeMostrado: false
                    });
                }
                
                centro = {
                    x: centroFlor.x,
                    y: centroFlor.y,
                    size: RADIO_CENTRO,
                    alpha: 1,
                    brillante: false
                };
            }

            function handleClick(e) {
                const rect = canvas.getBoundingClientRect();
                const scaleX = canvas.width / rect.width;
                const scaleY = canvas.height / rect.height;
                
                let mouseX = (e.clientX - rect.left) * scaleX;
                let mouseY = (e.clientY - rect.top) * scaleY;
                
                procesarInteraccion(mouseX, mouseY);
            }

            function handleTouch(e) {
                e.preventDefault();
                if (e.touches.length > 0) {
                    const rect = canvas.getBoundingClientRect();
                    const scaleX = canvas.width / rect.width;
                    const scaleY = canvas.height / rect.height;
                    
                    let touchX = (e.touches[0].clientX - rect.left) * scaleX;
                    let touchY = (e.touches[0].clientY - rect.top) * scaleY;
                    
                    procesarInteraccion(touchX, touchY);
                }
            }

            function procesarInteraccion(x, y) {
                for (let petalo of petalos) {
                    if (!petalo.presionado) {
                        let dx = x - petalo.x;
                        let dy = y - petalo.y;
                        let dist = Math.sqrt(dx*dx + dy*dy);
                        
                        if (dist < petalo.size) {
                            presionarPetalo(petalo);
                            break;
                        }
                    }
                }
            }

            function presionarPetalo(petalo) {
                if (petalo.presionado) return;
                
                petalo.presionado = true;
                petalosPresionados++;
                contadorMsj.textContent = `💌 ${petalosPresionados}/${NUM_PETALOS} mensajes`;
                
                // Animar pétalo hacia afuera
                petalo.targetX = petalo.originalX + Math.cos(petalo.angulo) * 180;
                petalo.targetY = petalo.originalY + Math.sin(petalo.angulo) * 180;
                
                // Mostrar mensaje flotante SOLO si no se ha mostrado antes
                if (!petalo.mensajeMostrado) {
                    petalo.mensajeMostrado = true;
                    mostrarMensajePetalo(petalo);
                }
                
                // Verificar si es el último pétalo
                if (petalosPresionados === NUM_PETALOS) {
                    setTimeout(() => {
                        mensajeFinal.classList.add('mostrar');
                        centro.brillante = true;
                    }, 700);
                }
            }

            function mostrarMensajePetalo(petalo) {
                // Crear elemento de mensaje flotante
                const msgDiv = document.createElement('div');
                msgDiv.className = 'mensaje-petalo';
                
                // Seleccionar mensaje según el ID del pétalo
                const mensaje = mensajesRomanticos[petalo.id % mensajesRomanticos.length];
                msgDiv.innerHTML = `<span>${mensaje}</span>`;
                
                // Posicionar cerca del pétalo (coordenadas relativas a la ventana)
                const rect = canvas.getBoundingClientRect();
                const scaleX = rect.width / canvas.width;
                const scaleY = rect.height / canvas.height;
                
                // Calcular posición en coordenadas de viewport
                let posX = petalo.x * scaleX + rect.left;
                let posY = petalo.y * scaleY + rect.top;
                
                // Ajustar para que no se salga de la pantalla
                posX = Math.min(Math.max(posX, 50), window.innerWidth - 250);
                posY = Math.min(Math.max(posY, 60), window.innerHeight - 150);
                
                msgDiv.style.left = posX + 'px';
                msgDiv.style.top = posY + 'px';
                
                // Añadir al contenedor
                mensajesContainer.appendChild(msgDiv);
                
                // Animación de fade out y remover después de 4 segundos
                setTimeout(() => {
                    msgDiv.style.transition = 'opacity 0.8s ease, transform 0.8s ease';
                    msgDiv.style.opacity = '0';
                    msgDiv.style.transform = 'scale(0.8) translateY(-30px)';
                    setTimeout(() => {
                        if (msgDiv.parentNode) msgDiv.remove();
                    }, 800);
                }, 3500);
            }

            function animate() {
                if (!animacionActiva) return;
                
                ctx.clearRect(0, 0, width, height);
                
                // Fondo estrellado
                dibujarEstrellas();
                
                // Actualizar y dibujar pétalos
                for (let petalo of petalos) {
                    if (petalo.presionado) {
                        let dx = petalo.targetX - petalo.x;
                        let dy = petalo.targetY - petalo.y;
                        
                        petalo.velocidad.x += dx * 0.03;
                        petalo.velocidad.y += dy * 0.03;
                        petalo.velocidad.x *= 0.92;
                        petalo.velocidad.y *= 0.92;
                        
                        petalo.x += petalo.velocidad.x;
                        petalo.y += petalo.velocidad.y;
                        petalo.rotacion += 0.02;
                    } else {
                        // Flotación suave para pétalos no presionados
                        petalo.x = petalo.originalX + Math.sin(Date.now() * 0.002 + petalo.id) * 10;
                        petalo.y = petalo.originalY + Math.cos(Date.now() * 0.0018 + petalo.id) * 10;
                        petalo.rotacion = Math.sin(Date.now() * 0.001 + petalo.id) * 0.15;
                    }
                    
                    // Dibujar pétalo
                    ctx.save();
                    ctx.translate(petalo.x, petalo.y);
                    ctx.rotate(petalo.rotacion);
                    
                    // Sombra
                    ctx.shadowColor = '#ff69b4';
                    ctx.shadowBlur = petalo.presionado ? 35 : 25;
                    ctx.shadowOffsetX = 3;
                    ctx.shadowOffsetY = 3;
                    
                    // Forma de pétalo (gota/corazón)
                    ctx.beginPath();
                    ctx.ellipse(0, -8, petalo.size/2.3, petalo.size/1.6, 0, 0, Math.PI*2);
                    
                    // Color degradado
                    const grad = ctx.createRadialGradient(-15, -15, 5, 0, 0, petalo.size);
                    grad.addColorStop(0, petalo.presionado ? '#ffb6c1' : '#ff69b4');
                    grad.addColorStop(1, petalo.presionado ? '#ff9eb5' : '#d42d7a');
                    
                    ctx.fillStyle = grad;
                    ctx.fill();
                    ctx.strokeStyle = '#fff0f5';
                    ctx.lineWidth = 3;
                    ctx.stroke();
                    
                    // Brillo
                    ctx.beginPath();
                    ctx.arc(-12, -15, 8, 0, Math.PI*2);
                    ctx.fillStyle = 'rgba(255, 255, 255, 0.35)';
                    ctx.fill();
                    
                    ctx.restore();
                }
                
                // Dibujar centro de la flor
                ctx.save();
                ctx.translate(centro.x, centro.y);
                
                ctx.shadowColor = centro.brillante ? '#ff1493' : '#ff69b4';
                ctx.shadowBlur = centro.brillante ? 60 : 30;
                
                // Centro
                ctx.beginPath();
                ctx.arc(0, 0, RADIO_CENTRO, 0, Math.PI*2);
                
                const gradCentro = ctx.createRadialGradient(-20, -20, 10, 0, 0, RADIO_CENTRO);
                gradCentro.addColorStop(0, '#ffdb7e');
                gradCentro.addColorStop(0.8, '#ffb347');
                ctx.fillStyle = gradCentro;
                ctx.fill();
                
                // Detalles
                if (centro.brillante) {
                    ctx.fillStyle = '#4a0e2e';
                    ctx.beginPath();
                    ctx.arc(-15, -15, 6, 0, Math.PI*2);
                    ctx.arc(15, -15, 6, 0, Math.PI*2);
                    ctx.fill();
                    
                    ctx.beginPath();
                    ctx.arc(0, 15, 12, 0.1, Math.PI - 0.1);
                    ctx.lineWidth = 5;
                    ctx.strokeStyle = '#4a0e2e';
                    ctx.stroke();
                }
                
                ctx.restore();
                
                // Líneas de conexión tenues
                ctx.save();
                ctx.strokeStyle = 'rgba(255, 182, 193, 0.2)';
                ctx.lineWidth = 2;
                ctx.shadowBlur = 15;
                ctx.shadowColor = '#ff69b4';
                
                for (let petalo of petalos) {
                    if (!petalo.presionado) {
                        ctx.beginPath();
                        ctx.moveTo(centro.x, centro.y);
                        ctx.lineTo(petalo.x, petalo.y);
                        ctx.stroke();
                    }
                }
                ctx.restore();
                
                requestAnimationFrame(animate);
            }

            function dibujarEstrellas() {
                for (let i = 0; i < 60; i++) {
                    let x = (i * 23) % width;
                    let y = (i * 17) % height;
                    let size = Math.sin(Date.now() * 0.001 + i) * 1.5 + 2;
                    
                    ctx.beginPath();
                    ctx.arc(x, y, size, 0, Math.PI*2);
                    ctx.fillStyle = `rgba(255, 240, 255, ${Math.sin(Date.now()*0.002 + i)*0.3 + 0.5})`;
                    ctx.fill();
                }
            }

            // Redimensionamiento
            window.addEventListener('resize', () => {
                width = window.innerWidth;
                height = window.innerHeight;
                canvas.width = width;
                canvas.height = height;
                
                if (contenedorPrincipal.classList.contains('visible')) {
                    centroFlor.x = width / 2;
                    centroFlor.y = height / 2 - 40;
                    crearPetalos();
                }
            });

            // Inicializar dimensiones
            width = window.innerWidth;
            height = window.innerHeight;
            canvas.width = width;
            canvas.height = height;
        })();
    </script>
</body>
</html>
