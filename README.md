[nuestra_historia_nixon_justhin.html](https://github.com/user-attachments/files/36782723/nuestra_historia_nixon_justhin.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nuestra Historia - Nixon & Justhin</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond, Playfair Display & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Inter:wght@300;400;500&family=Playfair+Display:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- QRCode.js CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#faf7f2',
                        paper: '#ffffff',
                        ink: '#2d2624',
                        muted: '#7a6f6b',
                        wine: '#723d46',
                        gold: '#b89b72',
                        sand: '#ebe4da'
                    },
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', '"Playfair Display"', 'serif'],
                        display: ['"Playfair Display"', 'serif'],
                        sans: ['"Inter"', 'sans-serif']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #faf7f2;
            color: #2d2624;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }

        /* Sutil textura de papel */
        .paper-texture {
            background-image: radial-gradient(rgba(114, 61, 70, 0.03) 1px, transparent 0);
            background-size: 24px 24px;
        }

        /* Tarjeta estilo Polaroid */
        .polaroid-card {
            background: #ffffff;
            padding: 12px 12px 24px 12px;
            box-shadow: 0 12px 30px -10px rgba(45, 38, 36, 0.12), 0 4px 10px -4px rgba(45, 38, 36, 0.06);
            transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.4s ease;
        }

        .polaroid-card:hover {
            transform: translateY(-4px) rotate(0deg) !important;
            box-shadow: 0 20px 40px -12px rgba(45, 38, 36, 0.18);
        }

        /* Animación de aparición al hacer scroll */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: opacity 0.8s ease-out, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Indicador visual en modo edición */
        body.edit-mode .editable-field {
            outline: 1.5px dashed #b89b72;
            outline-offset: 4px;
            border-radius: 6px;
            cursor: text;
            background-color: rgba(184, 155, 114, 0.06);
        }

        /* Barra de progreso personalizada para el reproductor */
        input[type="range"].audio-progress {
            -webkit-appearance: none;
            appearance: none;
            background: transparent;
            cursor: pointer;
        }
        input[type="range"].audio-progress::-webkit-slider-runnable-track {
            height: 4px;
            border-radius: 999px;
            background: #ebe4da;
        }
        input[type="range"].audio-progress::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            margin-top: -4px;
            background-color: #723d46;
            height: 12px;
            width: 12px;
            border-radius: 50%;
            box-shadow: 0 1px 4px rgba(0,0,0,0.2);
        }

        /* Ocultar barra de scroll en modales si es necesario */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="paper-texture min-h-screen antialiased selection:bg-wine/20 selection:text-wine">

    <!-- Barra superior flotante minimalista -->
    <nav class="sticky top-0 z-40 backdrop-blur-md bg-cream/85 border-b border-sand/60">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 h-14 flex items-center justify-between">
            <span class="font-serif italic text-lg text-wine tracking-wide">N & J</span>
            <div class="flex items-center gap-2">
                <button id="toggleEditBtn" onclick="toggleEditMode()" class="flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium tracking-wide border border-gold/50 text-ink hover:bg-gold/10 transition-colors">
                    <i data-lucide="pen-line" class="w-3.5 h-3.5 text-wine"></i>
                    <span id="editBtnLabel">Personalizar</span>
                </button>
                <button onclick="openShareModal()" class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-full text-xs font-medium tracking-wide bg-wine text-cream hover:bg-wine/90 shadow-sm transition-colors">
                    <i data-lucide="qr-code" class="w-3.5 h-3.5"></i>
                    <span>Compartir</span>
                </button>
            </div>
        </div>
    </nav>

    <!-- Banner de ayuda cuando el modo edición está activo -->
    <div id="editBanner" class="hidden bg-wine/10 border-b border-wine/20 text-wine text-xs text-center py-2 px-4">
        <span class="font-medium">Modo edición activo:</span> Haz clic en los textos, fechas o fotos para personalizarlos. Los cambios se guardan en tu navegador.
        <button onclick="openSettingsModal()" class="underline font-semibold ml-2 hover:text-ink">Cambiar fecha de inicio</button>
    </div>

    <!-- Contenedor principal -->
    <main class="max-w-2xl mx-auto px-5 sm:px-8 pt-10 pb-24">

        <!-- 1. Encabezado romántico -->
        <header class="text-center mb-12 reveal visible">
            <p class="text-[11px] uppercase tracking-[0.28em] text-gold font-medium mb-3">Nuestra Historia</p>
            <h1 id="coupleTitle" class="editable-field font-serif text-4xl sm:text-5xl md:text-6xl font-medium text-ink tracking-tight mb-4">
                Nixon &amp; Justhin
            </h1>
            <p id="coupleSubtitle" class="editable-field font-serif italic text-lg sm:text-xl text-muted max-w-md mx-auto leading-relaxed">
                Esta página guarda todos nuestros recuerdos.
            </p>
            <div class="w-16 h-px bg-gold/60 mx-auto mt-7"></div>
        </header>

        <!-- 2. Contador en tiempo real -->
        <section class="bg-paper/90 rounded-2xl border border-sand p-7 sm:p-10 text-center shadow-[0_10px_40px_-15px_rgba(45,38,36,0.08)] mb-12 reveal visible">
            <p class="font-serif italic text-lg sm:text-xl text-muted mb-2">Juntos desde hace</p>
            
            <!-- Años, meses y días -->
            <div id="counterMain" class="font-serif italic text-3xl sm:text-4xl md:text-5xl font-medium text-ink tracking-tight leading-snug mb-3">
                Calculando...
            </div>
            
            <!-- Horas, minutos y segundos -->
            <div class="inline-flex items-center gap-2 bg-cream px-4 py-1.5 rounded-full border border-sand/80">
                <span class="w-1.5 h-1.5 rounded-full bg-wine animate-pulse"></span>
                <span id="counterTime" class="font-mono text-sm sm:text-base tracking-wider text-wine font-medium">
                    00h 00m 00s
                </span>
            </div>

            <p id="startDateDisplay" class="text-[11px] uppercase tracking-[0.2em] text-muted/80 mt-5">
                Desde el 22 de agosto de 2019
            </p>
            <button onclick="openSettingsModal()" class="edit-only hidden mt-3 text-xs text-wine underline underline-offset-4">
                Editar fecha exacta
            </button>
        </section>

        <!-- 3. Reproductor de música ("Nuestra canción") -->
        <section class="mb-16 reveal">
            <div class="bg-paper rounded-2xl border border-sand p-4 sm:p-5 shadow-[0_8px_30px_-12px_rgba(45,38,36,0.08)] flex flex-col sm:flex-row items-center gap-4">
                <!-- Disco / Icono -->
                <div id="vinylDisc" class="w-14 h-14 rounded-full bg-gradient-to-tr from-wine to-ink flex items-center justify-center shrink-0 shadow-md transition-transform duration-700">
                    <div class="w-4 h-4 rounded-full bg-cream border-2 border-gold/80"></div>
                </div>

                <!-- Información y controles -->
                <div class="flex-1 w-full min-w-0">
                    <div class="flex items-center justify-between gap-2 mb-1">
                        <div class="truncate">
                            <p class="text-[10px] uppercase tracking-[0.2em] text-gold font-medium">Nuestra canción</p>
                            <h3 id="songTitle" class="editable-field font-serif text-lg text-ink truncate">Sube tu canción favorita (.mp3)</h3>
                        </div>
                        <button id="playPauseBtn" onclick="toggleAudio()" class="w-10 h-10 rounded-full bg-wine text-cream flex items-center justify-center shrink-0 hover:bg-wine/90 transition-transform active:scale-95 shadow-sm" aria-label="Reproducir o pausar">
                            <i data-lucide="play" id="playIcon" class="w-4 h-4 ml-0.5"></i>
                        </button>
                    </div>

                    <!-- Barra de progreso -->
                    <div class="flex items-center gap-2 mt-2">
                        <span id="currentTime" class="text-[10px] font-mono text-muted w-8">0:00</span>
                        <input type="range" id="audioProgress" value="0" min="0" max="100" class="audio-progress flex-1 w-full">
                        <span id="totalDuration" class="text-[10px] font-mono text-muted w-8 text-right">0:00</span>
                    </div>

                    <!-- Botón para cargar MP3 local -->
                    <div class="mt-2 flex items-center justify-between">
                        <label class="inline-flex items-center gap-1.5 text-[11px] text-wine hover:text-ink cursor-pointer transition-colors">
                            <i data-lucide="upload" class="w-3 h-3"></i>
                            <span>Cargar audio MP3 desde mi dispositivo</span>
                            <input type="file" id="audioUpload" accept="audio/*" class="hidden" onchange="handleAudioUpload(event)">
                        </label>
                    </div>
                </div>
            </div>
            <audio id="bgAudio" preload="metadata"></audio>
        </section>

        <!-- 4. Galería de recuerdos (estilo Polaroid) -->
        <section class="mb-20">
            <div class="flex items-end justify-between mb-8 reveal">
                <div>
                    <p class="text-[11px] uppercase tracking-[0.25em] text-gold font-medium mb-1">Álbum</p>
                    <h2 class="font-serif text-3xl text-ink">Nuestros Recuerdos</h2>
                </div>
                <label class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-paper border border-sand text-xs font-medium text-ink hover:border-gold cursor-pointer shadow-sm transition-colors">
                    <i data-lucide="image-plus" class="w-3.5 h-3.5 text-wine"></i>
                    <span>Agregar foto</span>
                    <input type="file" accept="image/*" class="hidden" onchange="addNewPhoto(event)">
                </label>
            </div>

            <!-- Grid / Feed de Polaroids -->
            <div id="galleryContainer" class="flex flex-col gap-10 sm:gap-12 items-center">
                <!-- Se llena dinámicamente con JS -->
            </div>
        </section>

        <!-- 5. Carta especial / Línea de tiempo -->
        <section class="mb-16 reveal">
            <div class="bg-paper rounded-2xl border border-sand p-8 sm:p-12 shadow-[0_12px_40px_-18px_rgba(45,38,36,0.1)] relative overflow-hidden">
                <!-- Decoración sutil -->
                <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-transparent via-gold/60 to-transparent"></div>
                
                <div class="text-center mb-6">
                    <i data-lucide="heart" class="w-5 h-5 text-wine/80 mx-auto mb-3 fill-wine/15"></i>
                    <p class="text-[11px] uppercase tracking-[0.25em] text-gold font-medium">Para ti</p>
                    <h2 id="letterHeading" class="editable-field font-serif italic text-3xl text-ink mt-1">Querido Justhin,</h2>
                </div>

                <div id="letterBody" class="editable-field font-serif text-lg sm:text-xl text-ink/90 leading-relaxed space-y-4 text-justify sm:text-left">
                    <p>Desde aquel 22 de agosto de 2019, cada día a tu lado ha sido una nueva página llena de risas, aprendizajes y momentos que guardo en lo más profundo de mi corazón.</p>
                    <p>Gracias por ser mi compañero, mi apoyo incondicional y el motivo de mis mejores sonrisas. Que el reloj siga corriendo a nuestro favor y nos regale toda una vida juntos.</p>
                </div>

                <div class="mt-8 text-right">
                    <p class="font-serif italic text-xl text-wine">— Con todo mi amor, <span id="letterSignature" class="editable-field">Nixon</span></p>
                </div>
            </div>
        </section>

        <!-- 6. Llamado a la acción final: Compartir / QR -->
        <section class="text-center reveal">
            <div class="w-12 h-px bg-gold/60 mx-auto mb-8"></div>
            <p class="font-serif italic text-xl text-muted mb-5">Guarda este enlace y compártelo con quien amas</p>
            <button onclick="openShareModal()" class="inline-flex items-center gap-2.5 px-7 py-3.5 rounded-full bg-wine text-cream font-medium text-sm tracking-wide shadow-md hover:bg-wine/90 transition-all active:scale-95">
                <i data-lucide="share-2" class="w-4 h-4"></i>
                <span>Compartir por WhatsApp y ver QR</span>
            </button>
        </section>

    </main>

    <!-- Footer minimalista -->
    <footer class="text-center pb-10 px-4 text-xs text-muted/70">
        <p class="font-serif italic text-sm">Hecho con amor para Nixon &amp; Justhin</p>
    </footer>

    <!-- Modal: Compartir por WhatsApp y Código QR -->
    <div id="shareModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/50 backdrop-blur-sm p-4">
        <div class="bg-cream rounded-2xl border border-sand max-w-sm w-full p-6 sm:p-8 shadow-2xl relative text-center">
            <button onclick="closeShareModal()" class="absolute top-4 right-4 p-1.5 rounded-full text-muted hover:bg-sand/60 transition-colors" aria-label="Cerrar">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <p class="text-[10px] uppercase tracking-[0.25em] text-gold font-medium mb-1">Nuestra Historia</p>
            <h3 class="font-serif text-2xl text-ink mb-2">Código QR &amp; Enlace</h3>
            <p class="text-xs text-muted mb-6">Escanea este código con la cámara del celular o envíalo directamente por WhatsApp.</p>

            <!-- Contenedor QR -->
            <div class="bg-paper p-4 rounded-xl border border-sand inline-block shadow-sm mb-6">
                <div id="qrcode" class="flex items-center justify-center"></div>
            </div>

            <!-- Botón WhatsApp -->
            <div class="flex flex-col gap-2.5">
                <a id="whatsappShareBtn" href="#" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-full bg-[#25D366] text-white text-sm font-medium hover:brightness-95 transition-all shadow-sm">
                    <i data-lucide="message-circle" class="w-4 h-4"></i>
                    <span>Enviar por WhatsApp</span>
                </a>
                <button onclick="copyPageLink()" class="w-full inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-full bg-paper border border-sand text-ink text-xs font-medium hover:border-gold transition-colors">
                    <i data-lucide="copy" class="w-3.5 h-3.5 text-wine"></i>
                    <span id="copyBtnText">Copiar enlace</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Modal: Configuración de fecha de inicio -->
    <div id="settingsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/50 backdrop-blur-sm p-4">
        <div class="bg-cream rounded-2xl border border-sand max-w-sm w-full p-6 sm:p-7 shadow-2xl relative">
            <button onclick="closeSettingsModal()" class="absolute top-4 right-4 p-1.5 rounded-full text-muted hover:bg-sand/60 transition-colors" aria-label="Cerrar">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <h3 class="font-serif text-2xl text-ink mb-1">Fecha de inicio</h3>
            <p class="text-xs text-muted mb-5">El contador en vivo calculará el tiempo exacto desde esta fecha.</p>

            <div class="space-y-4">
                <div>
                    <label for="startDateInput" class="block text-xs font-medium text-ink mb-1.5">Fecha especial</label>
                    <input type="date" id="startDateInput" class="w-full rounded-xl border border-sand bg-paper px-3.5 py-2.5 text-sm text-ink focus:outline-none focus:border-wine">
                </div>
                <div>
                    <label for="startTimeInput" class="block text-xs font-medium text-ink mb-1.5">Hora (opcional)</label>
                    <input type="time" id="startTimeInput" value="00:00" class="w-full rounded-xl border border-sand bg-paper px-3.5 py-2.5 text-sm text-ink focus:outline-none focus:border-wine">
                </div>
                <button onclick="saveStartDate()" class="w-full py-2.5 rounded-full bg-wine text-cream text-sm font-medium hover:bg-wine/90 transition-colors">
                    Guardar y actualizar contador
                </button>
            </div>
        </div>
    </div>

    <!-- Toast de notificación -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden bg-ink text-cream text-xs px-4 py-2.5 rounded-full shadow-lg">
        Mensaje
    </div>

    <!-- Script principal -->
    <script>
        // Estado inicial y datos por defecto
        const STORAGE_KEY = 'nixon_justhin_memories_v1';
        let isEditMode = false;
        let qrInstance = null;

        const defaultPhotos = [
            {
                id: 'p1',
                url: 'https://placehold.co/600x700/efe7dc/723d46?text=Nuestra+primera+foto',
                caption: 'Donde comenzó nuestra historia favorita.',
                date: '22 de agosto de 2019',
                rotation: '-1.5deg'
            },
            {
                id: 'p2',
                url: 'https://placehold.co/600x700/e9e0d5/723d46?text=Un+viaje+inolvidable',
                caption: 'Cada aventura contigo se siente como en casa.',
                date: '14 de febrero de 2022',
                rotation: '1.5deg'
            },
            {
                id: 'p3',
                url: 'https://placehold.co/600x700/f3ece3/723d46?text=Por+muchos+a%C3%B1os+m%C3%A1s',
                caption: 'Seguimos sumando recuerdos y sonrisas juntos.',
                date: 'Actualidad',
                rotation: '-1deg'
            }
        ];

        let state = {
            startDate: '2019-08-22T00:00:00',
            title: 'Nixon & Justhin',
            subtitle: 'Esta página guarda todos nuestros recuerdos.',
            songTitle: 'Sube tu canción favorita (.mp3)',
            letterHeading: 'Querido Justhin,',
            letterBody: '<p>Desde aquel 22 de agosto de 2019, cada día a tu lado ha sido una nueva página llena de risas, aprendizajes y momentos que guardo en lo más profundo de mi corazón.</p><p>Gracias por ser mi compañero, mi apoyo incondicional y el motivo de mis mejores sonrisas. Que el reloj siga corriendo a nuestro favor y nos regale toda una vida juntos.</p>',
            letterSignature: 'Nixon',
            photos: defaultPhotos
        };

        // Cargar datos guardados en localStorage
        function loadState() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    state = { ...state, ...parsed };
                }
            } catch (e) {
                console.warn('No se pudo cargar el estado guardado:', e);
            }
        }

        // Guardar datos en localStorage
        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                showToast('La imagen es muy grande para guardarse localmente, pero se verá en esta sesión.');
            }
        }

        // Mostrar toast discreto (sin alert)
        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        // Actualizar textos desde el estado
        function applyTextState() {
            document.getElementById('coupleTitle').innerHTML = state.title;
            document.getElementById('coupleSubtitle').innerHTML = state.subtitle;
            document.getElementById('songTitle').textContent = state.songTitle;
            document.getElementById('letterHeading').innerHTML = state.letterHeading;
            document.getElementById('letterBody').innerHTML = state.letterBody;
            document.getElementById('letterSignature').innerHTML = state.letterSignature;
            updateStartDateLabel();
        }

        function updateStartDateLabel() {
            const d = new Date(state.startDate);
            const opciones = { day: 'numeric', month: 'long', year: 'numeric' };
            document.getElementById('startDateDisplay').textContent = `Desde el ${d.toLocaleDateString('es-ES', opciones)}`;
        }

        // Cálculo exacto del contador en tiempo real
        function updateCounter() {
            const start = new Date(state.startDate);
            const now = new Date();

            if (now < start) {
                document.getElementById('counterMain').textContent = 'Pronto comenzará nuestra historia';
                document.getElementById('counterTime').textContent = '00h 00m 00s';
                return;
            }

            let years = now.getFullYear() - start.getFullYear();
            let months = now.getMonth() - start.getMonth();
            let days = now.getDate() - start.getDate();

            if (days < 0) {
                months -= 1;
                const prevMonth = new Date(now.getFullYear(), now.getMonth(), 0);
                days += prevMonth.getDate();
            }

            if (months < 0) {
                years -= 1;
                months += 12;
            }

            const yText = years === 1 ? '1 año' : `${years} años`;
            const mText = months === 1 ? '1 mes' : `${months} meses`;
            const dText = days === 1 ? '1 día' : `${days} días`;

            document.getElementById('counterMain').textContent = `${yText}, ${mText} y ${dText}`;

            // Horas, minutos y segundos transcurridos desde la misma hora del día
            const diffMs = now - start;
            const totalSeconds = Math.floor(diffMs / 1000);
            const hours = Math.floor((totalSeconds % (3600 * 24)) / 3600);
            const minutes = Math.floor((totalSeconds % 3600) / 60);
            const seconds = totalSeconds % 60;

            const pad = (n) => String(n).padStart(2, '0');
            document.getElementById('counterTime').textContent = `${pad(hours)}h ${pad(minutes)}m ${pad(seconds)}s`;
        }

        // Renderizar galería estilo Polaroid
        function renderGallery() {
            const container = document.getElementById('galleryContainer');
            container.innerHTML = '';

            state.photos.forEach((photo, index) => {
                const card = document.createElement('article');
                card.className = 'polaroid-card w-full max-w-sm rounded-sm reveal visible relative';
                card.style.transform = `rotate(${photo.rotation || '0deg'})`;

                card.innerHTML = `
                    <div class="relative overflow-hidden bg-sand/40 aspect-[4/5] mb-4 group">
                        <img src="${photo.url}" alt="${photo.caption}" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/600x700/efe7dc/723d46?text=Recuerdo'">
                        
                        <!-- Overlay para reemplazar foto -->
                        <label class="absolute inset-0 bg-ink/40 opacity-0 group-hover:opacity-100 flex flex-col items-center justify-center text-cream cursor-pointer transition-opacity">
                            <i data-lucide="camera" class="w-6 h-6 mb-1.5"></i>
                            <span class="text-xs font-medium">Cambiar foto</span>
                            <input type="file" accept="image/*" class="hidden" onchange="replacePhoto(event, ${index})">
                        </label>
                    </div>
                    <div class="text-center px-2">
                        <p class="editable-field font-serif italic text-xl text-ink mb-1" data-photo-field="caption" data-index="${index}">${photo.caption}</p>
                        <p class="editable-field text-[11px] uppercase tracking-[0.2em] text-muted" data-photo-field="date" data-index="${index}">${photo.date}</p>
                    </div>
                    ${state.photos.length > 1 ? `
                        <button onclick="deletePhoto(${index})" class="edit-only ${isEditMode ? '' : 'hidden'} absolute -top-2.5 -right-2.5 w-7 h-7 rounded-full bg-wine text-cream shadow-md flex items-center justify-center hover:scale-105 transition-transform" title="Eliminar foto">
                            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        </button>
                    ` : ''}
                `;

                container.appendChild(card);
            });

            if (isEditMode) {
                enableContentEditable(true);
            }
            lucide.createIcons();
        }

        // Reemplazar imagen de una tarjeta Polaroid
        function replacePhoto(event, index) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                state.photos[index].url = e.target.result;
                saveState();
                renderGallery();
                showToast('Foto actualizada');
            };
            reader.readAsDataURL(file);
        }

        // Agregar nueva foto al álbum
        function addNewPhoto(event) {
            const file = event.target.files[0];
            if (!file) return;

            const rotations = ['-1.8deg', '1.4deg', '-1deg', '1.8deg'];
            const randomRot = rotations[Math.floor(Math.random() * rotations.length)];

            const reader = new FileReader();
            reader.onload = function(e) {
                state.photos.push({
                    id: 'p_' + Date.now(),
                    url: e.target.result,
                    caption: 'Nuevo recuerdo especial.',
                    date: new Date().toLocaleDateString('es-ES', { day: 'numeric', month: 'long', year: 'numeric' }),
                    rotation: randomRot
                });
                saveState();
                renderGallery();
                showToast('Foto agregada al álbum');
            };
            reader.readAsDataURL(file);
        }

        function deletePhoto(index) {
            state.photos.splice(index, 1);
            saveState();
            renderGallery();
            showToast('Recuerdo eliminado');
        }

        // Modo edición / Personalizar
        function toggleEditMode() {
            isEditMode = !isEditMode;
            document.body.classList.toggle('edit-mode', isEditMode);
            document.getElementById('editBanner').classList.toggle('hidden', !isEditMode);
            document.getElementById('editBtnLabel').textContent = isEditMode ? 'Listo' : 'Personalizar';

            document.querySelectorAll('.edit-only').forEach(el => {
                el.classList.toggle('hidden', !isEditMode);
            });

            enableContentEditable(isEditMode);

            if (!isEditMode) {
                persistEditableFields();
                showToast('Cambios guardados');
            }
        }

        function enableContentEditable(enabled) {
            document.querySelectorAll('.editable-field').forEach(el => {
                el.setAttribute('contenteditable', enabled ? 'true' : 'false');
            });
        }

        function persistEditableFields() {
            state.title = document.getElementById('coupleTitle').innerHTML;
            state.subtitle = document.getElementById('coupleSubtitle').innerHTML;
            state.songTitle = document.getElementById('songTitle').textContent.trim();
            state.letterHeading = document.getElementById('letterHeading').innerHTML;
            state.letterBody = document.getElementById('letterBody').innerHTML;
            state.letterSignature = document.getElementById('letterSignature').innerHTML;

            document.querySelectorAll('[data-photo-field]').forEach(el => {
                const idx = parseInt(el.getAttribute('data-index'), 10);
                const field = el.getAttribute('data-photo-field');
                if (state.photos[idx]) {
                    state.photos[idx][field] = el.textContent.trim();
                }
            });

            saveState();
        }

        // Modal de fecha de inicio
        function openSettingsModal() {
            const modal = document.getElementById('settingsModal');
            const dt = new Date(state.startDate);
            document.getElementById('startDateInput').value = state.startDate.slice(0, 10);
            document.getElementById('startTimeInput').value = state.startDate.slice(11, 16) || '00:00';
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeSettingsModal() {
            const modal = document.getElementById('settingsModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function saveStartDate() {
            const dateVal = document.getElementById('startDateInput').value;
            const timeVal = document.getElementById('startTimeInput').value || '00:00';
            if (!dateVal) return;

            state.startDate = `${dateVal}T${timeVal}:00`;
            saveState();
            updateStartDateLabel();
            updateCounter();
            closeSettingsModal();
            showToast('Fecha actualizada');
        }

        // Reproductor de audio local
        const bgAudio = document.getElementById('bgAudio');
        const playIcon = document.getElementById('playIcon');
        const vinylDisc = document.getElementById('vinylDisc');
        const audioProgress = document.getElementById('audioProgress');
        let discAngle = 0;
        let spinInterval = null;

        function handleAudioUpload(event) {
            const file = event.target.files[0];
            if (!file) return;

            const objectUrl = URL.createObjectURL(file);
            bgAudio.src = objectUrl;
            const cleanName = file.name.replace(/\.[^/.]+$/, "");
            state.songTitle = cleanName;
            document.getElementById('songTitle').textContent = cleanName;
            saveState();

            bgAudio.play().then(() => {
                updatePlayState(true);
            }).catch(() => {});
            showToast('Canción cargada y lista');
        }

        function toggleAudio() {
            if (!bgAudio.src) {
                document.getElementById('audioUpload').click();
                return;
            }
            if (bgAudio.paused) {
                bgAudio.play();
                updatePlayState(true);
            } else {
                bgAudio.pause();
                updatePlayState(false);
            }
        }

        function updatePlayState(isPlaying) {
            playIcon.setAttribute('data-lucide', isPlaying ? 'pause' : 'play');
            lucide.createIcons();
            if (isPlaying) {
                if (!spinInterval) {
                    spinInterval = setInterval(() => {
                        discAngle += 3;
                        vinylDisc.style.transform = `rotate(${discAngle}deg)`;
                    }, 50);
                }
            } else {
                clearInterval(spinInterval);
                spinInterval = null;
            }
        }

        function formatSec(sec) {
            if (!sec || isNaN(sec)) return '0:00';
            const m = Math.floor(sec / 60);
            const s = Math.floor(sec % 60);
            return `${m}:${String(s).padStart(2, '0')}`;
        }

        bgAudio.addEventListener('timeupdate', () => {
            if (bgAudio.duration) {
                audioProgress.value = (bgAudio.currentTime / bgAudio.duration) * 100;
                document.getElementById('currentTime').textContent = formatSec(bgAudio.currentTime);
                document.getElementById('totalDuration').textContent = formatSec(bgAudio.duration);
            }
        });

        audioProgress.addEventListener('input', () => {
            if (bgAudio.duration) {
                bgAudio.currentTime = (audioProgress.value / 100) * bgAudio.duration;
            }
        });

        bgAudio.addEventListener('ended', () => updatePlayState(false));

        // Modal Compartir / QR y WhatsApp
        function openShareModal() {
            const modal = document.getElementById('shareModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');

            const currentUrl = window.location.href;
            const qrContainer = document.getElementById('qrcode');
            qrContainer.innerHTML = '';

            try {
                qrInstance = new QRCode(qrContainer, {
                    text: currentUrl,
                    width: 180,
                    height: 180,
                    colorDark: '#2d2624',
                    colorLight: '#ffffff',
                    correctLevel: QRCode.CorrectLevel.H
                });
            } catch (e) {
                qrContainer.innerHTML = `<img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=${encodeURIComponent(currentUrl)}" alt="Código QR" class="w-44 h-44">`;
            }

            const msg = encodeURIComponent(`Mira nuestra historia y el tiempo que llevamos juntos: ${currentUrl}`);
            document.getElementById('whatsappShareBtn').href = `https://wa.me/?text=${msg}`;
        }

        function closeShareModal() {
            const modal = document.getElementById('shareModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function copyPageLink() {
            const tempInput = document.createElement('input');
            tempInput.value = window.location.href;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            document.getElementById('copyBtnText').textContent = '¡Enlace copiado!';
            setTimeout(() => {
                document.getElementById('copyBtnText').textContent = 'Copiar enlace';
            }, 2500);
        }

        // Animación suave de aparición al hacer scroll
        function initScrollReveal() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                    }
                });
            }, { threshold: 0.12 });

            document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
        }

        // Inicialización
        window.addEventListener('DOMContentLoaded', () => {
            loadState();
            applyTextState();
            renderGallery();
            updateCounter();
            setInterval(updateCounter, 1000);
            initScrollReveal();
            lucide.createIcons();
        });
    </script>
</body>
</html>
