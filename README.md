<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kembara Ke Masjid: Misi KBAT Tahun 4 (Azan & Iqamat)</title>
    <!-- Muat turun Tailwind CSS untuk reka bentuk responsif -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Muat turun fon mesra pelajar (Fredoka & Nunito) daripada Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        /* Tetapan Fon Utama */
        body {
            font-family: 'Nunito', sans-serif;
            background: linear-gradient(135deg, #e0f2fe 0%, #fef3c7 50%, #dcfce7 100%);
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }

        h1, h2, h3, .font-display {
            font-family: 'Fredoka', sans-serif;
        }

        /* Animasi Khas Permainan */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }

        @keyframes walkBounce {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            25% { transform: translateY(-8px) rotate(-4deg); }
            75% { transform: translateY(-8px) rotate(4deg); }
        }

        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.5); }
            50% { box-shadow: 0 0 0 12px rgba(16, 185, 129, 0); }
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-6px); }
            40%, 80% { transform: translateX(6px); }
        }

        @keyframes popIn {
            0% { transform: scale(0.85); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        .animate-float {
            animation: floatSlow 3.5s ease-in-out infinite;
        }

        .animate-walk {
            animation: walkBounce 0.55s ease-in-out infinite;
        }

        .animate-pulse-glow {
            animation: pulseGlow 2s infinite;
        }

        .animate-shake {
            animation: shake 0.4s ease-in-out;
        }

        .animate-pop {
            animation: popIn 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        /* Gaya Butang 3D Mesra Kanak-Kanak */
        .btn-3d {
            transition: all 0.15s ease;
            border-bottom-width: 4px;
        }
        .btn-3d:active:not(:disabled) {
            transform: translateY(3px);
            border-bottom-width: 1px;
        }

        /* Corak Latar Islamik Halus */
        .islamic-pattern {
            background-image: radial-gradient(#059669 1px, transparent 1px), radial-gradient(#d97706 1px, transparent 1px);
            background-size: 32px 32px;
            background-position: 0 0, 16px 16px;
        }

        /* Bar Skrol Kemas */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.4);
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb {
            background: #10b981;
            border-radius: 10px;
        }
    </style>
</head>
<body class="text-slate-800 flex flex-col justify-between">

    <!-- Notifikasi Toast (Pengganti alert()) -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Modal Pengesahan Padam Slot (Pengganti confirm()) -->
    <div id="confirm-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border-4 border-amber-300 animate-pop text-center">
            <div class="w-16 h-16 bg-rose-100 text-rose-600 rounded-full flex items-center justify-center mx-auto mb-3 text-3xl">
                ⚠️
            </div>
            <h3 class="text-xl font-bold text-slate-800 mb-2">Padam Rekod Pelajar?</h3>
            <p id="confirm-modal-text" class="text-slate-600 text-sm mb-6">Adakah anda pasti mahu memadam data pelajar ini? Tindakan ini tidak boleh dikembalikan.</p>
            <div class="flex gap-3 justify-center">
                <button onclick="closeConfirmModal()" class="btn-3d flex-1 py-2.5 px-4 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold border-slate-300">
                    Batal
                </button>
                <button id="confirm-delete-btn" class="btn-3d flex-1 py-2.5 px-4 rounded-2xl bg-rose-500 hover:bg-rose-600 text-white font-bold border-rose-700">
                    Ya, Padam
                </button>
            </div>
        </div>
    </div>

    <!-- Pengepala (Header) Utama -->
    <header class="w-full bg-white/85 backdrop-blur-md border-b-2 border-emerald-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
            <!-- Logo & Tajuk -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="returnToHome()">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center text-white shadow-md border-2 border-emerald-300">
                    <!-- Ikon Masjid SVG -->
                    <svg class="w-7 h-7" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 2C11.4 2 11 2.4 11 3V4.1C8.2 4.6 6 7 6 10V11H4V21H9V16C9 14.3 10.3 13 12 13C13.7 13 15 14.3 15 16V21H20V11H18V10C18 7 15.8 4.6 13 4.1V3C13 2.4 12.6 2 12 2M2 9V21H3V9H2M21 9V21H22V9H21Z"/>
                    </svg>
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-bold text-emerald-800 leading-tight">Kembara Ke Masjid</h1>
                    <p class="text-xs font-semibold text-amber-600">Misi KBAT Tahun 4 • Azan & Iqamat</p>
                </div>
            </div>

            <!-- Kawalan Audio & Mod Guru -->
            <div class="flex items-center gap-2">
                <div id="active-student-badge" class="hidden md:flex items-center gap-2 bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-2xl">
                    <span id="header-avatar" class="text-lg">👦🏻</span>
                    <span id="header-name" class="text-xs font-bold text-emerald-900">Pelajar</span>
                </div>

                <button onclick="openTeacherLoginOrPortal()" title="Portal Semakan Guru" class="btn-3d py-2 px-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white border-indigo-800 text-xs sm:text-sm font-bold flex items-center gap-1.5 shadow-sm">
                    <span>👩🏻‍🏫</span>
                    <span>Mod Guru</span>
                </button>

                <button id="btn-toggle-music" onclick="toggleBackgroundMusic()" title="Muzik Latar" class="btn-3d p-2.5 rounded-2xl bg-amber-100 hover:bg-amber-200 text-amber-800 border-amber-300 text-sm font-bold flex items-center gap-1">
                    <span id="music-icon">🎵</span>
                    <span class="hidden lg:inline text-xs" id="music-label">Muzik: Mati</span>
                </button>

                <button id="btn-toggle-sfx" onclick="toggleSfx()" title="Kesan Bunyi" class="btn-3d p-2.5 rounded-2xl bg-sky-100 hover:bg-sky-200 text-sky-800 border-sky-300 text-sm font-bold flex items-center gap-1">
                    <span id="sfx-icon">🔊</span>
                    <span class="hidden lg:inline text-xs" id="sfx-label">Bunyi: Hidup</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Kandungan Utama Aplikasi -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 py-6">

        <!-- ========================================== -->
        <!-- SKRIN 1: LAMAN UTAMA, PROFIL & LEADERBOARD -->
        <!-- ========================================== -->
        <section id="screen-home" class="space-y-6 animate-pop">
            
            <!-- Banner Pengenalan -->
            <div class="relative overflow-hidden rounded-3xl bg-gradient-to-r from-emerald-600 via-teal-600 to-emerald-700 text-white p-6 sm:p-8 shadow-xl border-4 border-emerald-300">
                <div class="islamic-pattern absolute inset-0 opacity-15 pointer-events-none"></div>
                <div class="relative z-10 flex flex-col md:flex-row items-center justify-between gap-6">
                    <div class="space-y-3 text-center md:text-left max-w-xl">
                        <span class="inline-block bg-amber-400 text-amber-950 text-xs font-extrabold px-3 py-1 rounded-full uppercase tracking-wider shadow-sm">
                            ✨ Pendidikan Islam Tahun 4 (KBAT)
                        </span>
                        <h2 class="text-2xl sm:text-4xl font-bold leading-tight">
                            Peranan Azan dan Iqamat dalam Susunan Ibadah
                        </h2>
                        <p class="text-emerald-100 text-sm sm:text-base">
                            Selesaikan <strong>5 Soalan Objektif KBAT</strong> (Langkah 1–5) dan <strong>5 Soalan Subjektif KBAT</strong> (Langkah 6–10) untuk tiba di masjid! Jawapan bertulis kamu akan disemak oleh guru.
                        </p>
                    </div>
                    <!-- Ilustrasi Masjid & Bintang -->
                    <div class="flex-shrink-0 animate-float">
                        <div class="w-32 h-32 sm:w-36 sm:h-36 rounded-3xl bg-white/15 backdrop-blur-sm border-2 border-white/30 flex flex-col items-center justify-center p-3 shadow-inner">
                            <span class="text-6xl sm:text-7xl drop-shadow-md">🕌</span>
                            <span class="mt-1 text-xs font-bold bg-amber-400/90 text-amber-950 px-2.5 py-0.5 rounded-full">5 Obj + 5 Subj</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Grid 2 Kolum: Pilihan Slot 5 Pelajar & Papan Pendahulu -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                
                <!-- Kolum Kiri (7 bahagian): Pengurusan 5 Slot Pelajar -->
                <div class="lg:col-span-7 bg-white/90 backdrop-blur-md rounded-3xl p-5 sm:p-6 shadow-lg border-2 border-emerald-200 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <div>
                                <h3 class="text-xl font-bold text-emerald-900 flex items-center gap-2">
                                    <span>🎒</span> Pilih Slot Pelajar (Maksimum 5)
                                </h3>
                                <p class="text-xs text-slate-500">Pilih profil sedia ada atau daftar pelajar baharu pada slot kosong.</p>
                            </div>
                            <span id="slot-counter-badge" class="bg-emerald-100 text-emerald-800 text-xs font-extrabold px-3 py-1 rounded-full">
                                0 / 5 Slot Digunakan
                            </span>
                        </div>

                        <!-- Senarai 5 Slot Pelajar -->
                        <div id="student-slots-list" class="space-y-3 mb-5">
                            <!-- Dijana secara dinamik oleh JavaScript -->
                        </div>
                    </div>

                    <!-- Borang Pendaftaran / Kemaskini Pelajar -->
                    <div id="registration-panel" class="hidden bg-amber-50/90 border-2 border-amber-300 rounded-2xl p-4 mb-4 animate-pop">
                        <div class="flex items-center justify-between mb-2">
                            <h4 id="reg-panel-title" class="font-bold text-amber-900 text-sm">Daftar Pelajar Baharu (Slot 1)</h4>
                            <button onclick="closeRegistrationPanel()" class="text-xs font-bold text-slate-500 hover:text-slate-800">✕ Tutup</button>
                        </div>
                        <div class="space-y-3">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Nama Penuh / Nama Panggilan Pelajar:</label>
                                <input type="text" id="input-student-name" maxlength="25" placeholder="Contoh: Muhammad Rayyan (4 Bestari)" class="w-full px-3.5 py-2 rounded-xl border-2 border-amber-300 focus:border-emerald-500 focus:outline-none bg-white font-bold text-slate-800 text-sm">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Pilih Avatar Islamik:</label>
                                <div id="avatar-selector" class="grid grid-cols-6 gap-2">
                                    <!-- Pilihan avatar -->
                                </div>
                            </div>
                            <button onclick="saveStudentProfile()" class="btn-3d w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-bold border-emerald-700 text-sm">
                                ✅ Simpan Profil Pelajar
                            </button>
                        </div>
                    </div>

                    <!-- Butang Mula Bermain & Butang Akses Guru -->
                    <div class="pt-2 border-t border-slate-100 space-y-2.5">
                        <button id="btn-start-game" onclick="startGame()" disabled class="btn-3d w-full py-4 px-6 rounded-2xl bg-slate-300 text-slate-500 border-slate-400 font-display text-lg sm:text-xl font-bold flex items-center justify-center gap-3 cursor-not-allowed">
                            <span>🚀</span>
                            <span id="start-btn-text">Sila Pilih Slot Pelajar Dahulu</span>
                        </button>
                        <button onclick="openTeacherLoginOrPortal()" class="btn-3d w-full py-2.5 px-4 rounded-2xl bg-indigo-50 hover:bg-indigo-100 text-indigo-800 border-indigo-200 font-bold text-xs sm:text-sm flex items-center justify-center gap-2">
                            <span>👩🏻‍🏫</span>
                            <span>Akses Portal Guru (Semak Jawapan Subjektif & Beri Markah)</span>
                        </button>
                    </div>
                </div>

                <!-- Kolum Kanan (5 bahagian): Papan Pendahulu (Leaderboard) -->
                <div class="lg:col-span-5 bg-white/90 backdrop-blur-md rounded-3xl p-5 sm:p-6 shadow-lg border-2 border-amber-200 flex flex-col">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <h3 class="text-xl font-bold text-amber-900 flex items-center gap-2">
                                <span>🏆</span> Papan Pendahulu
                            </h3>
                            <p class="text-xs text-slate-500">Gabungan markah Objektif + Semakan Guru</p>
                        </div>
                        <span class="text-2xl">⭐</span>
                    </div>

                    <div id="leaderboard-list" class="space-y-2.5 flex-grow">
                        <!-- Dijana secara dinamik -->
                    </div>

                    <!-- Panduan Ringkas Misi KBAT -->
                    <div class="mt-5 bg-sky-50 border border-sky-200 rounded-2xl p-3.5 text-xs text-sky-900 space-y-1">
                        <p class="font-extrabold flex items-center gap-1.5"><span>💡</span> Struktur Misi KBAT:</p>
                        <p>• <strong>Langkah 1–5:</strong> 5 Soalan Objektif KBAT (Markah Automatik).</p>
                        <p>• <strong>Langkah 6–10:</strong> 5 Soalan Subjektif KBAT (Disemak oleh Guru).</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- SKRIN 2: ARENA PERMAINAN INTERAKTIF        -->
        <!-- ========================================== -->
        <section id="screen-game" class="hidden space-y-5">
            
            <!-- Bar Status Atas: Nyawa, Kombo, Masa, Skor -->
            <div class="bg-white/95 backdrop-blur-md rounded-3xl p-4 shadow-md border-2 border-emerald-200 flex flex-wrap items-center justify-between gap-3">
                <!-- Profil & Nyawa -->
                <div class="flex items-center gap-3">
                    <div id="game-avatar" class="w-11 h-11 rounded-2xl bg-emerald-100 border-2 border-emerald-300 flex items-center justify-center text-2xl shadow-sm">
                        👦🏻
                    </div>
                    <div>
                        <p id="game-player-name" class="font-bold text-slate-800 text-sm leading-tight">Nama Pelajar</p>
                        <div class="flex items-center gap-2 mt-0.5">
                            <div id="game-hearts" class="flex items-center gap-0.5 text-sm" title="Nyawa Baki (Bahagian Objektif)">
                                <span>❤️</span><span>❤️</span><span>❤️</span>
                            </div>
                            <span id="stage-type-pill" class="text-[10px] font-extrabold bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded-full">
                                Bahagian A: Objektif
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Penunjuk Kombo -->
                <div id="combo-badge" class="hidden px-3.5 py-1.5 rounded-2xl bg-gradient-to-r from-amber-400 to-orange-500 text-white font-display font-bold text-sm shadow-sm animate-bounce">
                    🔥 KOMBO x2!
                </div>

                <!-- Pemasa & Skor -->
                <div class="flex items-center gap-3 sm:gap-4">
                    <div class="bg-sky-50 border border-sky-200 px-3.5 py-1.5 rounded-2xl text-center">
                        <span class="block text-[10px] font-bold text-sky-600 uppercase">Masa</span>
                        <span id="game-timer" class="font-display font-bold text-sky-900 text-base">00:00</span>
                    </div>
                    <div class="bg-emerald-50 border border-emerald-200 px-4 py-1.5 rounded-2xl text-center">
                        <span class="block text-[10px] font-bold text-emerald-600 uppercase">Skor Objektif</span>
                        <span id="game-score" class="font-display font-bold text-emerald-800 text-lg">0</span>
                    </div>
                </div>
            </div>

            <!-- Kanvas Visual Perjalanan Watak Ke Masjid (10 Langkah) -->
            <div class="relative rounded-3xl overflow-hidden shadow-lg border-4 border-white bg-gradient-to-b from-sky-300 via-sky-100 to-emerald-200 p-4 sm:p-5">
                <!-- Elemen Langit (Matahari & Awan) -->
                <div class="flex justify-between items-start pointer-events-none mb-2">
                    <div class="flex items-center gap-2">
                        <span class="text-3xl animate-float">☀️</span>
                        <span class="text-2xl opacity-80">☁️</span>
                    </div>
                    <span id="stage-indicator-pill" class="bg-white/90 text-emerald-900 font-extrabold text-xs px-3 py-1 rounded-full shadow-sm">
                        Langkah 1 / 10
                    </span>
                    <span class="text-2xl opacity-80">☁️</span>
                </div>

                <!-- Laluan Perjalanan (Track) -->
                <div class="relative h-24 sm:h-28 flex items-end pt-6 pb-2 px-2 sm:px-6">
                    <!-- Garisan Laluan Batu-bata -->
                    <div class="absolute bottom-3 left-4 right-14 sm:right-16 h-3 bg-amber-200 border-2 border-amber-400 rounded-full"></div>
                    
                    <!-- Penanda 10 Langkah (1-5 Hijau Objektif, 6-10 Ungu Subjektif) -->
                    <div id="step-markers" class="absolute bottom-3 left-4 right-16 sm:right-20 flex justify-between items-center">
                        <!-- Dijana oleh JS -->
                    </div>

                    <!-- Watak Murid Bergerak -->
                    <div id="player-character" class="absolute bottom-4 z-20 transition-all duration-700 ease-out flex flex-col items-center" style="left: 2%;">
                        <div class="bg-white/90 text-[10px] font-extrabold text-emerald-800 px-2 py-0.5 rounded-full shadow mb-0.5 whitespace-nowrap">
                            Saya
                        </div>
                        <div id="character-sprite" class="text-3xl sm:text-4xl animate-walk drop-shadow-md">
                            👦🏻
                        </div>
                    </div>

                    <!-- Destinasi: Masjid Indah di Hujung Kanan -->
                    <div class="absolute right-2 sm:right-4 bottom-2 z-10 flex flex-col items-center">
                        <span id="mosque-star" class="text-xs font-bold text-amber-600 animate-bounce">✨</span>
                        <span class="text-5xl sm:text-6xl drop-shadow-md">🕌</span>
                    </div>
                </div>
            </div>

            <!-- Kad Soalan & Pilihan Jawapan / Ruangan Subjektif -->
            <div id="question-card" class="bg-white/95 backdrop-blur-md rounded-3xl p-5 sm:p-7 shadow-xl border-2 border-emerald-200 animate-pop">
                <div class="flex flex-wrap items-center gap-2 mb-3">
                    <span id="question-number-badge" class="bg-emerald-600 text-white font-display font-bold text-xs sm:text-sm px-3.5 py-1 rounded-full">
                        BAHAGIAN A • SOALAN 1
                    </span>
                    <span id="question-topic-tag" class="bg-amber-100 text-amber-800 font-bold text-xs px-3 py-1 rounded-full">
                        KBAT • Aplikasi
                    </span>
                </div>

                <!-- Teks Soalan -->
                <div id="question-text" class="text-base sm:text-xl font-bold text-slate-800 mb-6 leading-relaxed whitespace-pre-line">
                    Memuatkan soalan...
                </div>

                <!-- ZON A: Grid 4 Pilihan Jawapan (A, B, C, D) -->
                <div id="options-container" class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
                    <!-- Dijana oleh JS -->
                </div>

                <!-- ZON B: Ruangan Jawapan Subjektif KBAT -->
                <div id="subjective-container" class="hidden space-y-4">
                    <div class="bg-indigo-50/80 border-2 border-indigo-200 rounded-2xl p-4">
                        <div class="flex items-center justify-between mb-2">
                            <label for="subjective-textarea" class="text-xs sm:text-sm font-extrabold text-indigo-950 flex items-center gap-1.5">
                                <span>✍️</span> Tulis Jawapan Lengkap Kamu Di Sini:
                            </label>
                            <span id="char-counter" class="text-xs font-bold text-indigo-600">0 aksara</span>
                        </div>
                        <textarea id="subjective-textarea" rows="4" maxlength="600" placeholder="Taip jawapan KBAT kamu dengan ayat yang lengkap dan jelas untuk disemak oleh guru..." class="w-full p-3.5 rounded-xl border-2 border-indigo-300 focus:border-emerald-500 focus:outline-none bg-white text-slate-800 font-semibold text-sm sm:text-base leading-relaxed resize-y"></textarea>
                        <p class="text-[11px] text-slate-500 mt-1.5">
                            ℹ️ Soalan subjektif ini tidak mempunyai jawapan automatik dan akan disimpan terus ke dalam slot kamu untuk diperiksa oleh guru.
                        </p>
                    </div>

                    <div class="flex justify-end">
                        <button id="btn-submit-subjective" onclick="handleSubjectiveSubmission()" class="btn-3d py-3.5 px-7 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-display font-bold border-indigo-800 text-base shadow-md flex items-center gap-2">
                            <span>💾</span>
                            <span>Hantar & Simpan Jawapan</span>
                        </button>
                    </div>
                </div>

                <!-- Kotak Maklum Balas & Penerangan Segera -->
                <div id="feedback-box" class="hidden mt-6 rounded-2xl p-4 sm:p-5 border-2 animate-pop">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="flex items-start gap-3">
                            <div id="feedback-icon" class="text-3xl flex-shrink-0">🎉</div>
                            <div>
                                <h4 id="feedback-title" class="font-display font-bold text-lg">Tahniah! Jawapan Tepat!</h4>
                                <p id="feedback-explanation" class="text-sm mt-1 leading-relaxed"></p>
                            </div>
                        </div>
                        <button id="btn-next-question" onclick="nextQuestion()" class="btn-3d flex-shrink-0 py-3 px-6 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-display font-bold border-emerald-800 text-base shadow-md">
                            Seterusnya ➡️
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- SKRIN 3: KEPUTUSAN AKHIR & SEMAKAN JAWAPAN -->
        <!-- ========================================== -->
        <section id="screen-result" class="hidden space-y-6 animate-pop">
            <div class="bg-white/95 backdrop-blur-md rounded-3xl p-6 sm:p-8 shadow-xl border-4 border-amber-300 text-center relative overflow-hidden">
                <div class="islamic-pattern absolute inset-0 opacity-10 pointer-events-none"></div>
                
                <div class="relative z-10 max-w-2xl mx-auto">
                    <div id="result-trophy" class="text-6xl sm:text-7xl mb-3 animate-float">🏆</div>
                    <span id="result-badge-title" class="inline-block bg-emerald-100 text-emerald-800 font-extrabold text-xs px-4 py-1 rounded-full uppercase tracking-wider mb-2">
                        Misi Selesai!
                    </span>
                    <h2 id="result-heading" class="text-2xl sm:text-4xl font-bold text-slate-800 mb-2">
                        Syabas, Pelajar!
                    </h2>
                    <p id="result-subtitle" class="text-slate-600 text-sm sm:text-base mb-6">
                        Semua jawapan Objektif dan Subjektif KBAT telah disimpan ke dalam slot kamu!
                    </p>

                    <!-- Statistik Pencapaian 4 Kad -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-6">
                        <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-3">
                            <span class="block text-xs font-bold text-emerald-700">Skor Objektif</span>
                            <span id="res-score" class="font-display text-2xl font-bold text-emerald-900">0</span>
                        </div>
                        <div class="bg-amber-50 border-2 border-amber-200 rounded-2xl p-3">
                            <span class="block text-xs font-bold text-amber-700">Objektif Betul</span>
                            <span id="res-correct" class="font-display text-2xl font-bold text-amber-900">0 / 5</span>
                        </div>
                        <div class="bg-indigo-50 border-2 border-indigo-200 rounded-2xl p-3">
                            <span class="block text-xs font-bold text-indigo-700">Subjektif KBAT</span>
                            <span id="res-subj-status" class="font-display text-sm sm:text-base font-bold text-indigo-900 mt-1 block">Menunggu Guru</span>
                        </div>
                        <div class="bg-purple-50 border-2 border-purple-200 rounded-2xl p-3">
                            <span class="block text-xs font-bold text-purple-700">Masa Diambil</span>
                            <span id="res-time" class="font-display text-2xl font-bold text-purple-900">00:00</span>
                        </div>
                    </div>

                    <!-- Status Simpanan Rekod -->
                    <div id="save-status-banner" class="bg-emerald-100/80 border border-emerald-300 text-emerald-900 rounded-2xl p-3 mb-6 text-xs sm:text-sm font-bold flex items-center justify-center gap-2">
                        <span>💾</span>
                        <span id="save-status-text">Rekod markah dan 5 jawapan subjektif telah disimpan ke dalam slot pelajar!</span>
                    </div>

                    <!-- Butang Tindakan -->
                    <div class="flex flex-col sm:flex-row gap-3 justify-center">
                        <button onclick="openTeacherLoginOrPortal()" class="btn-3d py-3.5 px-6 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-display font-bold border-indigo-800 text-base flex items-center justify-center gap-2">
                            <span>👩🏻‍🏫</span> Semakan Guru
                        </button>
                        <button onclick="startGame()" class="btn-3d py-3.5 px-6 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-display font-bold border-emerald-700 text-base flex items-center justify-center gap-2">
                            <span>🔄</span> Main Semula
                        </button>
                        <button onclick="returnToHome()" class="btn-3d py-3.5 px-6 rounded-2xl bg-sky-500 hover:bg-sky-600 text-white font-display font-bold border-sky-700 text-base flex items-center justify-center gap-2">
                            <span>🏠</span> Papan Pendahulu & Slot
                        </button>
                    </div>
                </div>
            </div>

            <!-- Bahagian Semakan Jawapan Lengkap (5 Objektif + 5 Subjektif) -->
            <div class="bg-white/95 backdrop-blur-md rounded-3xl p-5 sm:p-6 shadow-lg border-2 border-slate-200">
                <h3 class="text-xl font-bold text-slate-800 mb-4 flex items-center gap-2">
                    <span>📋</span> Ringkasan Jawapan Pelajar (Bahagian A & B)
                </h3>
                <div id="review-list" class="space-y-3">
                    <!-- Dijana secara dinamik -->
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- SKRIN 4: PORTAL SEMAKAN & PEMARKAHAN GURU  -->
        <!-- ========================================== -->
        <section id="screen-teacher" class="hidden space-y-6 animate-pop">
            
            <!-- Pengepala Portal Guru -->
            <div class="bg-gradient-to-r from-indigo-700 via-indigo-600 to-purple-700 text-white rounded-3xl p-6 shadow-xl border-4 border-indigo-300 flex flex-col md:flex-row items-center justify-between gap-4">
                <div>
                    <span class="inline-block bg-amber-400 text-amber-950 text-xs font-extrabold px-3 py-1 rounded-full uppercase tracking-wider mb-1">
                        👩🏻‍🏫 Mod Pemeriksaan Guru
                    </span>
                    <h2 class="text-2xl sm:text-3xl font-bold">Portal Semakan & Pemarkahan KBAT</h2>
                    <p class="text-indigo-100 text-xs sm:text-sm mt-1">
                        Semak jawapan subjektif ke-5 slot pelajar, masukkan markah (0–4 markah setiap soalan), dan simpan ke dalam papan pendahulu.
                    </p>
                </div>
                <div class="flex flex-wrap gap-2">
                    <button onclick="exportTeacherReportCSV()" class="btn-3d py-2.5 px-4 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white border-emerald-700 font-bold text-xs sm:text-sm flex items-center gap-1.5">
                        <span>📥</span> Muat Turun CSV
                    </button>
                    <button onclick="returnToHome()" class="btn-3d py-2.5 px-4 rounded-2xl bg-white hover:bg-slate-100 text-indigo-900 border-indigo-200 font-bold text-xs sm:text-sm flex items-center gap-1.5">
                        <span>🏠</span> Kembali Ke Laman Utama
                    </button>
                </div>
            </div>

            <!-- Bar Tab Pemilihan 5 Slot Pelajar -->
            <div class="bg-white/95 rounded-3xl p-4 shadow-md border-2 border-indigo-200">
                <p class="text-xs font-extrabold text-slate-500 uppercase mb-2.5 px-1">Pilih Slot Pelajar Untuk Disemak:</p>
                <div id="teacher-slot-tabs" class="grid grid-cols-1 sm:grid-cols-5 gap-2.5">
                    <!-- Dijana secara dinamik -->
                </div>
            </div>

            <!-- Panel Butiran & Pemarkahan Slot Pelajar Dipilih -->
            <div id="teacher-grading-workspace" class="bg-white/95 rounded-3xl p-5 sm:p-7 shadow-xl border-2 border-indigo-200">
                <!-- Kandungan dijana secara dinamik berdasarkan tab slot dipilih -->
            </div>

        </section>

    </main>

    <!-- Pengaki (Footer) -->
    <footer class="text-center py-4 px-4 text-xs font-semibold text-slate-600">
        <p>“Solat Teratur, Hidup Lebih Bermakna” • Permainan Pendidikan Islam Tahun 4 (KBAT)</p>
    </footer>

    <!-- ========================================== -->
    <!-- LOGIK PERMAINAN & SISTEM DATA (JAVASCRIPT) -->
    <!-- ========================================== -->
    <script>
        /**
         * 1. BANK SOALAN BAHAGIAN A (5 OBJEKTIF KBAT) & BAHAGIAN B (5 SUBJEKTIF KBAT)
         */
        const OBJECTIVE_QUESTIONS = [
            {
                id: 1,
                level: "Aplikasi",
                question: "Ahmad sedang bermain bola di padang apabila dia terdengar laungan azan Asar dari surau berhampiran. Berdasarkan peranan azan dalam poster, apakah tindakan paling tepat yang patut dilakukan oleh Ahmad?",
                options: [
                    "Terus menyambung permainan kerana iqamat belum dilaungkan",
                    "Berhenti bermain, pulang untuk membersihkan diri dan mengambil wuduk bagi bersiap sedia ke surau",
                    "Berlari terus masuk ke dalam saf solat berjemaah tanpa mengambil wuduk",
                    "Menunggu sehingga imam mengangkat takbiratul ihram sebelum bergerak ke surau"
                ],
                correctIndex: 1, // B
                explanation: "Azan menyeru umat Islam supaya bersiap sedia menunaikan solat sebaik sahaja masuk waktu."
            },
            {
                id: 2,
                level: "Analisis",
                question: "Mengapakah iqamat tidak dilaungkan sejurus selepas azan selesai dilaungkan?",
                options: [
                    "Untuk memberi ruang kepada jemaah mengambil wuduk dan menyusun saf dengan teratur",
                    "Kerana azan dan iqamat mempunyai maksud serta tujuan yang sama",
                    "Supaya imam dapat menunaikan solat fardu secara bersendirian terlebih dahulu",
                    "Kerana iqamat hanya dilaungkan apabila waktu solat hampir tamat"
                ],
                correctIndex: 0, // A
                explanation: "Jeda waktu selepas azan memberi masa kepada jemaah mengambil wuduk dan menyusun saf sebelum solat bermula."
            },
            {
                id: 3,
                level: "Penilaian",
                question: "Situasi: Bilal melaungkan iqamat ketika sebahagian besar jemaah masih berada di tempat mengambil wuduk dan saf di dalam masjid masih kosong.\n\nApakah kesan utama jika tertib susunan ibadah ini tidak dipatuhi?",
                options: [
                    "Waktu solat fardu akan terbatal secara automatik",
                    "Jemaah terpaksa mengulangi semula laungan azan dari awal",
                    "Saf solat tidak tersusun rapi dan jemaah berisiko terlepas permulaan solat bersama imam",
                    "Imam tidak dibenarkan mengangkat takbiratul ihram pada hari tersebut"
                ],
                correctIndex: 2, // C
                explanation: "Tertib yang tergesa-gesa menyebabkan saf tidak tersusun dan jemaah terlepas takbiratul ihram bersama imam."
            },
            {
                id: 4,
                level: "Analisis",
                question: "Perhatikan pernyataan di bawah:\n\"Seruan X dilaungkan lebih awal sebagai panggilan, manakala Seruan Y dilaungkan sejurus sebelum solat bermula.\"\n\nBerdasarkan poster, apakah perbezaan fungsi antara Seruan X dan Seruan Y?",
                options: [
                    "Seruan X menandakan solat bermula; Seruan Y menandakan masuk waktu solat",
                    "Seruan X memberitahu masuk waktu solat; Seruan Y menandakan solat berjemaah akan dimulakan",
                    "Seruan X mengajak jemaah menyusun saf; Seruan Y mengajak jemaah mengambil wuduk",
                    "Seruan X dilaungkan oleh imam; Seruan Y dilaungkan oleh makmum"
                ],
                correctIndex: 1, // B
                explanation: "Seruan X ialah Azan (memberitahu masuk waktu solat), manakala Seruan Y ialah Iqamat (tanda solat akan dimulakan)."
            },
            {
                id: 5,
                level: "Aplikasi & Penilaian",
                question: "Ali tiba di masjid dan mendengar muazin melaungkan \"Qad Qamat as-Solah, Qad Qamat as-Solah\". Pada masa yang sama, Ali belum mengambil wuduk. Apakah tindakan bijak yang perlu dilakukan oleh Ali?",
                options: [
                    "Terus masuk menyertai saf supaya tidak ketinggalan rakaat pertama",
                    "Menunggu di pintu masjid sehingga solat berjemaah selesai",
                    "Segera ke tempat wuduk dengan tenang untuk berwuduk sebelum menyertai jemaah",
                    "Meminta muazin menangguhkan laungan iqamat sehingga dia selesai berwuduk"
                ],
                correctIndex: 2, // C
                explanation: "Wuduk ialah syarat sah solat, jadi Ali wajib berwuduk dahulu dengan tenang sebelum masuk ke dalam saf."
            }
        ];

        const SUBJECTIVE_QUESTIONS = [
            {
                id: 1,
                level: "Menganalisis",
                question: "Jelaskan perbezaan antara tujuan azan dengan tujuan iqamat berdasarkan poster tersebut.",
                rubric: "Azan bertujuan memberitahu bahawa waktu solat fardu telah masuk dan mengajak umat Islam datang bersiap sedia untuk solat, manakala iqamat bertujuan menandakan bahawa solat berjemaah akan dimulakan tidak lama lagi (sekarang)."
            },
            {
                id: 2,
                level: "Menilai",
                question: "Pada pendapat kamu, mengapakah umat Islam dituntut untuk mengikut tertib susunan ibadah bermula daripada azan, persediaan diri, iqamat, dan seterusnya solat? Berikan dua sebab.",
                rubric: "1) Memastikan jemaah berada dalam keadaan suci (berwuduk) dan tenang sebelum menghadap Allah SWT.\n2) Memastikan saf solat berada dalam keadaan lurus, rapat, dan teratur sebelum imam memulakan takbiratul ihram. (Terima mana-mana jawapan munasabah)."
            },
            {
                id: 3,
                level: "Mengaplikasi",
                question: "Hafiz dan rakan-rakannya berada di dalam surau sekolah. Selepas azan Zohor dilaungkan, mereka terus duduk berbual-bual tanpa mengambil wuduk dan meluruskan saf sehingga iqamat dilaungkan.\n\nSebagai ketua pengawas surau, bagaimanakah cara kamu menegur dan membimbing mereka mengikut susunan ibadah yang betul?",
                rubric: "Menegur mereka secara berhemah agar berhenti berbual, mengajak mereka segera mengambil wuduk (jika belum berwuduk), dan menyusun saf dengan lurus sebelum bilal melaungkan iqamat."
            },
            {
                id: 4,
                level: "Menganalisis",
                question: "Berdasarkan poster, terangkan dua perkara utama yang perlu dilakukan oleh jemaah semasa berada pada langkah kedua (selepas azan dan sebelum iqamat).",
                rubric: "1) Mengambil wuduk sekiranya belum berwuduk.\n2) Menyusun dan meluruskan saf untuk bersedia menunaikan solat."
            },
            {
                id: 5,
                level: "Mencipta / Merumus",
                question: "Poster tersebut menyatakan ungkapan \"Solat Teratur, Hidup Lebih Bermakna\". Huraikan bagaimana disiplin mematuhi tertib azan dan iqamat dalam solat dapat melatih diri kamu menjadi murid yang berdisiplin di sekolah.",
                rubric: "Mematuhi tertib azan dan iqamat melatih murid untuk menepati masa, membuat persediaan awal sebelum sesuatu tugasan bermula, serta mematuhi peraturan dan arahan guru dengan teratur di sekolah."
            }
        ];

        const TOTAL_STEPS = OBJECTIVE_QUESTIONS.length + SUBJECTIVE_QUESTIONS.length; // 10 Langkah

        /**
         * 2. KONFIGURASI AVATAR & PENYIMPANAN 5 SLOT PELAJAR
         */
        const STORAGE_KEY = 'kembara_masjid_kbat_t4_5slots_v2';
        const MAX_SLOTS = 5;
        const AVATARS = ['👦🏻', '👧🏻', '🧕🏻', '👳🏻‍♂️', '🧑🏻‍🎓', '🕌'];
        const OPTION_LETTERS = ['A', 'B', 'C', 'D'];

        // Struktur 5 slot pelajar: Array panjang 5
        let studentSlots = [null, null, null, null, null];
        let selectedSlotIndex = null;
        let editingSlotIndex = null;
        let selectedAvatar = AVATARS[0];
        let teacherActiveSlotIndex = 0;

        /**
         * 3. KEADAAN PERMAINAN (GAME STATE)
         */
        let gameState = {
            currentStepIdx: 0, // 0..4 = Objektif, 5..9 = Subjektif
            objectiveScore: 0,
            objectiveCorrectCount: 0,
            hearts: 3,
            combo: 0,
            startTime: 0,
            questionStartTime: 0,
            elapsedSeconds: 0,
            timerInterval: null,
            isAnswered: false,
            objectiveRecords: [], // Rekod 5 jawapan objektif
            subjectiveAnswers: ["", "", "", "", ""] // Rekod 5 jawapan subjektif
        };

        /**
         * 4. SISTEM AUDIO SINTESIS (WEB AUDIO API)
         */
        let audioCtx = null;
        let sfxEnabled = true;
        let bgmEnabled = false;
        let bgmInterval = null;

        function initAudioContext() {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (AudioContextClass) {
                    audioCtx = new AudioContextClass();
                }
            }
            if (audioCtx && audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
        }

        function playTone(freq, type, duration, vol = 0.15, delay = 0) {
            if (!sfxEnabled) return;
            try {
                initAudioContext();
                if (!audioCtx) return;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = type;
                osc.frequency.setValueAtTime(freq, audioCtx.currentTime + delay);

                gain.gain.setValueAtTime(vol, audioCtx.currentTime + delay);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + delay + duration);

                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(audioCtx.currentTime + delay);
                osc.stop(audioCtx.currentTime + delay + duration);
            } catch (e) {}
        }

        function playSoundClick() {
            playTone(520, 'sine', 0.08, 0.12);
        }

        function playSoundSave() {
            playTone(587.33, 'sine', 0.12, 0.15, 0);    // D5
            playTone(880.00, 'triangle', 0.22, 0.16, 0.1); // A5
        }

        function playSoundCorrect() {
            playTone(523.25, 'triangle', 0.15, 0.18, 0);     // C5
            playTone(659.25, 'triangle', 0.15, 0.18, 0.1);   // E5
            playTone(783.99, 'triangle', 0.25, 0.2, 0.2);    // G5
            playTone(1046.50, 'sine', 0.35, 0.2, 0.32);      // C6
        }

        function playSoundWrong() {
            playTone(260, 'sawtooth', 0.2, 0.12, 0);
            playTone(195, 'sawtooth', 0.35, 0.12, 0.15);
        }

        function playSoundVictory() {
            const notes = [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5];
            notes.forEach((n, idx) => {
                playTone(n, 'triangle', 0.22, 0.18, idx * 0.13);
            });
        }

        function toggleSfx() {
            sfxEnabled = !sfxEnabled;
            document.getElementById('sfx-icon').textContent = sfxEnabled ? '🔊' : '🔇';
            document.getElementById('sfx-label').textContent = sfxEnabled ? 'Bunyi: Hidup' : 'Bunyi: Mati';
            if (sfxEnabled) playSoundClick();
        }

        function toggleBackgroundMusic() {
            bgmEnabled = !bgmEnabled;
            document.getElementById('music-icon').textContent = bgmEnabled ? '🎶' : '🎵';
            document.getElementById('music-label').textContent = bgmEnabled ? 'Muzik: Hidup' : 'Muzik: Mati';
            
            if (bgmEnabled) {
                initAudioContext();
                startBgmLoop();
                showToast("Muzik latar lembut diaktifkan 🎶", "info");
            } else {
                stopBgmLoop();
            }
        }

        function startBgmLoop() {
            stopBgmLoop();
            const melody = [261.63, 293.66, 329.63, 392.00, 440.00, 392.00, 329.63, 293.66];
            let step = 0;
            bgmInterval = setInterval(() => {
                if (!bgmEnabled) return;
                try {
                    initAudioContext();
                    if (!audioCtx) return;
                    const osc = audioCtx.createOscillator();
                    const gain = audioCtx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(melody[step % melody.length], audioCtx.currentTime);
                    gain.gain.setValueAtTime(0.035, audioCtx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.0005, audioCtx.currentTime + 0.65);
                    osc.connect(gain);
                    gain.connect(audioCtx.destination);
                    osc.start();
                    osc.stop(audioCtx.currentTime + 0.7);
                    step++;
                } catch (e) {}
            }, 750);
        }

        function stopBgmLoop() {
            if (bgmInterval) {
                clearInterval(bgmInterval);
                bgmInterval = null;
            }
        }

        /**
         * 5. FUNGSI NOTIFIKASI TOAST & MODAL PENGESAHAN
         */
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = {
                success: 'bg-emerald-600 text-white border-emerald-300',
                warning: 'bg-amber-500 text-amber-950 border-amber-200',
                error: 'bg-rose-600 text-white border-rose-300',
                info: 'bg-indigo-600 text-white border-indigo-300'
            };
            toast.className = `pointer-events-auto px-4 py-3 rounded-2xl shadow-lg border-2 font-bold text-xs sm:text-sm flex items-center gap-2 animate-pop ${colors[type] || colors.info}`;
            toast.textContent = message;
            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(-10px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        let pendingDeleteSlot = null;

        function openConfirmDelete(slotIndex) {
            playSoundClick();
            const student = studentSlots[slotIndex];
            if (!student) return;
            pendingDeleteSlot = slotIndex;
            document.getElementById('confirm-modal-text').textContent = `Adakah anda pasti mahu memadam rekod dan jawapan "${student.name}" pada Slot ${slotIndex + 1}?`;
            const modal = document.getElementById('confirm-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeConfirmModal() {
            playSoundClick();
            pendingDeleteSlot = null;
            const modal = document.getElementById('confirm-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        document.getElementById('confirm-delete-btn').addEventListener('click', () => {
            if (pendingDeleteSlot !== null) {
                const deletedName = studentSlots[pendingDeleteSlot]?.name || 'Pelajar';
                studentSlots[pendingDeleteSlot] = null;
                if (selectedSlotIndex === pendingDeleteSlot) {
                    selectedSlotIndex = null;
                }
                saveSlotsToStorage();
                renderHomeUI();
                if (!document.getElementById('screen-teacher').classList.contains('hidden')) {
                    renderTeacherPortal();
                }
                showToast(`Rekod ${deletedName} telah dipadam.`, 'warning');
                closeConfirmModal();
            }
        });

        /**
         * 6. PENGURUSAN LOCALSTORAGE (5 SLOT PELAJAR)
         */
        function loadSlotsFromStorage() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (Array.isArray(parsed) && parsed.length === MAX_SLOTS) {
                        studentSlots = parsed;
                        return;
                    }
                }
            } catch (err) {
                console.error("Gagal membaca localStorage:", err);
            }
            studentSlots = [null, null, null, null, null];
        }

        function saveSlotsToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(studentSlots));
            } catch (err) {
                showToast("Amaran: Gagal menyimpan ke penyimpanan pelayar.", "error");
            }
        }

        function calculateSubjectiveTotal(marksArray) {
            if (!Array.isArray(marksArray)) return 0;
            return marksArray.reduce((sum, val) => sum + (Number(val) || 0), 0);
        }

        function calculateCombinedScore(student) {
            if (!student) return 0;
            const objScore = Number(student.objectiveScore) || 0;
            // Setiap 1 markah subjektif (maks 20) bernilai 25 mata dalam papan pendahulu (maks 500) supaya seimbang dengan objektif
            const subjBonusPoints = calculateSubjectiveTotal(student.teacherMarks) * 25;
            return objScore + subjBonusPoints;
        }

        function formatTime(totalSeconds) {
            if (totalSeconds === null || totalSeconds === undefined) return "--:--";
            const mins = Math.floor(totalSeconds / 60);
            const secs = totalSeconds % 60;
            return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
        }

        /**
         * 7. PAPARAN ANTARA MUKA LAMAN UTAMA (SLOT & LEADERBOARD)
         */
        function renderHomeUI() {
            renderStudentSlots();
            renderLeaderboard();
            updateStartButtonState();
            updateHeaderBadge();
        }

        function updateHeaderBadge() {
            const badge = document.getElementById('active-student-badge');
            if (selectedSlotIndex !== null && studentSlots[selectedSlotIndex]) {
                const st = studentSlots[selectedSlotIndex];
                document.getElementById('header-avatar').textContent = st.avatar;
                document.getElementById('header-name').textContent = st.name;
                badge.classList.remove('hidden');
                badge.classList.add('flex');
            } else {
                badge.classList.add('hidden');
                badge.classList.remove('flex');
            }
        }

        function renderStudentSlots() {
            const container = document.getElementById('student-slots-list');
            container.innerHTML = '';

            let usedCount = 0;
            studentSlots.forEach((student, index) => {
                if (student) usedCount++;
                const isSelected = selectedSlotIndex === index;

                const card = document.createElement('div');
                if (student) {
                    const subjTotal = calculateSubjectiveTotal(student.teacherMarks);
                    let statusBadge = `<span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-slate-100 text-slate-600">🌱 Belum Mula</span>`;
                    
                    if (student.hasCompleted) {
                        if (student.isTeacherGraded) {
                            statusBadge = `<span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-emerald-100 text-emerald-800">✅ Disemak Guru (${subjTotal}/20)</span>`;
                        } else {
                            statusBadge = `<span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-100 text-amber-800">⏳ Menunggu Semakan Guru</span>`;
                        }
                    }

                    card.className = `rounded-2xl p-3.5 border-2 transition-all cursor-pointer flex items-center justify-between gap-3 ${
                        isSelected 
                        ? 'bg-emerald-50 border-emerald-500 shadow-md ring-2 ring-emerald-200' 
                        : 'bg-white hover:bg-emerald-50/50 border-slate-200'
                    }`;
                    card.onclick = () => selectStudentSlot(index);

                    card.innerHTML = `
                        <div class="flex items-center gap-3 min-w-0">
                            <div class="relative flex-shrink-0">
                                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-emerald-100 to-teal-100 border-2 border-emerald-300 flex items-center justify-center text-2xl">
                                    ${student.avatar}
                                </div>
                                <span class="absolute -top-1.5 -left-1.5 w-5 h-5 rounded-full bg-emerald-700 text-white text-[10px] font-extrabold flex items-center justify-center shadow">
                                    ${index + 1}
                                </span>
                            </div>
                            <div class="truncate">
                                <div class="flex items-center gap-2">
                                    <p class="font-bold text-slate-800 text-sm sm:text-base truncate">${escapeHtml(student.name)}</p>
                                    ${isSelected ? '<span class="text-[10px] font-extrabold bg-emerald-600 text-white px-2 py-0.5 rounded-full">Dipilih</span>' : ''}
                                </div>
                                <div class="flex flex-wrap items-center gap-2 mt-1 text-xs">
                                    <span class="font-bold text-emerald-700">Objektif: ${student.objectiveCorrect || 0}/5</span>
                                    <span class="text-slate-300">•</span>
                                    ${statusBadge}
                                </div>
                            </div>
                        </div>

                        <div class="flex items-center gap-1.5 flex-shrink-0" onclick="event.stopPropagation()">
                            <button onclick="openEditSlot(${index})" title="Ubah Nama/Avatar" class="p-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-800 text-xs font-bold transition">
                                ✏️
                            </button>
                            <button onclick="openConfirmDelete(${index})" title="Padam Slot" class="p-2 rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-700 text-xs font-bold transition">
                                🗑️
                            </button>
                        </div>
                    `;
                } else {
                    // Slot Kosong
                    card.className = `rounded-2xl p-3.5 border-2 border-dashed border-slate-300 hover:border-emerald-400 bg-slate-50/70 hover:bg-emerald-50/40 transition-all cursor-pointer flex items-center justify-between`;
                    card.onclick = () => openNewRegistration(index);
                    card.innerHTML = `
                        <div class="flex items-center gap-3">
                            <div class="w-11 h-11 rounded-2xl bg-slate-200/80 text-slate-500 flex items-center justify-center font-display font-bold text-base">
                                +${index + 1}
                            </div>
                            <div>
                                <p class="font-bold text-slate-600 text-sm">Slot ${index + 1}: Kosong</p>
                                <p class="text-xs text-slate-400">Klik untuk mendaftar nama pelajar Tahun 4</p>
                            </div>
                        </div>
                        <span class="text-xs font-extrabold text-emerald-600 bg-emerald-100 px-3 py-1.5 rounded-xl">
                            + Daftar
                        </span>
                    `;
                }
                container.appendChild(card);
            });

            document.getElementById('slot-counter-badge').textContent = `${usedCount} / ${MAX_SLOTS} Slot Digunakan`;
        }

        function selectStudentSlot(index) {
            playSoundClick();
            selectedSlotIndex = index;
            closeRegistrationPanel(true);
            renderHomeUI();
        }

        function openNewRegistration(index) {
            playSoundClick();
            editingSlotIndex = index;
            selectedAvatar = AVATARS[index % AVATARS.length];
            document.getElementById('reg-panel-title').textContent = `Daftar Pelajar Baharu (Slot ${index + 1})`;
            document.getElementById('input-student-name').value = '';
            renderAvatarSelector();
            const panel = document.getElementById('registration-panel');
            panel.classList.remove('hidden');
            document.getElementById('input-student-name').focus();
        }

        function openEditSlot(index) {
            playSoundClick();
            const student = studentSlots[index];
            if (!student) return;
            editingSlotIndex = index;
            selectedAvatar = student.avatar;
            document.getElementById('reg-panel-title').textContent = `Kemaskini Profil (Slot ${index + 1})`;
            document.getElementById('input-student-name').value = student.name;
            renderAvatarSelector();
            const panel = document.getElementById('registration-panel');
            panel.classList.remove('hidden');
            document.getElementById('input-student-name').focus();
        }

        function closeRegistrationPanel(silent = false) {
            if (!silent) playSoundClick();
            editingSlotIndex = null;
            document.getElementById('registration-panel').classList.add('hidden');
        }

        function renderAvatarSelector() {
            const container = document.getElementById('avatar-selector');
            container.innerHTML = '';
            AVATARS.forEach((av) => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = av;
                btn.className = `text-2xl py-2 rounded-xl border-2 transition ${
                    selectedAvatar === av 
                    ? 'bg-emerald-100 border-emerald-500 scale-105 shadow-sm' 
                    : 'bg-white border-amber-200 hover:bg-amber-100'
                }`;
                btn.onclick = () => {
                    playSoundClick();
                    selectedAvatar = av;
                    renderAvatarSelector();
                };
                container.appendChild(btn);
            });
        }

        function saveStudentProfile() {
            playSoundClick();
            if (editingSlotIndex === null) return;
            const rawName = document.getElementById('input-student-name').value.trim();
            if (!rawName) {
                showToast("Sila masukkan nama pelajar terlebih dahulu!", "warning");
                return;
            }

            const existing = studentSlots[editingSlotIndex];
            if (existing) {
                existing.name = rawName;
                existing.avatar = selectedAvatar;
                showToast(`Profil ${rawName} berjaya dikemaskini!`, "success");
            } else {
                studentSlots[editingSlotIndex] = {
                    name: rawName,
                    avatar: selectedAvatar,
                    objectiveScore: 0,
                    objectiveCorrect: 0,
                    objectiveRecords: [],
                    subjectiveAnswers: ["", "", "", "", ""],
                    teacherMarks: [0, 0, 0, 0, 0],
                    teacherRemarks: "",
                    isTeacherGraded: false,
                    hasCompleted: false,
                    timeTaken: null,
                    lastUpdated: null
                };
                showToast(`Pelajar ${rawName} didaftarkan pada Slot ${editingSlotIndex + 1}!`, "success");
            }

            selectedSlotIndex = editingSlotIndex;
            saveSlotsToStorage();
            closeRegistrationPanel(true);
            renderHomeUI();
        }

        function updateStartButtonState() {
            const btn = document.getElementById('btn-start-game');
            const label = document.getElementById('start-btn-text');
            if (selectedSlotIndex !== null && studentSlots[selectedSlotIndex]) {
                const st = studentSlots[selectedSlotIndex];
                btn.disabled = false;
                btn.className = "btn-3d w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-600 hover:to-teal-700 text-white border-emerald-800 font-display text-lg sm:text-xl font-bold flex items-center justify-center gap-3 shadow-lg animate-pulse-glow cursor-pointer";
                label.textContent = `Mula Misi KBAT (${st.name})`;
            } else {
                btn.disabled = true;
                btn.className = "btn-3d w-full py-4 px-6 rounded-2xl bg-slate-300 text-slate-500 border-slate-400 font-display text-lg sm:text-xl font-bold flex items-center justify-center gap-3 cursor-not-allowed";
                label.textContent = "Sila Pilih Slot Pelajar Dahulu";
            }
        }

        function renderLeaderboard() {
            const container = document.getElementById('leaderboard-list');
            container.innerHTML = '';

            const activeStudents = studentSlots
                .map((st, idx) => st ? { ...st, slotNum: idx + 1, combinedScore: calculateCombinedScore(st) } : null)
                .filter(Boolean);

            if (activeStudents.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8 px-4 bg-amber-50/60 rounded-2xl border border-dashed border-amber-300">
                        <span class="text-4xl block mb-2">🕌</span>
                        <p class="font-bold text-amber-900 text-sm">Belum Ada Rekod Pelajar</p>
                        <p class="text-xs text-slate-500 mt-1">Daftar pelajar pada slot di sebelah kiri untuk memulakan Misi KBAT!</p>
                    </div>
                `;
                return;
            }

            activeStudents.sort((a, b) => {
                if (b.combinedScore !== a.combinedScore) return b.combinedScore - a.combinedScore;
                const timeA = a.timeTaken === null ? 99999 : a.timeTaken;
                const timeB = b.timeTaken === null ? 99999 : b.timeTaken;
                return timeA - timeB;
            });

            const rankMedals = ['🥇', '🥈', '🥉', '4️⃣', '5️⃣'];

            activeStudents.forEach((st, rankIdx) => {
                const subjTotal = calculateSubjectiveTotal(st.teacherMarks);
                const statusChip = !st.hasCompleted
                    ? `<span class="bg-slate-200 text-slate-600">Belum Mula</span>`
                    : st.isTeacherGraded
                        ? `<span class="bg-emerald-100 text-emerald-800">Subj: ${subjTotal}/20 ✓</span>`
                        : `<span class="bg-amber-100 text-amber-800">Menunggu Guru</span>`;

                const row = document.createElement('div');
                row.className = `p-3 rounded-2xl border-2 flex items-center justify-between gap-2 ${
                    rankIdx === 0 && st.hasCompleted
                    ? 'bg-gradient-to-r from-amber-50 to-yellow-100/80 border-amber-400 shadow-sm'
                    : 'bg-slate-50/90 border-slate-200'
                }`;

                row.innerHTML = `
                    <div class="flex items-center gap-2.5 min-w-0">
                        <span class="text-xl flex-shrink-0">${rankMedals[rankIdx]}</span>
                        <span class="text-2xl flex-shrink-0">${st.avatar}</span>
                        <div class="truncate">
                            <p class="font-bold text-slate-800 text-sm truncate">${escapeHtml(st.name)}</p>
                            <div class="flex items-center gap-1.5 text-[11px] text-slate-500">
                                <span>Slot ${st.slotNum}</span>
                                <span>•</span>
                                <span>Obj: ${st.objectiveCorrect || 0}/5</span>
                            </div>
                        </div>
                    </div>
                    <div class="text-right flex-shrink-0">
                        <span class="block font-display font-bold text-emerald-700 text-base">${st.combinedScore} mts</span>
                        <span class="inline-block text-[10px] font-extrabold px-2 py-0.5 rounded-full ${statusChip.match(/bg-[^"]+/)[0]} ${statusChip.match(/text-[^"]+/)[0]}">
                            ${statusChip.replace(/<[^>]+>/g, '')}
                        </span>
                    </div>
                `;
                container.appendChild(row);
            });
        }

        /**
         * 8. ENJIN PERMAINAN HIBRID (5 OBJEKTIF + 5 SUBJEKTIF KBAT)
         */
        function switchScreen(screenId) {
            ['screen-home', 'screen-game', 'screen-result', 'screen-teacher'].forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            document.getElementById(screenId).classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function returnToHome() {
            stopGameTimer();
            playSoundClick();
            renderHomeUI();
            switchScreen('screen-home');
        }

        function startGame() {
            if (selectedSlotIndex === null || !studentSlots[selectedSlotIndex]) {
                showToast("Sila pilih slot pelajar terlebih dahulu!", "warning");
                return;
            }

            playSoundClick();
            const student = studentSlots[selectedSlotIndex];

            // Tetapkan semula keadaan permainan
            gameState = {
                currentStepIdx: 0,
                objectiveScore: 0,
                objectiveCorrectCount: 0,
                hearts: 3,
                combo: 0,
                startTime: Date.now(),
                questionStartTime: Date.now(),
                elapsedSeconds: 0,
                timerInterval: null,
                isAnswered: false,
                objectiveRecords: [],
                subjectiveAnswers: Array.isArray(student.subjectiveAnswers) && student.subjectiveAnswers.length === 5
                    ? [...student.subjectiveAnswers]
                    : ["", "", "", "", ""]
            };

            document.getElementById('game-avatar').textContent = student.avatar;
            document.getElementById('character-sprite').textContent = student.avatar;
            document.getElementById('game-player-name').textContent = student.name;
            
            renderStepMarkers();
            updateGameHUD();
            updateCharacterPosition(0);
            loadStep(0);

            switchScreen('screen-game');
            startGameTimer();
        }

        function startGameTimer() {
            stopGameTimer();
            gameState.timerInterval = setInterval(() => {
                gameState.elapsedSeconds = Math.floor((Date.now() - gameState.startTime) / 1000);
                document.getElementById('game-timer').textContent = formatTime(gameState.elapsedSeconds);
            }, 500);
        }

        function stopGameTimer() {
            if (gameState.timerInterval) {
                clearInterval(gameState.timerInterval);
                gameState.timerInterval = null;
            }
        }

        function renderStepMarkers() {
            const container = document.getElementById('step-markers');
            container.innerHTML = '';
            for (let i = 1; i <= TOTAL_STEPS; i++) {
                const dot = document.createElement('div');
                dot.id = `step-dot-${i}`;
                const isSubj = i > OBJECTIVE_QUESTIONS.length;
                dot.className = `w-4 h-4 rounded-full bg-white border-2 ${isSubj ? 'border-indigo-500 text-indigo-800' : 'border-emerald-500 text-emerald-800'} text-[9px] font-extrabold flex items-center justify-center shadow-sm transition-all`;
                dot.textContent = i;
                container.appendChild(dot);
            }
        }

        function updateCharacterPosition(stepsCompleted) {
            const minLeft = 2;
            const maxLeft = 82;
            const progressRatio = stepsCompleted / TOTAL_STEPS;
            const targetLeft = minLeft + (maxLeft - minLeft) * progressRatio;

            const charEl = document.getElementById('player-character');
            charEl.style.left = `${targetLeft}%`;

            for (let i = 1; i <= TOTAL_STEPS; i++) {
                const dot = document.getElementById(`step-dot-${i}`);
                if (dot) {
                    const isSubj = i > OBJECTIVE_QUESTIONS.length;
                    if (i <= stepsCompleted) {
                        dot.className = `w-4 h-4 rounded-full ${isSubj ? 'bg-indigo-600' : 'bg-emerald-500'} border-2 border-white text-[9px] font-extrabold text-white flex items-center justify-center shadow-sm scale-110`;
                    } else {
                        dot.className = `w-4 h-4 rounded-full bg-white border-2 ${isSubj ? 'border-indigo-500 text-indigo-800' : 'border-emerald-500 text-emerald-800'} text-[9px] font-extrabold flex items-center justify-center shadow-sm`;
                    }
                }
            }
        }

        function updateGameHUD() {
            document.getElementById('game-score').textContent = gameState.objectiveScore;
            
            const heartsContainer = document.getElementById('game-hearts');
            let heartsHtml = '';
            for (let i = 0; i < 3; i++) {
                heartsHtml += i < gameState.hearts ? '<span>❤️</span>' : '<span class="opacity-30">🖤</span>';
            }
            heartsContainer.innerHTML = heartsHtml;

            const comboBadge = document.getElementById('combo-badge');
            if (gameState.combo >= 2 && gameState.currentStepIdx < OBJECTIVE_QUESTIONS.length) {
                const multiplier = gameState.combo >= 3 ? 'x3' : 'x2';
                comboBadge.textContent = `🔥 KOMBO ${multiplier}! (${gameState.combo} Berturut-turut)`;
                comboBadge.classList.remove('hidden');
            } else {
                comboBadge.classList.add('hidden');
            }
        }

        function loadStep(stepIdx) {
            gameState.isAnswered = false;
            gameState.questionStartTime = Date.now();

            const isObjectivePhase = stepIdx < OBJECTIVE_QUESTIONS.length;
            const feedbackBox = document.getElementById('feedback-box');
            const optionsContainer = document.getElementById('options-container');
            const subjectiveContainer = document.getElementById('subjective-container');
            const qBadge = document.getElementById('question-number-badge');
            const qTag = document.getElementById('question-topic-tag');
            const stagePill = document.getElementById('stage-type-pill');

            feedbackBox.classList.add('hidden');
            document.getElementById('stage-indicator-pill').textContent = `Langkah ${stepIdx + 1} / ${TOTAL_STEPS}`;

            if (isObjectivePhase) {
                // BAHAGIAN A: SOALAN OBJEKTIF KBAT (1 - 5)
                const q = OBJECTIVE_QUESTIONS[stepIdx];
                stagePill.textContent = "Bahagian A: Objektif";
                stagePill.className = "text-[10px] font-extrabold bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded-full";

                qBadge.textContent = `BAHAGIAN A • SOALAN ${stepIdx + 1}`;
                qBadge.className = "bg-emerald-600 text-white font-display font-bold text-xs sm:text-sm px-3.5 py-1 rounded-full";
                qTag.textContent = `KBAT • ${q.level}`;
                document.getElementById('question-text').textContent = q.question;

                optionsContainer.classList.remove('hidden');
                subjectiveContainer.classList.add('hidden');
                optionsContainer.innerHTML = '';

                q.options.forEach((optText, optIdx) => {
                    const btn = document.createElement('button');
                    btn.id = `opt-btn-${optIdx}`;
                    btn.className = "btn-3d text-left p-4 rounded-2xl bg-slate-50 hover:bg-emerald-50 border-2 border-slate-200 hover:border-emerald-400 transition-all flex items-center gap-3.5 group";
                    btn.onclick = () => handleObjectiveSelection(optIdx);

                    btn.innerHTML = `
                        <span class="w-9 h-9 rounded-xl bg-white group-hover:bg-emerald-500 group-hover:text-white border-2 border-slate-300 group-hover:border-emerald-600 font-display font-bold text-slate-700 flex items-center justify-center flex-shrink-0 transition">
                            ${OPTION_LETTERS[optIdx]}
                        </span>
                        <span class="font-bold text-slate-700 group-hover:text-emerald-950 text-sm sm:text-base leading-snug">
                            ${escapeHtml(optText)}
                        </span>
                    `;
                    optionsContainer.appendChild(btn);
                });
            } else {
                // BAHAGIAN B: SOALAN SUBJEKTIF KBAT (1 - 5)
                const subjIdx = stepIdx - OBJECTIVE_QUESTIONS.length;
                const q = SUBJECTIVE_QUESTIONS[subjIdx];

                stagePill.textContent = "Bahagian B: Subjektif KBAT";
                stagePill.className = "text-[10px] font-extrabold bg-indigo-100 text-indigo-800 px-2 py-0.5 rounded-full";
                document.getElementById('combo-badge').classList.add('hidden');

                qBadge.textContent = `BAHAGIAN B • SOALAN SUBJEKTIF ${subjIdx + 1}`;
                qBadge.className = "bg-indigo-600 text-white font-display font-bold text-xs sm:text-sm px-3.5 py-1 rounded-full";
                qTag.textContent = `KBAT • ${q.level}`;
                document.getElementById('question-text').textContent = q.question;

                optionsContainer.classList.add('hidden');
                subjectiveContainer.classList.remove('hidden');

                const textarea = document.getElementById('subjective-textarea');
                const submitBtn = document.getElementById('btn-submit-subjective');
                textarea.disabled = false;
                textarea.value = gameState.subjectiveAnswers[subjIdx] || "";
                document.getElementById('char-counter').textContent = `${textarea.value.length} aksara`;
                submitBtn.disabled = false;
                submitBtn.classList.remove('opacity-50', 'cursor-not-allowed');
                textarea.focus();
            }
        }

        // Pengira aksara masa nyata untuk jawapan subjektif
        document.getElementById('subjective-textarea').addEventListener('input', (e) => {
            document.getElementById('char-counter').textContent = `${e.target.value.length} aksara`;
        });

        function handleObjectiveSelection(selectedIdx) {
            if (gameState.isAnswered) return;
            gameState.isAnswered = true;

            const q = OBJECTIVE_QUESTIONS[gameState.currentStepIdx];
            const isCorrect = selectedIdx === q.correctIndex;
            const timeTakenSec = (Date.now() - gameState.questionStartTime) / 1000;

            gameState.objectiveRecords.push({
                questionId: q.id,
                level: q.level,
                question: q.question,
                selectedIdx: selectedIdx,
                correctIdx: q.correctIndex,
                options: q.options,
                isCorrect: isCorrect,
                explanation: q.explanation
            });

            q.options.forEach((_, idx) => {
                const btn = document.getElementById(`opt-btn-${idx}`);
                btn.disabled = true;
                btn.classList.remove('hover:bg-emerald-50', 'hover:border-emerald-400');

                if (idx === q.correctIndex) {
                    btn.className = "p-4 rounded-2xl bg-emerald-100 border-2 border-emerald-500 text-emerald-950 flex items-center gap-3.5 shadow-sm";
                    btn.querySelector('span:first-child').className = "w-9 h-9 rounded-xl bg-emerald-600 text-white font-display font-bold flex items-center justify-center flex-shrink-0";
                } else if (idx === selectedIdx && !isCorrect) {
                    btn.className = "p-4 rounded-2xl bg-rose-100 border-2 border-rose-500 text-rose-950 flex items-center gap-3.5 animate-shake";
                    btn.querySelector('span:first-child').className = "w-9 h-9 rounded-xl bg-rose-600 text-white font-display font-bold flex items-center justify-center flex-shrink-0";
                } else {
                    btn.classList.add('opacity-55');
                }
            });

            const feedbackBox = document.getElementById('feedback-box');
            const feedbackIcon = document.getElementById('feedback-icon');
            const feedbackTitle = document.getElementById('feedback-title');
            const feedbackExp = document.getElementById('feedback-explanation');
            const nextBtn = document.getElementById('btn-next-question');

            if (isCorrect) {
                playSoundCorrect();
                gameState.objectiveCorrectCount++;
                gameState.combo++;

                const speedBonus = Math.max(10, Math.round(50 - timeTakenSec * 3));
                const multiplier = gameState.combo >= 3 ? 3 : (gameState.combo === 2 ? 2 : 1);
                const pointsEarned = (100 + speedBonus) * multiplier;
                gameState.objectiveScore += pointsEarned;

                feedbackBox.className = "mt-6 rounded-2xl p-4 sm:p-5 border-2 bg-emerald-50 border-emerald-300 text-emerald-950 animate-pop";
                feedbackIcon.textContent = gameState.combo >= 2 ? '🌟' : '🎉';
                feedbackTitle.textContent = `Tepat Sekali! (+${pointsEarned} Markah${multiplier > 1 ? ` • Kombo x${multiplier}` : ''})`;
                feedbackExp.textContent = q.explanation;
            } else {
                playSoundWrong();
                gameState.combo = 0;
                gameState.hearts = Math.max(0, gameState.hearts - 1);

                feedbackBox.className = "mt-6 rounded-2xl p-4 sm:p-5 border-2 bg-rose-50 border-rose-300 text-rose-950 animate-pop";
                feedbackIcon.textContent = '💡';
                feedbackTitle.textContent = `Kurang Tepat! Jawapan sebenar ialah ${OPTION_LETTERS[q.correctIndex]}.`;
                feedbackExp.textContent = q.explanation;
            }

            // Gerakkan watak murid ke hadapan mengikut langkah semasa
            updateCharacterPosition(gameState.currentStepIdx + 1);
            updateGameHUD();

            if (gameState.currentStepIdx === OBJECTIVE_QUESTIONS.length - 1) {
                nextBtn.textContent = "Masuk Bahagian B (Subjektif KBAT) ✍️";
            } else {
                nextBtn.textContent = "Soalan Objektif Seterusnya ➡️";
            }

            feedbackBox.classList.remove('hidden');
        }

        function handleSubjectiveSubmission() {
            if (gameState.isAnswered) return;

            const textarea = document.getElementById('subjective-textarea');
            const answerText = textarea.value.trim();

            if (answerText.length < 3) {
                playSoundWrong();
                showToast("Sila tulis jawapan yang lebih lengkap sebelum menghantar!", "warning");
                textarea.focus();
                return;
            }

            gameState.isAnswered = true;
            playSoundSave();

            const subjIdx = gameState.currentStepIdx - OBJECTIVE_QUESTIONS.length;
            gameState.subjectiveAnswers[subjIdx] = answerText;

            // Simpan serta-merta ke dalam slot pelajar sebagai sandaran
            if (selectedSlotIndex !== null && studentSlots[selectedSlotIndex]) {
                studentSlots[selectedSlotIndex].subjectiveAnswers[subjIdx] = answerText;
                saveSlotsToStorage();
            }

            textarea.disabled = true;
            const submitBtn = document.getElementById('btn-submit-subjective');
            submitBtn.disabled = true;
            submitBtn.classList.add('opacity-50', 'cursor-not-allowed');

            // Gerakkan watak menghampiri masjid
            updateCharacterPosition(gameState.currentStepIdx + 1);

            const feedbackBox = document.getElementById('feedback-box');
            const feedbackIcon = document.getElementById('feedback-icon');
            const feedbackTitle = document.getElementById('feedback-title');
            const feedbackExp = document.getElementById('feedback-explanation');
            const nextBtn = document.getElementById('btn-next-question');

            feedbackBox.className = "mt-6 rounded-2xl p-4 sm:p-5 border-2 bg-indigo-50 border-indigo-300 text-indigo-950 animate-pop";
            feedbackIcon.textContent = '📝';
            feedbackTitle.textContent = `Jawapan Subjektif ${subjIdx + 1} Disimpan!`;
            feedbackExp.textContent = "Jawapan kamu telah direkodkan ke dalam slot pelajar untuk disemak dan diberi markah oleh guru.";

            if (gameState.currentStepIdx >= TOTAL_STEPS - 1) {
                nextBtn.textContent = "Tamat Misi & Tiba Di Masjid 🕌";
            } else {
                nextBtn.textContent = "Soalan Subjektif Seterusnya ➡️";
            }

            feedbackBox.classList.remove('hidden');
        }

        function nextQuestion() {
            playSoundClick();
            if (gameState.currentStepIdx >= TOTAL_STEPS - 1) {
                finishGame();
            } else {
                gameState.currentStepIdx++;
                loadStep(gameState.currentStepIdx);
            }
        }

        /**
         * 9. TAMAT PERMAINAN, PENYIMPANAN REKOD & SEMAKAN PELAJAR
         */
        function finishGame() {
            stopGameTimer();
            playSoundVictory();

            const student = studentSlots[selectedSlotIndex];

            document.getElementById('res-score').textContent = gameState.objectiveScore;
            document.getElementById('res-correct').textContent = `${gameState.objectiveCorrectCount} / ${OBJECTIVE_QUESTIONS.length}`;
            document.getElementById('res-subj-status').textContent = "5/5 Disimpan";
            document.getElementById('res-time').textContent = formatTime(gameState.elapsedSeconds);

            document.getElementById('result-trophy').textContent = '🕌';
            document.getElementById('result-badge-title').textContent = 'Misi KBAT Selesai!';
            document.getElementById('result-heading').textContent = `Syabas, ${student.name}!`;
            document.getElementById('result-subtitle').textContent = "Kamu telah berjaya tiba di masjid! 5 jawapan subjektif kamu sedia untuk diperiksa oleh guru.";

            // Simpan ke slot pelajar
            student.objectiveScore = gameState.objectiveScore;
            student.objectiveCorrect = gameState.objectiveCorrectCount;
            student.objectiveRecords = gameState.objectiveRecords;
            student.subjectiveAnswers = [...gameState.subjectiveAnswers];
            student.timeTaken = gameState.elapsedSeconds;
            student.hasCompleted = true;
            // Tetapkan semula status semakan guru kerana murid baru menghantar jawapan baharu
            student.isTeacherGraded = false;
            student.teacherMarks = [0, 0, 0, 0, 0];
            student.teacherRemarks = "";
            student.lastUpdated = new Date().toLocaleString('ms-MY');

            saveSlotsToStorage();
            document.getElementById('save-status-text').textContent = 
                `💾 Rekod lengkap ${student.name} (Slot ${selectedSlotIndex + 1}) disimpan! Guru boleh menyemak melalui butang "Mod Guru".`;

            renderStudentSummaryReview();
            switchScreen('screen-result');
        }

        function renderStudentSummaryReview() {
            const container = document.getElementById('review-list');
            container.innerHTML = '';

            // 1. Paparkan 5 Soalan Objektif
            gameState.objectiveRecords.forEach((item, idx) => {
                const card = document.createElement('div');
                card.className = `p-4 rounded-2xl border-2 ${
                    item.isCorrect ? 'bg-emerald-50/70 border-emerald-200' : 'bg-rose-50/70 border-rose-200'
                }`;

                const userChoiceText = `${OPTION_LETTERS[item.selectedIdx]}. ${item.options[item.selectedIdx]}`;
                const correctChoiceText = `${OPTION_LETTERS[item.correctIdx]}. ${item.options[item.correctIdx]}`;

                card.innerHTML = `
                    <div class="flex items-center justify-between gap-2 mb-1.5">
                        <span class="font-extrabold text-xs px-2.5 py-0.5 rounded-full ${
                            item.isCorrect ? 'bg-emerald-600 text-white' : 'bg-rose-600 text-white'
                        }">
                            Objektif ${idx + 1} (${item.level}): ${item.isCorrect ? 'BETUL ✓' : 'SALAH ✕'}
                        </span>
                    </div>
                    <p class="font-bold text-slate-800 text-sm mb-2 whitespace-pre-line">${escapeHtml(item.question)}</p>
                    <div class="text-xs space-y-1">
                        <p class="${item.isCorrect ? 'text-emerald-800 font-bold' : 'text-rose-700 font-bold'}">
                            Jawapan Kamu: ${escapeHtml(userChoiceText)}
                        </p>
                        ${!item.isCorrect ? `<p class="text-emerald-800 font-bold">Jawapan Tepat: ${escapeHtml(correctChoiceText)}</p>` : ''}
                        <p class="text-slate-600 pt-1 italic">💡 ${escapeHtml(item.explanation)}</p>
                    </div>
                `;
                container.appendChild(card);
            });

            // 2. Paparkan 5 Jawapan Subjektif (Tanpa skema jawapan, menunggu guru)
            SUBJECTIVE_QUESTIONS.forEach((q, idx) => {
                const ans = gameState.subjectiveAnswers[idx] || "(Tiada jawapan)";
                const card = document.createElement('div');
                card.className = "p-4 rounded-2xl border-2 bg-indigo-50/70 border-indigo-200";
                card.innerHTML = `
                    <div class="flex items-center justify-between gap-2 mb-1.5">
                        <span class="font-extrabold text-xs px-2.5 py-0.5 rounded-full bg-indigo-600 text-white">
                            Subjektif KBAT ${idx + 1} (${q.level}): Disimpan Untuk Guru
                        </span>
                    </div>
                    <p class="font-bold text-slate-800 text-sm mb-2 whitespace-pre-line">${escapeHtml(q.question)}</p>
                    <div class="bg-white rounded-xl p-3 border border-indigo-200 text-xs sm:text-sm text-slate-800">
                        <span class="block text-[10px] font-extrabold text-indigo-600 uppercase mb-1">Jawapan Bertulis Kamu:</span>
                        <p class="whitespace-pre-line font-semibold">${escapeHtml(ans)}</p>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        /**
         * 10. PORTAL SEMAKAN & PEMARKAHAN GURU (TEACHER PORTAL)
         */
        function openTeacherLoginOrPortal() {
            stopGameTimer();
            playSoundClick();
            // Pilih slot pertama yang ada data jika slot semasa kosong
            if (!studentSlots[teacherActiveSlotIndex]) {
                const firstOccupied = studentSlots.findIndex(s => s !== null);
                teacherActiveSlotIndex = firstOccupied !== -1 ? firstOccupied : 0;
            }
            renderTeacherPortal();
            switchScreen('screen-teacher');
        }

        function renderTeacherPortal() {
            renderTeacherSlotTabs();
            renderTeacherWorkspace(teacherActiveSlotIndex);
        }

        function renderTeacherSlotTabs() {
            const container = document.getElementById('teacher-slot-tabs');
            container.innerHTML = '';

            studentSlots.forEach((st, idx) => {
                const isActive = teacherActiveSlotIndex === idx;
                const btn = document.createElement('button');
                btn.onclick = () => {
                    playSoundClick();
                    teacherActiveSlotIndex = idx;
                    renderTeacherPortal();
                };

                if (st) {
                    const subjTotal = calculateSubjectiveTotal(st.teacherMarks);
                    const statusDot = !st.hasCompleted
                        ? '⚪ Belum Mula'
                        : st.isTeacherGraded
                            ? `🟢 ${subjTotal}/20`
                            : '🟠 Perlu Semak';

                    btn.className = `p-3 rounded-2xl border-2 text-left transition-all ${
                        isActive
                        ? 'bg-indigo-600 text-white border-indigo-800 shadow-md scale-[1.02]'
                        : 'bg-slate-50 hover:bg-indigo-50 text-slate-800 border-slate-200'
                    }`;
                    btn.innerHTML = `
                        <div class="flex items-center justify-between text-[11px] font-extrabold opacity-85 mb-1">
                            <span>SLOT ${idx + 1}</span>
                            <span>${statusDot}</span>
                        </div>
                        <div class="flex items-center gap-2 truncate">
                            <span class="text-lg">${st.avatar}</span>
                            <span class="font-bold text-xs sm:text-sm truncate">${escapeHtml(st.name)}</span>
                        </div>
                    `;
                } else {
                    btn.className = `p-3 rounded-2xl border-2 border-dashed text-left transition-all ${
                        isActive
                        ? 'bg-slate-200 border-slate-500 text-slate-800'
                        : 'bg-slate-50/60 border-slate-300 text-slate-400 hover:bg-slate-100'
                    }`;
                    btn.innerHTML = `
                        <div class="text-[11px] font-extrabold mb-1">SLOT ${idx + 1}</div>
                        <div class="font-bold text-xs">Kosong</div>
                    `;
                }
                container.appendChild(btn);
            });
        }

        function renderTeacherWorkspace(slotIdx) {
            const workspace = document.getElementById('teacher-grading-workspace');
            const student = studentSlots[slotIdx];

            if (!student) {
                workspace.innerHTML = `
                    <div class="text-center py-12 px-4">
                        <span class="text-5xl block mb-3">📭</span>
                        <h3 class="text-xl font-bold text-slate-700">Slot ${slotIdx + 1} Masih Kosong</h3>
                        <p class="text-sm text-slate-500 mt-1 max-w-md mx-auto">
                            Belum ada murid mendaftar pada slot ini. Minta murid memilih Slot ${slotIdx + 1} di laman utama untuk memulakan permainan.
                        </p>
                    </div>
                `;
                return;
            }

            const subjTotal = calculateSubjectiveTotal(student.teacherMarks);
            const combinedTotal = calculateCombinedScore(student);

            let subjectiveCardsHtml = '';
            SUBJECTIVE_QUESTIONS.forEach((q, qIdx) => {
                const studentAns = (student.subjectiveAnswers && student.subjectiveAnswers[qIdx])
                    ? student.subjectiveAnswers[qIdx]
                    : "";
                const currentMark = (student.teacherMarks && student.teacherMarks[qIdx] !== undefined)
                    ? student.teacherMarks[qIdx]
                    : 0;

                subjectiveCardsHtml += `
                    <div class="rounded-2xl border-2 border-slate-200 bg-slate-50/70 p-4 sm:p-5 space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <span class="bg-indigo-600 text-white text-xs font-extrabold px-3 py-1 rounded-full">
                                Soalan Subjektif ${qIdx + 1} (${q.level})
                            </span>
                            <div class="flex items-center gap-2 bg-white px-3 py-1.5 rounded-xl border-2 border-indigo-200">
                                <label for="teacher-mark-${qIdx}" class="text-xs font-extrabold text-indigo-950">Markah Guru:</label>
                                <select id="teacher-mark-${qIdx}" onchange="updateLiveTeacherScorePreview()" class="font-display font-bold text-indigo-700 bg-indigo-50 border border-indigo-300 rounded-lg px-2 py-1 text-sm focus:outline-none">
                                    <option value="0" ${currentMark == 0 ? 'selected' : ''}>0 / 4</option>
                                    <option value="1" ${currentMark == 1 ? 'selected' : ''}>1 / 4</option>
                                    <option value="2" ${currentMark == 2 ? 'selected' : ''}>2 / 4</option>
                                    <option value="3" ${currentMark == 3 ? 'selected' : ''}>3 / 4</option>
                                    <option value="4" ${currentMark == 4 ? 'selected' : ''}>4 / 4</option>
                                </select>
                            </div>
                        </div>

                        <p class="font-bold text-slate-800 text-sm sm:text-base whitespace-pre-line">${escapeHtml(q.question)}</p>

                        <!-- Jawapan Murid -->
                        <div class="bg-white rounded-xl p-3.5 border-2 border-emerald-200">
                            <span class="block text-[11px] font-extrabold text-emerald-700 uppercase mb-1">✍️ Jawapan Pelajar:</span>
                            ${studentAns 
                                ? `<p class="text-sm text-slate-800 font-semibold whitespace-pre-line">${escapeHtml(studentAns)}</p>`
                                : `<p class="text-sm text-slate-400 italic">Pelajar belum menjawab soalan ini.</p>`
                            }
                        </div>

                        <!-- Panduan Jawapan / Rubrik Guru (Boleh Buka/Tutup) -->
                        <details class="bg-amber-50/90 border border-amber-300 rounded-xl p-3 text-xs text-amber-950">
                            <summary class="font-extrabold cursor-pointer select-none flex items-center gap-1.5">
                                <span>📖</span> Lihat Cadangan Jawapan / Rubrik Pemarkahan Guru
                            </summary>
                            <p class="mt-2 pt-2 border-t border-amber-200 leading-relaxed whitespace-pre-line font-medium">
                                ${escapeHtml(q.rubric)}
                            </p>
                        </details>
                    </div>
                `;
            });

            // Ringkasan Objektif Murid
            let objSummaryHtml = '';
            if (Array.isArray(student.objectiveRecords) && student.objectiveRecords.length > 0) {
                objSummaryHtml = student.objectiveRecords.map((rec, idx) => `
                    <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-xl text-xs font-bold ${
                        rec.isCorrect ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'
                    }">
                        S${idx + 1}: ${OPTION_LETTERS[rec.selectedIdx]} ${rec.isCorrect ? '✓' : '✕'}
                    </span>
                `).join(' ');
            } else {
                objSummaryHtml = `<span class="text-xs text-slate-400 italic">Tiada rekod jawapan objektif lagi.</span>`;
            }

            workspace.innerHTML = `
                <!-- Profil Pelajar & Ringkasan Markah -->
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-5 mb-6 border-b-2 border-slate-100">
                    <div class="flex items-center gap-4">
                        <div class="w-16 h-16 rounded-3xl bg-indigo-100 border-2 border-indigo-300 flex items-center justify-center text-4xl">
                            ${student.avatar}
                        </div>
                        <div>
                            <div class="flex flex-wrap items-center gap-2">
                                <h3 class="text-xl sm:text-2xl font-bold text-slate-800">${escapeHtml(student.name)}</h3>
                                <span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-slate-200 text-slate-700">Slot ${slotIdx + 1}</span>
                                ${student.isTeacherGraded 
                                    ? '<span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800">✅ Telah Disemak</span>' 
                                    : '<span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800">⏳ Belum Disemak</span>'}
                            </div>
                            <p class="text-xs text-slate-500 mt-1">
                                Masa Diambil: <strong>${formatTime(student.timeTaken)}</strong> • Kemaskini Terakhir: ${student.lastUpdated || 'Belum bermain'}
                            </p>
                            <div class="flex flex-wrap items-center gap-1.5 mt-2">
                                <span class="text-xs font-bold text-slate-600 mr-1">Rekod Objektif:</span>
                                ${objSummaryHtml}
                            </div>
                        </div>
                    </div>

                    <!-- Kad Jumlah Markah -->
                    <div class="grid grid-cols-3 gap-2.5 bg-indigo-50/80 p-3 rounded-2xl border border-indigo-200 text-center">
                        <div class="px-2">
                            <span class="block text-[10px] font-bold text-slate-500 uppercase">Objektif</span>
                            <span class="font-display font-bold text-emerald-700 text-lg">${student.objectiveCorrect || 0}/5</span>
                            <span class="block text-[10px] text-slate-500">(${student.objectiveScore || 0} mts)</span>
                        </div>
                        <div class="px-2 border-x border-indigo-200">
                            <span class="block text-[10px] font-bold text-slate-500 uppercase">Subjektif</span>
                            <span id="live-subj-total" class="font-display font-bold text-indigo-700 text-lg">${subjTotal}/20</span>
                            <span class="block text-[10px] text-slate-500">(Markah Guru)</span>
                        </div>
                        <div class="px-2">
                            <span class="block text-[10px] font-bold text-slate-500 uppercase">Jumlah</span>
                            <span id="live-combined-total" class="font-display font-bold text-amber-700 text-lg">${combinedTotal}</span>
                            <span class="block text-[10px] text-slate-500">(Papan Mata)</span>
                        </div>
                    </div>
                </div>

                <!-- Senarai 5 Soalan Subjektif & Input Pemarkahan -->
                <div class="space-y-4 mb-6">
                    <h4 class="font-display font-bold text-lg text-indigo-950 flex items-center gap-2">
                        <span>📝</span> Semakan 5 Jawapan Subjektif KBAT
                    </h4>
                    ${subjectiveCardsHtml}
                </div>

                <!-- Ulasan Guru & Butang Simpan -->
                <div class="bg-indigo-50/70 border-2 border-indigo-200 rounded-2xl p-4 sm:p-5 space-y-4">
                    <div>
                        <label for="teacher-remarks-input" class="block text-xs sm:text-sm font-extrabold text-indigo-950 mb-1.5">
                            💬 Ulasan / Catatan Guru Untuk Pelajar (Pilihan):
                        </label>
                        <input type="text" id="teacher-remarks-input" value="${escapeHtml(student.teacherRemarks || '')}" placeholder="Contoh: Tahniah! Jawapan KBAT sangat bernas dan menepati konsep poster." class="w-full px-3.5 py-2.5 rounded-xl border-2 border-indigo-300 focus:border-emerald-500 focus:outline-none bg-white text-sm font-semibold text-slate-800">
                    </div>

                    <div class="flex flex-col sm:flex-row items-center justify-between gap-3">
                        <button onclick="openConfirmDelete(${slotIdx})" class="btn-3d w-full sm:w-auto py-2.5 px-4 rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-800 border-rose-300 font-bold text-xs sm:text-sm">
                            🗑️ Padam / Kosongkan Slot ${slotIdx + 1}
                        </button>
                        <button onclick="saveTeacherGrades(${slotIdx})" class="btn-3d w-full sm:w-auto py-3 px-7 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white border-emerald-800 font-display font-bold text-base shadow-md flex items-center justify-center gap-2">
                            <span>✅</span>
                            <span>Simpan Markah & Pengesahan Guru</span>
                        </button>
                    </div>
                </div>
            `;
        }

        function updateLiveTeacherScorePreview() {
            const student = studentSlots[teacherActiveSlotIndex];
            if (!student) return;

            let totalSubj = 0;
            for (let i = 0; i < SUBJECTIVE_QUESTIONS.length; i++) {
                const sel = document.getElementById(`teacher-mark-${i}`);
                if (sel) totalSubj += Number(sel.value) || 0;
            }

            const combined = (Number(student.objectiveScore) || 0) + (totalSubj * 25);
            const liveSubjEl = document.getElementById('live-subj-total');
            const liveCombEl = document.getElementById('live-combined-total');
            if (liveSubjEl) liveSubjEl.textContent = `${totalSubj}/20`;
            if (liveCombEl) liveCombEl.textContent = combined;
        }

        function saveTeacherGrades(slotIdx) {
            playSoundCorrect();
            const student = studentSlots[slotIdx];
            if (!student) return;

            const newMarks = [];
            for (let i = 0; i < SUBJECTIVE_QUESTIONS.length; i++) {
                const sel = document.getElementById(`teacher-mark-${i}`);
                newMarks.push(sel ? Number(sel.value) || 0 : 0);
            }

            const remarksEl = document.getElementById('teacher-remarks-input');
            student.teacherMarks = newMarks;
            student.teacherRemarks = remarksEl ? remarksEl.value.trim() : "";
            student.isTeacherGraded = true;

            saveSlotsToStorage();
            renderTeacherPortal();
            showToast(`Markah semakan guru untuk ${student.name} berjaya disimpan!`, "success");
        }

        function exportTeacherReportCSV() {
            playSoundClick();
            const activeStudents = studentSlots.map((st, idx) => st ? { ...st, slot: idx + 1 } : null).filter(Boolean);
            if (activeStudents.length === 0) {
                showToast("Tiada data pelajar untuk dimuat turun.", "warning");
                return;
            }

            const headers = [
                "Slot", "Nama Pelajar", "Objektif Betul (/5)", "Skor Objektif",
                "Markah Subjektif (/20)", "Jumlah Papan Mata", "Status Semakan",
                "Jawapan S1", "Jawapan S2", "Jawapan S3", "Jawapan S4", "Jawapan S5", "Ulasan Guru"
            ];

            const rows = activeStudents.map(st => {
                const subjTotal = calculateSubjectiveTotal(st.teacherMarks);
                const combined = calculateCombinedScore(st);
                const ans = st.subjectiveAnswers || ["", "", "", "", ""];
                return [
                    st.slot,
                    `"${(st.name || '').replace(/"/g, '""')}"`,
                    st.objectiveCorrect || 0,
                    st.objectiveScore || 0,
                    subjTotal,
                    combined,
                    st.isTeacherGraded ? "Telah Disemak" : "Belum Disemak",
                    `"${(ans[0] || '').replace(/"/g, '""')}"`,
                    `"${(ans[1] || '').replace(/"/g, '""')}"`,
                    `"${(ans[2] || '').replace(/"/g, '""')}"`,
                    `"${(ans[3] || '').replace(/"/g, '""')}"`,
                    `"${(ans[4] || '').replace(/"/g, '""')}"`,
                    `"${(st.teacherRemarks || '').replace(/"/g, '""')}"`
                ].join(",");
            });

            const csvContent = "data:text/csv;charset=utf-8,\uFEFF" + [headers.join(","), ...rows].join("\n");
            const encodedUri = encodeURI(csvContent);
            const link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", "Rekod_KBAT_Tahun4_Azan_Iqamat.csv");
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            showToast("Laporan CSV berjaya dimuat turun! 📥", "success");
        }

        /**
         * 11. UTILITI KESELAMATAN TEKS & PEMULAAN APLIKASI
         */
        function escapeHtml(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#039;");
        }

        document.addEventListener('keydown', (e) => {
            // Abaikan pintasan papan kekunci jika fokus berada pada input teks atau textarea
            const activeTag = document.activeElement ? document.activeElement.tagName.toUpperCase() : '';
            if (activeTag === 'INPUT' || activeTag === 'TEXTAREA' || activeTag === 'SELECT') {
                if (document.activeElement.id === 'input-student-name' && e.key === 'Enter') {
                    saveStudentProfile();
                }
                return;
            }

            const gameScreen = document.getElementById('screen-game');
            if (!gameScreen.classList.contains('hidden')) {
                const isObjectivePhase = gameState.currentStepIdx < OBJECTIVE_QUESTIONS.length;
                const key = e.key.toUpperCase();
                if (isObjectivePhase && !gameState.isAnswered && ['A', 'B', 'C', 'D'].includes(key)) {
                    const idx = OPTION_LETTERS.indexOf(key);
                    handleObjectiveSelection(idx);
                } else if (gameState.isAnswered && (e.key === 'Enter' || e.key === ' ')) {
                    e.preventDefault();
                    nextQuestion();
                }
            }
        });

        window.onload = function () {
            loadSlotsFromStorage();
            const firstOccupied = studentSlots.findIndex(s => s !== null);
            if (firstOccupied !== -1) {
                selectedSlotIndex = firstOccupied;
            }
            renderHomeUI();
        };
    </script>
</body>
</html>
