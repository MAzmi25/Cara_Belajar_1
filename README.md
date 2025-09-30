<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Bagaimana Cara Belajar Efektif?", "id": "Dengan Niat Sungguh-Sungguh." },
  { "en": "Kapan Waktu Terbaik Belajar?", "id": "Pagi Hari Ceria." },
  { "en": "Apa Itu Teknik Pomodoro?", "id": "Belajar Fokus 25 Menit." },
  { "en": "Mengapa Perlu Istirahat Belajar?", "id": "Menjaga Kesehatan Otak." },
  { "en": "Bagaimana Cara Meningkatkan Konsentrasi?", "id": "Jauhi Semua Gangguan." },
  { "en": "Apa Manfaat Membuat Rangkuman?", "id": "Memudahkan Proses Mengingat." },
  { "en": "Perlukah Belajar Setiap Hari?", "id": "Ya, Tentu Saja." },
  { "en": "Bagaimana Mengatasi Rasa Malas?", "id": "Cari Motivasi Diri." },
  { "en": "Apa Pentingnya Lingkungan Belajar?", "id": "Sangat Mendukung Proses." },
  { "en": "Bolehkah Belajar Sambil Mendengarkan Musik?", "id": "Tergantung Jenis Musiknya." },
  { "en": "Bagaimana Cara Memahami Materi Sulit?", "id": "Ulangi Terus Menerus." },
  { "en": "Apa Itu Active Recall?", "id": "Mengingat Tanpa Melihat." },
  { "en": "Mengapa Perlu Tidur Cukup?", "id": "Meningkatkan Daya Ingat." },
  { "en": "Bagaimana Cara Membuat Jadwal Belajar?", "id": "Sesuaikan Gaya Hidup." },
  { "en": "Apa Itu Spaced Repetition?", "id": "Mengulang Dengan Jeda." },
  { "en": "Perlukah Belajar Kelompok?", "id": "Sangat Perlu Sekali." },
  { "en": "Bagaimana Cara Mencatat Efektif?", "id": "Gunakan Peta Konsep." },
  { "en": "Apa Fungsi Sarapan Pagi?", "id": "Sumber Energi Otak." },
  { "en": "Bagaimana Cara Menghilangkan Stres Belajar?", "id": "Lakukan Hobi Menyenangkan." },
  { "en": "Apa Itu Metode Feynman?", "id": "Jelaskan Konsep Sederhana." },
  { "en": "Pentingkah Mengulang Pelajaran Sekolah?", "id": "Sangat Penting Sekali." },
  { "en": "Bagaimana Cara Fokus Belajar?", "id": "Matikan Notifikasi Ponsel." },
  { "en": "Apa Makanan Baik Untuk Otak?", "id": "Ikan, Telur, Alpukat." },
  { "en": "Bagaimana Cara Agar Tidak Bosan?", "id": "Variasikan Metode Belajar." },
  { "en": "Perlukah Menentukan Target Belajar?", "id": "Ya, Sangat Perlu." },
  { "en": "Bagaimana Cara Mengingat Rumus?", "id": "Buat Jembatan Keledai." },
  { "en": "Apa Manfaat Olahraga Teratur?", "id": "Melancarkan Aliran Darah." },
  { "en": "Bagaimana Cara Bertanya Efektif?", "id": "Tanyakan Bagian Sulit." },
  { "en": "Pentingkah Membaca Buku Pelajaran?", "id": "Sumber Ilmu Utama." },
  { "en": "Bagaimana Cara Belajar Mandiri?", "id": "Disiplin Diri Sendiri." },
  { "en": "Apa Itu Mind Mapping?", "id": "Peta Pikiran Kreatif." },
  { "en": "Bagaimana Cara Mengatur Prioritas?", "id": "Kerjakan Tugas Mendesak." },
  { "en": "Mengapa Perlu Minum Air?", "id": "Menjaga Fungsi Otak." },
  { "en": "Bagaimana Cara Menghadapi Ujian?", "id": "Belajar Jauh Hari." },
  { "en": "Apa Pentingnya Latihan Soal?", "id": "Mengukur Kemampuan Diri." },
  { "en": "Bagaimana Cara Mengelola Waktu?", "id": "Gunakan Matriks Eisenhower." },
  { "en": "Apa Itu SQ3R Method?", "id": "Survey, Question, Read, Recite, Review." },
  { "en": "Bagaimana Cara Belajar Bahasa Asing?", "id": "Latihan Setiap Hari." },
  { "en": "Mengapa Perlu Menjaga Kesehatan?", "id": "Tubuh Sehat, Otak Cerdas." },
  { "en": "Bagaimana Cara Tetap Termotivasi?", "id": "Ingat Tujuan Awal." },
  { "en": "Apa Manfaat Belajar Pagi?", "id": "Pikiran Masih Segar." },
  { "en": "Bagaimana Cara Mengatasi Lupa?", "id": "Sering Mengulang Materi." },
  { "en": "Perlukah Menggunakan Aplikasi Belajar?", "id": "Sangat Membantu Sekali." },
  { "en": "Apa Itu Metode Cornell?", "id": "Sistem Catatan Efektif." },
  { "en": "Bagaimana Cara Membaca Cepat?", "id": "Latihan Teknik Skimming." },
  { "en": "Apa Peran Guru Dalam Belajar?", "id": "Sebagai Fasilitator Ilmu." },
  { "en": "Bagaimana Cara Belajar Efisien?", "id": "Fokus Pada Intinya." },
  { "en": "Pentingkah Istirahat Siang?", "id": "Mengembalikan Energi Tubuh." },
  { "en": "Bagaimana Cara Menemukan Gaya Belajar?", "id": "Coba Berbagai Metode." },
  { "en": "Apa Itu Gaya Belajar Visual?", "id": "Belajar Lewat Gambar." },
  { "en": "Apa Itu Gaya Belajar Auditori?", "id": "Belajar Lewat Suara." },
  { "en": "Apa Itu Gaya Belajar Kinestetik?", "id": "Belajar Lewat Gerakan." },
  { "en": "Bagaimana Cara Berpikir Kritis?", "id": "Selalu Bertanya Mengapa." },
  { "en": "Apa Manfaat Diskusi Kelompok?", "id": "Bertukar Sudut Pandang." },
  { "en": "Bagaimana Cara Mengatur Meja Belajar?", "id": "Rapih Dan Bersih." },
  { "en": "Perlukah Membuat To-Do List?", "id": "Sangat Perlu Sekali." },
  { "en": "Bagaimana Cara Mengatasi Penundaan?", "id": "Mulai Dari Hal Kecil." },
  { "en": "Apa Pentingnya Memahami Konsep?", "id": "Dasar Semua Pelajaran." },
  { "en": "Bagaimana Cara Belajar Sejarah?", "id": "Buat Garis Waktu." },
  { "en": "Apa Itu Teknik Mnemonik?", "id": "Metode Mengingat Cepat." },
  { "en": "Bagaimana Cara Belajar Matematika?", "id": "Perbanyak Latihan Soal." },
  { "en": "Mengapa Perlu Menetapkan Tujuan?", "id": "Memberi Arah Belajar." },
  { "en": "Bagaimana Cara Memilih Teman Belajar?", "id": "Pilih Yang Rajin." },
  { "en": "Apa Manfaat Mengajar Orang Lain?", "id": "Memperkuat Pemahaman Sendiri." },
  { "en": "Bagaimana Cara Tetap Tenang?", "id": "Lakukan Teknik Pernapasan." },
  { "en": "Perlukah Meninjau Ulang Catatan?", "id": "Ya, Secara Berkala." },
  { "en": "Bagaimana Cara Menggunakan Internet Cerdas?", "id": "Cari Sumber Terpercaya." },
  { "en": "Apa Itu Deep Work?", "id": "Kerja Fokus Mendalam." },
  { "en": "Bagaimana Cara Meningkatkan Memori?", "id": "Latih Otak Terus." },
  { "en": "Pentingkah Memiliki Cita-Cita?", "id": "Pendorong Semangat Belajar." },
  { "en": "Bagaimana Cara Mengambil Keputusan?", "id": "Pertimbangkan Pro Kontra." },
  { "en": "Apa Manfaat Belajar Mandiri?", "id": "Menjadi Pribadi Tangguh." },
  { "en": "Bagaimana Cara Menghargai Proses?", "id": "Nikmati Setiap Langkah." },
  { "en": "Apa Pentingnya Kesehatan Mental?", "id": "Mempengaruhi Fokus Belajar." },
  { "en": "Bagaimana Cara Belajar Online?", "id": "Manfaatkan Teknologi Digital." },
  { "en": "Apa Itu Growth Mindset?", "id": "Pola Pikir Bertumbuh." },
  { "en": "Bagaimana Cara Menerima Kegagalan?", "id": "Sebagai Bahan Pelajaran." },
  { "en": "Perlukah Membaca Di Luar Pelajaran?", "id": "Menambah Wawasan Baru." },
  { "en": "Bagaimana Cara Mengingat Kosakata?", "id": "Gunakan Kartu Flashcard." },
  { "en": "Apa Itu Critical Thinking?", "id": "Kemampuan Berpikir Kritis." },
  { "en": "Bagaimana Cara Membangun Kebiasaan?", "id": "Mulai Dari 21 Hari." },
  { "en": "Apa Manfaat Menulis Jurnal?", "id": "Mengekspresikan Emosi Diri." },
  { "en": "Bagaimana Cara Belajar Efektif Dirumah?", "id": "Ciptakan Suasana Nyaman." },
  { "en": "Apa Itu Self-Explanation?", "id": "Menjelaskan Pada Diri." },
  { "en": "Bagaimana Cara Mengatasi Jenuh?", "id": "Cari Suasana Baru." },
  { "en": "Pentingkah Mengapresiasi Diri Sendiri?", "id": "Meningkatkan Rasa Percaya." },
  { "en": "Bagaimana Cara Belajar Programming?", "id": "Latihan Logika Algoritma." },
  { "en": "Apa Itu Interleaving Practice?", "id": "Mencampur Topik Berbeda." },
  { "en": "Bagaimana Cara Menjaga Semangat?", "id": "Bergaul Lingkungan Positif." },
  { "en": "Apa Manfaat Meditasi Singkat?", "id": "Meningkatkan Ketenangan Batin." },
  { "en": "Bagaimana Cara Belajar Menggambar?", "id": "Amati, Tiru, Modifikasi." },
  { "en": "Apa Pentingnya Manajemen Energi?", "id": "Bukan Hanya Waktu." },
  { "en": "Bagaimana Cara Mengatasi Blank?", "id": "Tarik Nafas Dalam." },
  { "en": "Perlukah Reward Setelah Belajar?", "id": "Ya, Perlu Sekali." },
  { "en": "Bagaimana Cara Belajar Kelompok Efektif?", "id": "Bagi Tugas Merata." },
  { "en": "Apa Itu Distributed Practice?", "id": "Belajar Sedikit-Sedikit Sering." },
  { "en": "Bagaimana Cara Fokus Di Kelas?", "id": "Duduk Di Barisan Depan." },
  { "en": "Apa Manfaat Bertanya Pada Guru?", "id": "Mendapat Penjelasan Langsung." },
  { "en": "Bagaimana Cara Mengingat Tanggal?", "id": "Asosiasikan Dengan Peristiwa." },
  { "en": "Bagaimana Cara Belajar Menulis?", "id": "Banyak Membaca Buku." },
  { "en": "Apa Pentingnya Umpan Balik?", "id": "Untuk Perbaikan Diri." },
  { "en": "Bagaimana Cara Mengatasi Gugup?", "id": "Latihan Presentasi Terus." },
  { "en": "Perlukah Ikut Bimbingan Belajar?", "id": "Tergantung Kebutuhan Individu." },
  { "en": "Apa Manfaat Membaca Nyaring?", "id": "Meningkatkan Kemampuan Bicara." },
  { "en": "Bagaimana Cara Belajar Seimbang?", "id": "Antara Akademik Non-Akademik." },
  { "en": "Apa Itu Elaborative Interrogation?", "id": "Menanyakan Mengapa Sesuatu Benar." },
  { "en": "Bagaimana Cara Menemukan Passion?", "id": "Coba Berbagai Aktivitas." },
  { "en": "Pentingkah Memiliki Mentor Belajar?", "id": "Sangat Penting Sekali." },
  { "en": "Bagaimana Cara Belajar Efektif Online?", "id": "Buat Jadwal Terstruktur." },
  { "en": "Apa Manfaat Mencatat Manual?", "id": "Lebih Mudah Diingat." },
  { "en": "Bagaimana Cara Mengatasi Prokrastinasi?", "id": "Pecah Tugas Besar." },
  { "en": "Perlukah Belajar Di Perpustakaan?", "id": "Suasana Tenang Kondusif." },
  { "en": "Apa Itu Self-Regulated Learning?", "id": "Belajar Mandiri Terarah." },
  { "en": "Bagaimana Cara Belajar Cepat?", "id": "Pahami Konsep Dasarnya." },
  { "en": "Apa Pentingnya Review Mingguan?", "id": "Mengingat Materi Lama." },
  { "en": "Bagaimana Cara Menghafal Cepat?", "id": "Gunakan Teknik Visualisasi." },
  { "en": "Pentingkah Sarapan Sebelum Ujian?", "id": "Memberi Energi Pada Otak." },
  { "en": "Bagaimana Cara Belajar Sejarah Dunia?", "id": "Tonton Film Dokumenter." },
  { "en": "Apa Itu Retrieval Practice?", "id": "Proses Mengingat Kembali." },
  { "en": "Bagaimana Cara Mengatur Waktu Belajar?", "id": "Gunakan Aplikasi Kalender." },
  { "en": "Apa Manfaat Belajar Bersama Alam?", "id": "Menyegarkan Pikiran Jenuh." },
  { "en": "Bagaimana Cara Meningkatkan Logika?", "id": "Mainkan Catur Sudoku." },
  { "en": "Perlukah Membaca Berita Terkini?", "id": "Menambah Wawasan Global." },
  { "en": "Apa Itu Concrete Examples?", "id": "Contoh Nyata Konkret." },
  { "en": "Bagaimana Cara Belajar Fisika?", "id": "Pahami Konsep Rumusnya." },
  { "en": "Apa Pentingnya Imajinasi Dalam Belajar?", "id": "Membantu Proses Kreativitas." },
  { "en": "Bagaimana Cara Mengatasi Writer's Block?", "id": "Istirahat Sejenak Cukup." },
  { "en": "Perlukah Belajar Dari Kesalahan?", "id": "Ya, Tentu Saja." },
  { "en": "Apa Itu Dual Coding?", "id": "Menggabungkan Teks Gambar." },
  { "en": "Bagaimana Cara Belajar Biologi?", "id": "Amati Lingkungan Sekitar." },
  { "en": "Apa Manfaat Belajar Seni?", "id": "Meningkatkan Kreativitas Diri." },
  { "en": "Bagaimana Cara Mengatasi Demotivasi?", "id": "Ingat Kembali Impian." },
  { "en": "Pentingkah Menjaga Postur Tubuh?", "id": "Mencegah Nyeri Punggung." },
  { "en": "Apa Itu Leitner System?", "id": "Sistem Kotak Flashcard." },
  { "en": "Bagaimana Cara Belajar Kimia?", "id": "Lakukan Eksperimen Sederhana." },
  { "en": "Apa Pentingnya Rasa Ingin Tahu?", "id": "Mendorong Semangat Belajar." },
  { "en": "Bagaimana Cara Mengingat Nama?", "id": "Kaitkan Dengan Ciri Khas." },
  { "en": "Perlukah Belajar Tentang Keuangan?", "id": "Sangat Penting Masa Depan." },
  { "en": "Apa Itu Gamification Learning?", "id": "Belajar Sambil Bermain." },
  { "en": "Bagaimana Cara Belajar Gitar?", "id": "Latihan Kunci Dasar." },
  { "en": "Apa Manfaat Belajar Filsafat?", "id": "Mengasah Kemampuan Berpikir." },
  { "en": "Bagaimana Cara Mengatasi Kantuk?", "id": "Cuci Muka Segar." },
  { "en": "Pentingkah Memahami Diri Sendiri?", "id": "Menentukan Tujuan Hidup." },
  { "en": "Apa Itu Blended Learning?", "id": "Campuran Online Offline." },
  { "en": "Bagaimana Cara Belajar Public Speaking?", "id": "Latihan Depan Cermin." },
  { "en": "Apa Manfaat Belajar Kelompok Kecil?", "id": "Lebih Fokus Efektif." },
  { "en": "Bagaimana Cara Menghadapi Kritik?", "id": "Terima Dengan Lapang Dada." },
  { "en": "Perlukah Belajar Di Cafe?", "id": "Tergantung Suasana Hati." },
  { "en": "Apa Itu Inquiry-Based Learning?", "id": "Belajar Berbasis Pertanyaan." },
  { "en": "Bagaimana Cara Belajar Geografi?", "id": "Gunakan Peta Dunia." },
  { "en": "Apa Manfaat Belajar Memasak?", "id": "Melatih Kreativitas Kesabaran." },
  { "en": "Bagaimana Cara Mengatasi Ketakutan?", "id": "Hadapi Secara Perlahan." },
  { "en": "Pentingkah Menguasai Bahasa Inggris?", "id": "Bahasa Internasional Utama." },
  { "en": "Apa Itu Project-Based Learning?", "id": "Belajar Melalui Proyek." },
  { "en": "Bagaimana Cara Belajar Sosiologi?", "id": "Amati Interaksi Sosial." },
  { "en": "Apa Manfaat Menonton Video Edukasi?", "id": "Visualisasi Konsep Abstrak." },
  { "en": "Bagaimana Cara Menjadi Pembaca Aktif?", "id": "Tandai Bagian Penting." },
  { "en": "Perlukah Mengikuti Kursus Online?", "id": "Menambah Keterampilan Baru." },
  { "en": "Apa Itu Spacing Effect?", "id": "Efek Jeda Waktu." },
  { "en": "Bagaimana Cara Belajar Ekonomi?", "id": "Pahami Prinsip Dasarnya." },
  { "en": "Apa Manfaat Belajar Coding?", "id": "Meningkatkan Logika Berpikir." },
  { "en": "Bagaimana Cara Mengatasi Distraksi Internal?", "id": "Tulis Semua Pikiran." },
  { "en": "Pentingkah Memiliki Ruang Belajar Sendiri?", "id": "Meningkatkan Fokus Privasi." },
  { "en": "Apa Itu Just-In-Time Learning?", "id": "Belajar Saat Dibutuhkan." },
  { "en": "Bagaimana Cara Belajar Musik?", "id": "Dengarkan Berbagai Genre." },
  { "en": "Apa Manfaat Belajar Psikologi?", "id": "Memahami Perilaku Manusia." },
  { "en": "Bagaimana Cara Mengatasi Malas Membaca?", "id": "Mulai Dari Topik Ringan." },
  { "en": "Perlukah Berpikir Out Of The Box?", "id": "Menemukan Solusi Kreatif." },
  { "en": "Apa Itu The Forgetting Curve?", "id": "Kurva Lupa Manusia." },
  { "en": "Bagaimana Cara Belajar Akuntansi?", "id": "Pahami Siklus Dasarnya." },
  { "en": "Apa Manfaat Belajar Desain Grafis?", "id": "Meningkatkan Estetika Visual." },
  { "en": "Bagaimana Cara Mengatasi Kebiasaan Buruk?", "id": "Ganti Dengan Kebiasaan Baik." },
  { "en": "Pentingkah Memiliki Hobi Produktif?", "id": "Mengisi Waktu Luang." },
  { "en": "Apa Itu Chunking Technique?", "id": "Memecah Informasi Besar." },
  { "en": "Bagaimana Cara Belajar Hukum?", "id": "Pahami Hierarki Peraturan." },
  { "en": "Apa Manfaat Belajar Di Alam?", "id": "Meningkatkan Mood Belajar." },
  { "en": "Bagaimana Cara Mengatasi Rasa Iri?", "id": "Fokus Pada Proses Sendiri." },
  { "en": "Perlukah Beristirahat Setelah Belajar?", "id": "Memberi Waktu Otak." },
  { "en": "Apa Itu The Feynman Technique?", "id": "Jelaskan Dengan Sederhana." },
  { "en": "Bagaimana Cara Belajar Ilmu Komputer?", "id": "Pahami Konsep Algoritma." },
  { "en": "Apa Manfaat Belajar Bahasa Isyarat?", "id": "Berkomunikasi Teman Tuli." },
  { "en": "Bagaimana Cara Mengatasi Kurang Percaya Diri?", "id": "Kenali Kelebihan Diri." },
  { "en": "Pentingkah Memiliki Tujuan Jangka Panjang?", "id": "Arah Hidup Jelas." },
  { "en": "Apa Itu The Pomodoro Technique?", "id": "Teknik Belajar Fokus." },
  { "en": "Bagaimana Cara Belajar Tentang Saham?", "id": "Pahami Analisis Fundamental." },
  { "en": "Apa Manfaat Belajar Tentang Nutrisi?", "id": "Menjaga Kesehatan Tubuh." },
  { "en": "Bagaimana Cara Mengatasi Overthinking?", "id": "Lakukan Meditasi Mindfulness." },
  { "en": "Perlukah Membuat Ringkasan Materi?", "id": "Memudahkan Proses Review." },
  { "en": "Apa Itu Active Learning?", "id": "Pembelajaran Aktif Terlibat." },
  { "en": "Bagaimana Cara Belajar Menjadi Penulis?", "id": "Tulis Setiap Hari." },
  { "en": "Apa Manfaat Belajar Tentang Pajak?", "id": "Kewajiban Warga Negara." },
  { "en": "Bagaimana Cara Mengatasi Social Media Addiction?", "id": "Batasi Waktu Penggunaan." },
  { "en": "Pentingkah Belajar Sepanjang Hayat?", "id": "Dunia Terus Berubah." },
  { "en": "Apa Itu The Method Of Loci?", "id": "Teknik Mengingat Lokasi." },
  { "en": "Bagaimana Cara Belajar Menjadi Pengusaha?", "id": "Belajar Dari Pengalaman." },
  { "en": "Apa Manfaat Belajar Tentang Investasi?", "id": "Mencapai Kebebasan Finansial." },
  { "en": "Bagaimana Cara Mengatasi Ujian Lisan?", "id": "Latihan Bicara Terstruktur." },
  { "en": "Apa Pentingnya Kursi Ergonomis?", "id": "Menjaga Postur Belajar." },
  { "en": "Bagaimana Cara Belajar Kosa Kata Baru?", "id": "Gunakan Dalam Kalimat." },
  { "en": "Perlukah Menggunakan Stabilo Warna-Warni?", "id": "Membantu Membedakan Poin." },
  { "en": "Apa Manfaat Peregangan Saat Belajar?", "id": "Melemaskan Otot Kaku." },
  { "en": "Bagaimana Cara Memilih Sumber Belajar?", "id": "Pilih Yang Kredibel." },
  { "en": "Apa Itu Efek Dunning-Kruger?", "id": "Merasa Tahu Banyak." },
  { "en": "Bagaimana Cara Belajar Dengan Podcast?", "id": "Dengarkan Saat Beraktivitas." },
  { "en": "Pentingkah Memiliki Rencana Cadangan?", "id": "Mengantisipasi Segala Kemungkinan." },
  { "en": "Bagaimana Cara Belajar Kaligrafi?", "id": "Latihan Garis Dasar." },
  { "en": "Apa Manfaat Mengikuti Kompetisi?", "id": "Menguji Kemampuan Diri." },
  { "en": "Bagaimana Cara Mengatasi Kejenuhan Belajar?", "id": "Ambil Jeda Sehari." },
  { "en": "Perlukah Belajar Sejak Dini?", "id": "Membangun Fondasi Kuat." },
  { "en": "Apa Itu Konsep Ikigai?", "id": "Tujuan Hidup Bahagia." },
  { "en": "Bagaimana Cara Membangun Portofolio?", "id": "Kumpulkan Karya Terbaik." },
  { "en": "Apa Pentingnya Ventilasi Udara?", "id": "Menjaga Suplai Oksigen." },
  { "en": "Bagaimana Cara Mengatasi Ujian Esai?", "id": "Buat Kerangka Jawaban." },
  { "en": "Pentingkah Memiliki Komunitas Belajar?", "id": "Tempat Berbagi Informasi." },
  { "en": "Bagaimana Cara Belajar Fotografi?", "id": "Pahami Segitiga Exposure." },
  { "en": "Apa Itu Impostor Syndrome?", "id": "Merasa Tidak Pantas." },
  { "en": "Bagaimana Cara Belajar Dari Audiobook?", "id": "Tingkatkan Kecepatan Mendengar." },
  { "en": "Apa Manfaat Menjadi Volunteer?", "id": "Menambah Pengalaman Berharga." },
  { "en": "Bagaimana Cara Tetap Update?", "id": "Ikuti Perkembangan Zaman." },
  { "en": "Perlukah Menggunakan Aplikasi Manajemen Tugas?", "id": "Membantu Mengorganisir Pekerjaan." },
  { "en": "Apa Itu Metode Hard Start-Jump To Easy?", "id": "Mulai Dari Tersulit." },
  { "en": "Bagaimana Cara Belajar Tata Bahasa?", "id": "Pahami Aturan Dasarnya." },
  { "en": "Apa Pentingnya Konsistensi Belajar?", "id": "Kunci Utama Keberhasilan." },
  { "en": "Bagaimana Cara Mengatasi Ujian Pilihan Ganda?", "id": "Gunakan Metode Eliminasi." },
  { "en": "Pentingkah Mengelola Keuangan Pribadi?", "id": "Fondasi Masa Depan." },
  { "en": "Apa Itu Hermann Brain Dominance?", "id": "Model Fungsi Otak." },
  { "en": "Bagaimana Cara Belajar Ilmu Politik?", "id": "Baca Berita Internasional." },
  { "en": "Apa Manfaat Belajar Negosiasi?", "id": "Mencapai Kesepakatan Terbaik." },
  { "en": "Bagaimana Cara Mengatasi Gangguan Internal?", "id": "Latih Fokus Pikiran." },
  { "en": "Perlukah Mengatur Notifikasi Gawai?", "id": "Ya, Sangat Perlu." },
  { "en": "Apa Itu The Golden Circle?", "id": "Why, How, What." },
  { "en": "Bagaimana Cara Belajar Animasi?", "id": "Pahami Dua Belas Prinsip." },
  { "en": "Apa Pentingnya Istirahat Mata?", "id": "Gunakan Aturan 20-20-20." },
  { "en": "Bagaimana Cara Mengatasi Hambatan Kreatif?", "id": "Cari Inspirasi Baru." },
  { "en": "Pentingkah Memiliki Pola Tidur Teratur?", "id": "Menjaga Ritme Sirkadian." },
  { "en": "Apa Itu Flow State?", "id": "Kondisi Sangat Fokus." },
  { "en": "Bagaimana Cara Belajar Alat Musik?", "id": "Latihan Skala Nada." },
  { "en": "Apa Manfaat Magang Kerja?", "id": "Pengalaman Dunia Nyata." },
  { "en": "Bagaimana Cara Mengelola Ekspektasi?", "id": "Bersikap Realistis Optimistis." },
  { "en": "Perlukah Belajar Tentang Sejarah Lokal?", "id": "Memahami Jati Diri." },
  { "en": "Apa Itu Bloom's Taxonomy?", "id": "Tingkatan Proses Berpikir." },
  { "en": "Bagaimana Cara Belajar Copywriting?", "id": "Pahami Psikologi Pembaca." },
  { "en": "Apa Pentingnya Empati Dalam Belajar?", "id": "Memahami Sudut Pandang." },
  { "en": "Bagaimana Cara Mengatasi Ujian Open Book?", "id": "Tandai Bagian Penting." },
  { "en": "Pentingkah Memvalidasi Informasi Online?", "id": "Mencegah Berita Hoax." },
  { "en": "Apa Itu Timeboxing Technique?", "id": "Alokasi Waktu Spesifik." },
  { "en": "Bagaimana Cara Belajar Filsafat Stoik?", "id": "Fokus Hal Terkendali." },
  { "en": "Apa Manfaat Belajar Bahasa Daerah?", "id": "Melestarikan Budaya Lokal." },
  { "en": "Bagaimana Cara Menghadapi Dosen?", "id": "Bersikap Sopan Santun." },
  { "en": "Perlukah Membawa Bekal Ke Sekolah?", "id": "Lebih Sehat Hemat." },
  { "en": "Apa Itu Pareto Principle (80/20 Rule)?", "id": "Aturan Prioritas Efektif." },
  { "en": "Bagaimana Cara Belar Seni Peran?", "id": "Latihan Olah Vokal." },
  { "en": "Apa Pentingnya Jaringan Profesional?", "id": "Membuka Peluang Karir." },
  { "en": "Bagaimana Cara Mengatasi Rasa Cemas?", "id": "Fokus Pada Saat Ini." },
  { "en": "Pentingkah Mempelajari Budaya Lain?", "id": "Meningkatkan Toleransi Diri." },
  { "en": "Apa Itu Eat That Frog Technique?", "id": "Kerjakan Tugas Tersulit." },
  { "en": "Bagaimana Cara Belajar Digital Marketing?", "id": "Pahami Konsep SEO." },
  { "en": "Apa Manfaat Belajar Tentang Puisi?", "id": "Mengasah Kepekaan Rasa." },
  { "en": "Bagaimana Cara Mengatur Keuangan Mahasiswa?", "id": "Buat Anggaran Bulanan." },
  { "en": "Perlukah Mematikan Data Seluler?", "id": "Saat Ingin Fokus." },
  { "en": "Apa Itu Learning Management System (LMS)?", "id": "Sistem Manajemen Pembelajaran." },
  { "en": "Bagaimana Cara Belajar Statistika?", "id": "Pahami Konsep Dasarnya." },
  { "en": "Apa Pentingnya Menjaga Kebersihan Diri?", "id": "Mencegah Berbagai Penyakit." },
  { "en": "Bagaimana Cara Mengingat Alur Cerita?", "id": "Buat Peta Alur." },
  { "en": "Pentingkah Mengikuti Seminar Atau Workshop?", "id": "Menambah Ilmu Baru." },
  { "en": "Apa Itu Two-Minute Rule?", "id": "Lakukan Dalam Dua Menit." },
  { "en": "Bagaimana Cara Belajar Videografi?", "id": "Pahami Teknik Komposisi." },
  { "en": "Apa Manfaat Belajar Tentang Astronomi?", "id": "Memahami Alam Semesta." },
  { "en": "Bagaimana Cara Mengatasi Mental Block?", "id": "Lakukan Aktivitas Berbeda." },
  { "en": "Perlukah Menggunakan Dua Monitor Belajar?", "id": "Meningkatkan Produktivitas Kerja." },
  { "en": "Apa Itu The Eisenhower Matrix?", "id": "Matriks Manajemen Waktu." },
  { "en": "Bagaimana Cara Belah Menjadi UI/UX Designer?", "id": "Pahami Kebutuhan Pengguna." },
  { "en": "Apa Pentingnya Menjaga Kontak Mata?", "id": "Menunjukkan Rasa Percaya." },
  { "en": "Bagaimana Cara Mengatasi Konflik Kelompok?", "id": "Cari Solusi Bersama." },
  { "en": "Pentingkah Membaca Instruksi Dengan Teliti?", "id": "Menghindari Kesalahan Fatal." },
  { "en": "Apa Itu Kaizen Philosophy?", "id": "Perbaikan Terus Menerus." },
  { "en": "Bagaimana Cara Belajar Tentang Antropologi?", "id": "Pelajari Budaya Manusia." },
  { "en": "Apa Manfaat Meditasi Untuk Belajar?", "id": "Meningkatkan Konsentrasi Penuh." },
  { "en": "Bagaimana Cara Memilih Jurusan Kuliah?", "id": "Sesuai Minat Bakat." },
  { "en": "Perlukah Memiliki Tempat Belajar Khusus?", "id": "Membentuk Kebiasaan Baik." },
  { "en": "Apa Itu SMART Goals?", "id": "Specific, Measurable, Achievable, Relevant, Time-Bound." },
  { "en": "Bagaimana Cara Belajar Manajemen Proyek?", "id": "Pahami Lima Fase." },
  { "en": "Apa Pentingnya Berpikir Positif?", "id": "Mempengaruhi Hasil Akhir." },
  { "en": "Bagaimana Cara Membuat Presentasi Menarik?", "id": "Gunakan Visualisasi Data." },
  { "en": "Pentingkah Memiliki Asuransi Pendidikan?", "id": "Jaminan Masa Depan." },
  { "en": "Apa Itu OER (Open Educational Resources)?", "id": "Sumber Belajar Terbuka." },
  { "en": "Bagaimana Cara Belajar Tentang Arsitektur?", "id": "Amati Bangunan Sekitar." },
  { "en": "Apa Manfaat Menulis Tangan?", "id": "Merangsang Kinerja Otak." },
  { "en": "Bagaimana Cara Memberi Kritik Membangun?", "id": "Sampaikan Dengan Sopan." },
  { "en": "Perlukah Belajar Coding Sejak Kecil?", "id": "Melatih Logika Berpikir." },
  { "en": "Apa Itu MOOC (Massive Open Online Course)?", "id": "Kursus Online Massal." },
  { "en": "Bagaimana Cara Mengatasi Ujian Praktik?", "id": "Perbanyak Latihan Simulasi." },
  { "en": "Apa Itu Zettelkasten Method?", "id": "Metode Catatan Terhubung." },
  { "en": "Bagaimana Cara Membaca Jurnal Ilmiah?", "id": "Baca Abstrak Terlebih Dahulu." },
  { "en": "Perlukah Melakukan Brain Dumping?", "id": "Mengosongkan Beban Pikiran." },
  { "en": "Apa Manfaat Belajar Di Luar Ruangan?", "id": "Mendapat Udara Segar." },
  { "en": "Bagaimana Cara Menggunakan AI Untuk Belajar?", "id": "Sebagai Partner Diskusi." },
  { "en": "Apa Itu Confirmation Bias?", "id": "Mencari Pembenaran Pendapat." },
  { "en": "Bagaimana Cara Memilih Topik Skripsi?", "id": "Sesuai Minat Mendalam." },
  { "en": "Pentingkah Membangun Jaringan (Networking)?", "id": "Membuka Peluang Baru." },
  { "en": "Apa Manfaat Jalan Kaki Pagi?", "id": "Meningkatkan Mood Belajar." },
  { "en": "Bagaimana Cara Belajar Dari Kegagalan?", "id": "Ambil Pelajaran Berharga." },
  { "en": "Apa Itu Metode Pencatatan Split Page?", "id": "Bagi Halaman Dua." },
  { "en": "Bagaimana Cara Mengatasi Distraksi Eksternal?", "id": "Gunakan Peredam Suara." },
  { "en": "Perlukah Belajar Tentang Kesehatan Finansial?", "id": "Bekal Untuk Masa Depan." },
  { "en": "Apa Manfaat Menjadi Pembelajar Seumur Hidup?", "id": "Tetap Relevan Zaman." },
  { "en": "Bagaimana Cara Menulis Daftar Pustaka?", "id": "Gunakan Gaya Sitasi." },
  { "en": "Apa Itu Efek Plasebo Dalam Belajar?", "id": "Sugesti Positif Membantu." },
  { "en": "Bagaimana Cara Belajar Tentang Antariksa?", "id": "Kunjungi Planetarium Terdekat." },
  { "en": "Pentingkah Memiliki Rencana Karir?", "id": "Memberi Arah Jelas." },
  { "en": "Bagaimana Cara Belajar Menjadi Pemimpin?", "id": "Ambil Tanggung Jawab." },
  { "en": "Apa Manfaat Belajar Kaligrafi Jepang?", "id": "Melatih Fokus Kesabaran." },
  { "en": "Bagaimana Cara Mengatasi Kelelahan Digital?", "id": "Batasi Waktu Layar." },
  { "en": "Perlukah Mengajarkan Anak Tentang Uang?", "id": "Ya, Sejak Dini." },
  { "en": "Apa Itu Deliberate Practice?", "id": "Latihan Sengaja Terstruktur." },
  { "en": "Bagaimana Cara Belajar Bahasa Pemrograman Python?", "id": "Pahami Sintaks Dasarnya." },
  { "en": "Apa Pentingnya Berpikir Analitis?", "id": "Memecahkan Masalah Kompleks." },
  { "en": "Bagaimana Cara Mengingat Nama Orang?", "id": "Ulangi Namanya Kembali." },
  { "en": "Pentingkah Mempelajari Bahasa Tubuh?", "id": "Memahami Komunikasi Nonverbal." },
  { "en": "Apa Itu Ultralearning Project?", "id": "Proyek Belajar Intensif." },
  { "en": "Bagaimana Cara Belajar Tentang Investasi Kripto?", "id": "Pahami Risikonya Dahulu." },
  { "en": "Apa Manfaat Belajar Sejarah Seni?", "id": "Memahami Konteks Budaya." },
  { "en": "Bagaimana Cara Mengelola Stres Ujian?", "id": "Persiapkan Diri Matang." },
  { "en": "Perlukah Menggunakan Penyangga Buku?", "id": "Menjaga Jarak Baca." },
  { "en": "Apa Itu Availability Heuristic?", "id": "Mengandalkan Informasi Mudah." },
  { "en": "Bagaimana Cara Belajar Menjadi Ilustrator?", "id": "Gambar Setiap Hari." },
  { "en": "Apa Pentingnya Keterampilan Pemecahan Masalah?", "id": "Dibutuhkan Dunia Kerja." },
  { "en": "Bagaimana Cara Mengatasi Perasaan Terbebani?", "id": "Fokus Satu Tugas." },
  { "en": "Pentingkah Memahami Perbedaan Budaya?", "id": "Menghindari Salah Paham." },
  { "en": "Apa Itu Peer Instruction?", "id": "Belajar Dari Teman." },
  { "en": "Bagaimana Cara Belajar Membuat Website?", "id": "Pelajari HTML CSS Javascript." },
  { "en": "Apa Manfaat Belajar Origami?", "id": "Meningkatkan Keterampilan Motorik." },
  { "en": "Bagaimana Cara Membangun Kebiasaan Membaca?", "id": "Mulai Lima Belas Menit." },
  { "en": "Perlukah Menggunakan Lampu Belajar?", "id": "Fokuskan Cahaya Membaca." },
  { "en": "Apa Itu Anchoring Bias?", "id": "Terpaku Informasi Pertama." },
  { "en": "Bagaimana Cara Belajar Tentang Machine Learning?", "id": "Pahami Konsep Algoritmanya." },
  { "en": "Apa Pentingnya Keseimbangan Hidup Kerja?", "id": "Menjaga Kesehatan Mental." },
  { "en": "Bagaimana Cara Mengatasi Ketidakpastian?", "id": "Fokus Pada Prosesnya." },
  { "en": "Pentingkah Melakukan Refleksi Diri?", "id": "Evaluasi Kekurangan Kelebihan." },
  { "en": "Apa Itu Synesthesia Dalam Belajar?", "id": "Menggabungkan Indra Berbeda." },
  { "en": "Bagaimana Cara Belajar Bahasa Mandarin?", "id": "Pelajari Nada Dasarnya." },
  { "en": "Apa Manfaat Menjadi Anggota Perpustakaan?", "id": "Akses Buku Gratis." },
  { "en": "Bagaimana Cara Mengelola Proyek Kelompok?", "id": "Gunakan Alat Kolaborasi." },
  { "en": "Perlukah Membersihkan Ruang Belajar Rutin?", "id": "Lingkungan Bersih Nyaman." },
  { "en": "Apa Itu Hindsight Bias?", "id": "Merasa Sudah Tahu." },
  { "en": "Bagaimana Cara Belajar Mengedit Video?", "id": "Pelajari Perangkat Lunaknya." },
  { "en": "Apa Pentingnya Beradaptasi Dengan Perubahan?", "id": "Kunci Bertahan Hidup." },
  { "en": "Bagaimana Cara Memilih Kursus Yang Tepat?", "id": "Sesuaikan Dengan Tujuan." },
  { "en": "Pentingkah Mengakui Kesalahan Diri?", "id": "Langkah Awal Perbaikan." },
  { "en": "Apa Itu Mental Models?", "id": "Kerangka Berpikir Manusia." },
  { "en": "Bagaimana Cara Belajar Mengelola Waktu?", "id": "Catat Semua Aktivitas." },
  { "en": "Apa Manfaat Belajar Menjahit?", "id": "Membuat Pakaian Sendiri." },
  { "en": "Bagaimana Cara Membangun Argumen Kuat?", "id": "Sajikan Data Fakta." },
  { "en": "Perlukah Sarapan Dengan Menu Sehat?", "id": "Nutrisi Awal Hari." },
  { "en": "Apa Itu Bandwagon Effect?", "id": "Mengikuti Tren Populer." },
  { "en": "Bagaimana Cara Belajar Tentang Blockchain?", "id": "Pahami Konsep Desentralisasi." },
  { "en": "Apa Pentingnya Komunikasi Efektif?", "id": "Menghindari Miskomunikasi Fatal." },
  { "en": "Bagaimana Cara Mengatasi Kritikan Pedas?", "id": "Ambil Sisi Positifnya." },
  { "en": "Pentingkah Memiliki Lingkaran Pertemanan Positif?", "id": "Saling Mendukung Satu Sama Lain." },
  { "en": "Apa Itu First Principles Thinking?", "id": "Berpikir Dari Dasar." },
  { "en": "Bagaimana Cara Belajar Tentang Data Science?", "id": "Kuasai Statistika Pemrograman." },
  { "en": "Apa Manfaat Belajar Berkebun?", "id": "Menghilangkan Stres Pikiran." },
  { "en": "Bagaimana Cara Membuat Rencana Studi?", "id": "Tentukan Target Mingguan." },
  { "en": "Perlukah Minum Cukup Air Putih?", "id": "Mencegah Dehidrasi Otak." },
  { "en": "Apa Itu Survivorship Bias?", "id": "Fokus Pada Keberhasilan." },
  { "en": "Bagaimana Cara Belajar Menjadi Podcaster?", "id": "Siapkan Topik Menarik." },
  { "en": "Apa Pentingnya Keberanian Mengambil Risiko?", "id": "Membuka Peluang Besar." },
  { "en": "Bagaimana Cara Menemukan Gaya Belajar Unik?", "id": "Eksperimen Berbagai Cara." },
  { "en": "Pentingkah Mengapresiasi Usaha Orang Lain?", "id": "Membangun Hubungan Baik." },
  { "en": "Apa Itu Circle of Competence?", "id": "Lingkaran Kompetensi Diri." },
  { "en": "Bagaimana Cara Belajar Tentang User Experience?", "id": "Posisikan Diri Pengguna." },
  { "en": "Apa Manfaat Mengikuti Organisasi Mahasiswa?", "id": "Mengembangkan Soft Skills." },
  { "en": "Bagaimana Cara Menjaga Motivasi Jangka Panjang?", "id": "Visualisasikan Hasil Akhir." },
  { "en": "Perlukah Melakukan Pemanasan Otak?", "id": "Siapkan Diri Belajar." },
  { "en": "Apa Itu Occam's Razor?", "id": "Penjelasan Paling Sederhana." },
  { "en": "Bagaimana Cara Belajar Tentang Artificial Intelligence?", "id": "Pahami Logika Dasarnya." },
  { "en": "Apa Pentingnya Meminta Bantuan?", "id": "Tanda Kekuatan Diri." },
  { "en": "Bagaimana Cara Mengatasi Ketakutan Gagal?", "id": "Gagal Itu Proses." },
  { "en": "Pentingkah Membangun Personal Branding?", "id": "Meningkatkan Nilai Diri." },
  { "en": "Apa Itu Inversion Mental Model?", "id": "Berpikir Secara Terbalik." },
  { "en": "Bagaimana Cara Belajar Bahasa Isyarat Amerika?", "id": "Pelajari Alfabet Dasarnya." },
  { "en": "Apa Manfaat Belajar Tentang Mitologi?", "id": "Memahami Budaya Kuno." },
  { "en": "Bagaimana Cara Memilih Buku Yang Bagus?", "id": "Baca Ulasan Pembaca." },
  { "en": "Perlukah Menjauh Dari Lingkungan Toksik?", "id": "Ya, Demi Kewarasan." },
  { "en": "Apa Itu Hanlon's Razor?", "id": "Jangan Asumsikan Niat Buruk." },
  { "en": "Apa Itu Neuroplastisitas Otak?", "id": "Kemampuan Otak Berubah." },
  { "en": "Bagaimana Peran Dopamin Dalam Belajar?", "id": "Meningkatkan Motivasi Belajar." },
  { "en": "Perlukah Menggunakan Kode Warna Catatan?", "id": "Membantu Mengingat Informasi." },
  { "en": "Apa Itu Belajar Interdisipliner?", "id": "Menggabungkan Berbagai Bidang." },
  { "en": "Bagaimana Cara Mengelola Emosi?", "id": "Latih Kecerdasan Emosional." },
  { "en": "Apa Suhu Ruangan Ideal Belajar?", "id": "Sekitar 20-25 Derajat Celcius." },
  { "en": "Bagaimana Cara Belajar Keterampilan Baru?", "id": "Pecah Menjadi Bagian Kecil." },
  { "en": "Pentingkah Belajar Tentang Etiket Email?", "id": "Cerminan Profesionalisme Diri." },
  { "en": "Apa Itu Second Brain?", "id": "Sistem Pengetahuan Eksternal." },
  { "en": "Bagaimana Cara Mengatasi Information Overload?", "id": "Filter Informasi Penting." },
  { "en": "Apa Manfaat Tidur Siang Singkat?", "id": "Meningkatkan Kewaspadaan Kognitif." },
  { "en": "Bagaimana Cara Menggunakan Google Scholar?", "id": "Cari Jurnal Ilmiah." },
  { "en": "Apa Itu The Generation Effect?", "id": "Mengingat Buatan Sendiri." },
  { "en": "Pentingkah Memiliki Tujuan Pembelajaran?", "id": "Memberi Fokus Jelas." },
  { "en": "Bagaimana Cara Belajar Dari Dokumenter?", "id": "Catat Poin-Poin Kunci." },
  { "en": "Apa Peran Asam Lemak Omega-3?", "id": "Menjaga Kesehatan Otak." },
  { "en": "Bagaimana Cara Mengatasi Kecemasan Sosial?", "id": "Latih Interaksi Sosial." },
  { "en": "Perlukah Belajar Tentang Pajak Pribadi?", "id": "Kewajiban Warga Negara." },
  { "en": "Apa Itu Efek Spasi (Spacing Effect)?", "id": "Belajar Dengan Jeda." },
  { "en": "Bagaimana Cara Menjadi Pendengar Aktif?", "id": "Fokus Pada Pembicara." },
  { "en": "Apa Manfaat Menulis Tangan Cepat?", "id": "Mencatat Informasi Lengkap." },
  { "en": "Bagaimana Cara Mengatur Kecepatan Membaca?", "id": "Sesuaikan Dengan Materi." },
  { "en": "Pentingkah Berpakaian Rapi Saat Belajar?", "id": "Meningkatkan Mood Belajar." },
  { "en": "Apa Itu Teori Multiple Intelligences?", "id": "Kecerdasan Manusia Beragam." },
  { "en": "Bagaimana Cara Belajar Tentang Pasar Modal?", "id": "Pahami Risiko Instrumen." },
  { "en": "Apa Pentingnya Kemampuan Presentasi?", "id": "Menyampaikan Ide Jelas." },
  { "en": "Bagaimana Cara Membuat Rangkuman Efektif?", "id": "Gunakan Bahasa Sendiri." },
  { "en": "Perlukah Membuat Akronim Untuk Menghafal?", "id": "Sangat Membantu Sekali." },
  { "en": "Apa Itu The Testing Effect?", "id": "Ujian Meningkatkan Memori." },
  { "en": "Bagaimana Cara Belajar Sejarah Keluarga?", "id": "Wawancarai Anggota Keluarga." },
  { "en": "Apa Manfaat Belajar Tentang Mitos?", "id": "Memahami Kepercayaan Kuno." },
  { "en": "Bagaimana Cara Mengatasi Kebiasaan Multitasking?", "id": "Fokus Satu Hal." },
  { "en": "Pentingkah Memiliki Rencana Belajar Harian?", "id": "Membuat Hari Produktif." },
  { "en": "Apa Itu Cognitive Load Theory?", "id": "Beban Kognitif Otak." },
  { "en": "Bagaimana Cara Belajar Bahasa Sansekerta?", "id": "Pelajari Aksara Dasarnya." },
  { "en": "Apa Pentingnya Memahami Hak Cipta?", "id": "Menghargai Karya Orang." },
  { "en": "Bagaimana Cara Mengatasi Kesulitan Memulai?", "id": "Gunakan Aturan 5 Menit." },
  { "en": "Perlukah Mengatur Kecerahan Layar Gawai?", "id": "Menjaga Kesehatan Mata." },
  { "en": "Apa Itu Metacognition (Metakognisi)?", "id": "Berpikir Tentang Berpikir." },
  { "en": "Bagaimana Cara Belajar Tentang Botani?", "id": "Identifikasi Tumbuhan Sekitar." },
  { "en": "Apa Manfaat Belajar Di Kafe?", "id": "Efek Kafein Kebisingan." },
  { "en": "Bagaimana Cara Membangun Kebiasaan Baik?", "id": "Mulai Dari Terkecil." },
  { "en": "Pentingkah Melakukan Review Materi Belajar?", "id": "Memperkuat Ingatan Jangka Panjang." },
  { "en": "Apa Itu Transfer of Learning?", "id": "Aplikasi Pengetahuan Lama." },
  { "en": "Bagaimana Cara Belajar Tentang Oseanografi?", "id": "Pelajari Ekosistem Laut." },
  { "en": "Apa Pentingnya Literasi Media?", "id": "Membedakan Fakta Opini." },
  { "en": "Bagaimana Cara Mengatasi Rasa Takut Bertanya?", "id": "Tidak Ada Pertanyaan Bodoh." },
  { "en": "Perlukah Menggunakan Headphone Peredam Bising?", "id": "Membantu Fokus Penuh." },
  { "en": "Apa Itu Long-Term Potentiation (LTP)?", "id": "Penguatan Koneksi Saraf." },
  { "en": "Bagaimana Cara Belajar Tentang Tipografi?", "id": "Kenali Jenis-Jenis Huruf." },
  { "en": "Apa Manfaat Membaca Fiksi Ilmiah?", "id": "Merangsang Imajinasi Kreatif." },
  { "en": "Bagaimana Cara Memilih Lingkungan Belajar?", "id": "Pilih Tempat Tenang." },
  { "en": "Pentingkah Memiliki Sikap Terbuka?", "id": "Menerima Ide-Ide Baru." },
  { "en": "Apa Itu VAK Learning Styles?", "id": "Visual, Auditory, Kinesthetic." },
  { "en": "Bagaimana Cara Belajar Tentang Anatomi?", "id": "Gunakan Model Tiga Dimensi." },
  { "en": "Apa Pentingnya Mengelola Waktu Istirahat?", "id": "Mencegah Kelelahan Mental." },
  { "en": "Bagaimana Cara Membuat Tujuan Realistis?", "id": "Ukur Kemampuan Diri." },
  { "en": "Perlukah Menggunakan Kalender Dinding?", "id": "Melihat Gambaran Besar." },
  { "en": "Apa Itu Declarative Knowledge?", "id": "Pengetahuan Tentang Fakta." },
  { "en": "Bagaimana Cara Belajar Tentang Zoologi?", "id": "Kunjungi Kebun Binatang." },
  { "en": "Apa Manfaat Belajar Tentang Gizi?", "id": "Memilih Makanan Sehat." },
  { "en": "Bagaimana Cara Mengatasi Perfeksionisme Negatif?", "id": "Hargai Proses Belajar." },
  { "en": "Pentingkah Memiliki Ruang Kerja Terorganisir?", "id": "Meningkatkan Efisiensi Kerja." },
  { "en": "Apa Itu Procedural Knowledge?", "id": "Pengetahuan Cara Melakukan." },
  { "en": "Bagaimana Cara Belajar Tentang Geologi?", "id": "Pelajari Jenis Batuan." },
  { "en": "Apa Pentingnya Mengambil Risiko Cerdas?", "id": "Mendorong Pertumbuhan Pribadi." },
  { "en": "Bagaimana Cara Mengatasi Ketakutan Berbicara?", "id": "Persiapkan Materi Matang." },
  { "en": "Perlukah Memisahkan Area Kerja Dan Istirahat?", "id": "Menjaga Keseimbangan Hidup." },
  { "en": "Apa Itu The Principle of Association?", "id": "Menghubungkan Ide-Ide." },
  { "en": "Bagaimana Cara Belajar Tentang Meteorologi?", "id": "Amati Pola Cuaca." },
  { "en": "Apa Manfaat Belajar Seni Musik Klasik?", "id": "Meningkatkan Konsentrasi Otak." },
  { "en": "Bagaimana Cara Menghindari Plagiarisme?", "id": "Sebutkan Sumber Aslinya." },
  { "en": "Pentingkah Memiliki Waktu Untuk Hobi?", "id": "Menyegarkan Pikiran Kembali." },
  { "en": "Apa Itu The Primacy Effect?", "id": "Mengingat Informasi Awal." },
  { "en": "Bagaimana Cara Belajar Tentang Kriptografi?", "id": "Pahami Konsep Enkripsi." },
  { "en": "Apa Pentingnya Keterampilan Interpersonal?", "id": "Membangun Hubungan Positif." },
  { "en": "Bagaimana Cara Mengatasi Penolakan?", "id": "Jangan Ambil Hati." },
  { "en": "Perlukah Menggunakan Metode Belajar Gamifikasi?", "id": "Membuat Belajar Menyenangkan." },
  { "en": "Apa Itu The Recency Effect?", "id": "Mengingat Informasi Akhir." },
  { "en": "Bagaimana Cara Belajar Tentang Mikrobiologi?", "id": "Gunakan Mikroskop Sederhana." },
  { "en": "Apa Manfaat Belajar Tentang Hukum Bisnis?", "id": "Melindungi Usaha Anda." },
  { "en": "Bagaimana Cara Mengelola Prioritas Tugas?", "id": "Gunakan Matriks Penting Mendesak." },
  { "en": "Pentingkah Melatih Kesabaran Diri?", "id": "Proses Belajar Butuh Waktu." },
  { "en": "Apa Itu Mnemonic Peg System?", "id": "Sistem Pasak Ingatan." },
  { "en": "Bagaimana Cara Belajar Tentang Farmakologi?", "id": "Pahami Klasifikasi Obat." },
  { "en": "Apa Pentingnya Pola Pikir Maju?", "id": "Melihat Peluang Baru." },
  { "en": "Bagaimana Cara Mengatasi Kritik Diri?", "id": "Jadilah Teman Terbaikmu." },
  { "en": "Perlukah Belajar Sambil Berdiri?", "id": "Meningkatkan Aliran Darah." },
  { "en": "Apa Itu Chunking Dalam Psikologi?", "id": "Mengelompokkan Informasi Terkait." },
  { "en": "Bagaimana Cara Belajar Tentang Etnografi?", "id": "Pelajari Kelompok Budaya." },
  { "en": "Apa Manfaat Olahraga Aerobik?", "id": "Meningkatkan Kesehatan Jantung." },
  { "en": "Bagaimana Cara Membangun Kepercayaan Diri?", "id": "Rayakan Kemenangan Kecil." },
  { "en": "Pentingkah Memahami Gaya Komunikasi Orang?", "id": "Menghindari Miskomunikasi Fatal." },
  { "en": "Apa Itu Keyword Mnemonic?", "id": "Mnemonik Kata Kunci." },
  { "en": "Bagaimana Cara Belajar Tentang Patologi?", "id": "Pelajari Proses Penyakit." },
  { "en": "Apa Pentingnya Ketahanan Mental?", "id": "Menghadapi Tantangan Hidup." },
  { "en": "Bagaimana Cara Mengatasi Stres Finansial?", "id": "Buat Rencana Keuangan." },
  { "en": "Apa Itu Teori Belajar Konstruktivisme?", "id": "Membangun Pengetahuan Sendiri." },
  { "en": "Apa Itu Efek Zeigarnik?", "id": "Mengingat Tugas Tertunda." },
  { "en": "Bagaimana Cara Menulis Tinjauan Pustaka?", "id": "Sintesis Penelitian Terdahulu." },
  { "en": "Apa Manfaat Latihan HIIT?", "id": "Meningkatkan Kesehatan Kardiovaskular." },
  { "en": "Perlukah Menggunakan Aplikasi Anki?", "id": "Sangat Efektif Sekali." },
  { "en": "Apa Itu Cognitive Dissonance?", "id": "Ketidaknyamanan Pikiran Batin." },
  { "en": "Bagaimana Kualitas Udara Mempengaruhi Belajar?", "id": "Pengaruhnya Sangat Besar." },
  { "en": "Apa Pentingnya Berpikir Kritis?", "id": "Mengevaluasi Informasi Akurat." },
  { "en": "Bagaimana Cara Belajar Menggunakan Studi Kasus?", "id": "Analisis Masalahnya Mendalam." },
  { "en": "Perlukah Menggunakan Manajer Sitasi?", "id": "Memudahkan Penulisan Akademis." },
  { "en": "Apa Itu Teori Belajar Connectivism?", "id": "Belajar Melalui Jaringan." },
  { "en": "Bagaimana Cara Mempersiapkan Presentasi Ilmiah?", "id": "Fokus Pada Data." },
  { "en": "Apa Manfaat Latihan Yoga?", "id": "Meningkatkan Fleksibilitas Fokus." },
  { "en": "Bagaimana Cara Mengatasi Ujian Komprehensif?", "id": "Pahami Gambaran Besarnya." },
  { "en": "Apa Itu Scaffolding Dalam Pendidikan?", "id": "Bantuan Belajar Bertahap." },
  { "en": "Pentingkah Memiliki Personal Learning Network?", "id": "Jaringan Belajar Pribadi." },
  { "en": "Bagaimana Cara Mengkritik Sebuah Argumen?", "id": "Cari Kelemahan Logikanya." },
  { "en": "Apa Manfaat Mengkonsumsi Dark Chocolate?", "id": "Meningkatkan Fungsi Kognitif." },
  { "en": "Bagaimana Cara Menghadapi Sesi Tanya Jawab?", "id": "Jawab Dengan Percaya Diri." },
  { "en": "Apa Itu Teori Belajar Behaviorisme?", "id": "Belajar Dari Lingkungan." },
  { "en": "Perlukah Melakukan Peer Review?", "id": "Mendapat Umpan Balik." },
  { "en": "Bagaimana Cara Mengatur Workspace Digital?", "id": "Organisir File Folder." },
  { "en": "Apa Manfaat Teh Hijau?", "id": "Mengandung Antioksidan Tinggi." },
  { "en": "Bagaimana Cara Menulis Abstrak Penelitian?", "id": "Rangkuman Singkat Padat." },
  { "en": "Apa Itu Zone of Proximal Development (ZPD)?", "id": "Area Perkembangan Potensial." },
  { "en": "Pentingkah Melakukan Self-Correction?", "id": "Memperbaiki Kesalahan Sendiri." },
  { "en": "Bagaimana Cara Membuat Mind Palace?", "id": "Teknik Mengingat Ruang." },
  { "en": "Apa Manfaat Makan Buah Berry?", "id": "Meningkatkan Memori Otak." },
  { "en": "Bagaimana Cara Menghindari Logical Fallacy?", "id": "Pahami Kesalahan Berpikir." },
  { "en": "Apa Itu Teori Belajar Kognitivisme?", "id": "Proses Mental Internal." },
  { "en": "Perlukah Mencari Mentor Akademik?", "id": "Untuk Bimbingan Karir." },
  { "en": "Bagaimana Cara Menggunakan Metode SQ4R?", "id": "Survey, Question, Read, Reflect, Recite, Review." },
  { "en": "Apa Manfaat Kacang-Kacangan Bagi Otak?", "id": "Sumber Vitamin E." },
  { "en": "Bagaimana Cara Mempersiapkan Debat Efektif?", "id": "Kumpulkan Bukti Kuat." },
  { "en": "Apa Itu Experiential Learning?", "id": "Belajar Dari Pengalaman." },
  { "en": "Pentingkah Memiliki Jadwal Tidur Konsisten?", "id": "Sangat Penting Sekali." },
  { "en": "Bagaimana Cara Menggunakan Teknik Sketchnoting?", "id": "Mencatat Dengan Visual." },
  { "en": "Apa Manfaat Mengkonsumsi Telur?", "id": "Sumber Kolin Terbaik." },
  { "en": "Bagaimana Cara Mengembangkan Keterampilan Riset?", "id": "Latihan Secara Teratur." },
  { "en": "Apa Itu Andragogy (Andragogi)?", "id": "Pendidikan Orang Dewasa." },
  { "en": "Perlukah Membaca Biografi Orang Sukses?", "id": "Belajar Dari Kisahnya." },
  { "en": "Bagaimana Cara Menggunakan Aplikasi Trello?", "id": "Mengelola Proyek Tugas." },
  { "en": "Apa Manfaat Sayuran Hijau Daun?", "id": "Menjaga Kesehatan Kognitif." },
  { "en": "Bagaimana Cara Mengidentifikasi Sumber Kredibel?", "id": "Periksa Reputasi Penulis." },
  { "en": "Apa Itu Heutagogy (Heutagogi)?", "id": "Pembelajaran Mandiri Penuh." },
  { "en": "Pentingkah Mempelajari Keterampilan Negosiasi?", "id": "Sangat Berguna Hidup." },
  { "en": "Bagaimana Cara Menggunakan Metode Bullet Journal?", "id": "Sistem Perencanaan Fleksibel." },
  { "en": "Apa Manfaat Ikan Berlemak?", "id": "Kaya Akan Omega-3." },
  { "en": "Bagaimana Cara Menulis Esai Argumentatif?", "id": "Sajikan Argumen Seimbang." },
  { "en": "Apa Itu The Forgetting Curve?", "id": "Kurva Melupakan Informasi." },
  { "en": "Perlukah Melakukan Digital Detox?", "id": "Mengistirahatkan Otak Pikiran." },
  { "en": "Bagaimana Cara Menggunakan Aplikasi Notion?", "id": "Ruang Kerja Terpadu." },
  { "en": "Apa Manfaat Biji Labu?", "id": "Kaya Akan Magnesium." },
  { "en": "Bagaimana Cara Menulis Esai Komparatif?", "id": "Bandingkan Dua Subjek." },
  { "en": "Apa Itu Desirable Difficulty?", "id": "Tantangan Belajar Bermanfaat." },
  { "en": "Pentingkah Memiliki Integritas Akademik?", "id": "Menjunjung Tinggi Kejujuran." },
  { "en": "Bagaimana Cara Memparafrase Dengan Benar?", "id": "Ubah Struktur Kalimat." },
  { "en": "Apa Manfaat Kunyit Untuk Otak?", "id": "Memiliki Efek Anti-Inflamasi." },
  { "en": "Bagaimana Cara Membangun Pola Pikir Pembelajar?", "id": "Selalu Ingin Tahu." },
  { "en": "Apa Itu Active Reading Strategies?", "id": "Strategi Membaca Aktif." },
  { "en": "Perlukah Mengatur Suhu Warna Layar?", "id": "Mengurangi Ketegangan Mata." },
  { "en": "Bagaimana Cara Menggunakan Metode KWL?", "id": "Know, Want, Learned." },
  { "en": "Apa Manfaat Mendengarkan White Noise?", "id": "Menyamarkan Suara Mengganggu." },
  { "en": "Bagaimana Cara Menulis Laporan Laboratorium?", "id": "Ikuti Format Standar." },
  { "en": "Apa Itu Self-Efficacy (Efikasi Diri)?", "id": "Keyakinan Kemampuan Diri." },
  { "en": "Pentingkah Memahami Peran Emosi?", "id": "Emosi Mempengaruhi Belajar." },
  { "en": "Bagaimana Cara Menggunakan Google Keep?", "id": "Untuk Catatan Cepat." },
  { "en": "Apa Manfaat Meditasi Mindfulness?", "id": "Meningkatkan Kesadaran Penuh." },
  { "en": "Bagaimana Cara Menulis Esai Naratif?", "id": "Ceritakan Sebuah Kisah." },
  { "en": "Apa Itu Schema Theory?", "id": "Struktur Pengetahuan Otak." },
  { "en": "Perlukah Belajar Di Tempat Berbeda?", "id": "Meningkatkan Retensi Memori." },
  { "en": "Bagaimana Cara Menggunakan Aplikasi Evernote?", "id": "Mengorganisir Catatan Digital." },
  { "en": "Apa Manfaat Mendengarkan Musik Lo-Fi?", "id": "Menciptakan Suasana Tenang." },
  { "en": "Bagaimana Cara Menulis Laporan Bisnis?", "id": "Sajikan Data Objektif." },
  { "en": "Apa Itu Intrinsic Motivation?", "id": "Motivasi Dari Dalam." },
  { "en": "Pentingkah Memiliki Waktu Refleksi?", "id": "Memproses Informasi Belajar." },
  { "en": "Bagaimana Cara Menggunakan Papan Tulis?", "id": "Visualisasikan Ide-Ide." },
  { "en": "Apa Manfaat Tidur Yang Berkualitas?", "id": "Konsolidasi Memori Otak." },
  { "en": "Bagaimana Cara Menulis Resume Efektif?", "id": "Tonjolkan Pencapaian Kunci." },
  { "en": "Apa Itu Extrinsic Motivation?", "id": "Motivasi Dari Luar." },
  { "en": "Perlukah Mempelajari Keterampilan Public Speaking?", "id": "Meningkatkan Rasa Percaya Diri." },
  { "en": "Bagaimana Cara Menggunakan Post-It Notes?", "id": "Pengingat Visual Cepat." },
  { "en": "Apa Manfaat Cahaya Pagi Hari?", "id": "Mengatur Jam Biologis." },
  { "en": "Bagaimana Cara Menulis Surat Lamaran Kerja?", "id": "Sesuaikan Dengan Posisi." },
  { "en": "Apa Itu The Matthew Effect?", "id": "Keuntungan Akumulatif Belajar." },
  { "en": "Pentingkah Mengembangkan Ketekunan (Grit)?", "id": "Kunci Sukses Jangka Panjang." },
  { "en": "Bagaimana Cara Melakukan Brainstorming Efektif?", "id": "Tulis Semua Ide." },
  { "en": "Apa Manfaat Hidrasi Yang Cukup?", "id": "Menjaga Fungsi Otak." },
  { "en": "Bagaimana Cara Menghadapi Wawancara Kerja?", "id": "Lakukan Riset Perusahaan." },
  { "en": "Apa Itu Learned Helplessness?", "id": "Merasa Pasrah Tak Berdaya." },
  { "en": "Perlukah Memiliki Akun LinkedIn?", "id": "Jaringan Profesional Online." },
  { "en": "Bagaimana Cara Membuat Peta Konsep Digital?", "id": "Gunakan Aplikasi Khusus." },
  { "en": "Apa Manfaat Olahraga Ringan?", "id": "Melancarkan Peredaran Darah." },
  { "en": "Bagaimana Cara Mengembangkan Kreativitas?", "id": "Coba Hal-Hal Baru." },
  { "en": "Apa Itu The Pygmalion Effect?", "id": "Ekspektasi Mempengaruhi Hasil." },
  { "en": "Apa Itu Systems Thinking?", "id": "Memahami Hubungan Kompleks." },
  { "en": "Bagaimana Stoikisme Membantu Belajar?", "id": "Fokus Hal Terkendali." },
  { "en": "Perlukah Menciptakan Psychological Safety?", "id": "Aman Untuk Gagal." },
  { "en": "Apa Manfaat Cahaya Biru?", "id": "Meningkatkan Kewaspadaan Siang." },
  { "en": "Bagaimana Cara Melacak Waktu Belajar?", "id": "Gunakan Aplikasi Pelacak." },
  { "en": "Apa Itu The Golem Effect?", "id": "Ekspektasi Rendah Menurunkan." },
  { "en": "Pentingkah Memahami Kekayaan Intelektual?", "id": "Menghargai Karya Cipta." },
  { "en": "Bagaimana Cara Melatih Kemampuan Adaptasi?", "id": "Keluar Zona Nyaman." },
  { "en": "Apa Itu Binaural Beats?", "id": "Frekuensi Suara Terapeutik." },
  { "en": "Bagaimana Cara Menggunakan Teknik Loci?", "id": "Visualisasikan Perjalanan Mental." },
  { "en": "Apa Itu Teori Belajar Humanisme?", "id": "Fokus Potensi Individu." },
  { "en": "Bagaimana Cara Memberikan Umpan Balik?", "id": "Spesifik Dan Membangun." },
  { "en": "Apa Manfaat Puasa Intermiten?", "id": "Meningkatkan Kejernihan Mental." },
  { "en": "Bagaimana Cara Membangun Kebiasaan Atomik?", "id": "Mulai Dari Yang Kecil." },
  { "en": "Apa Itu Vicarious Learning?", "id": "Belajar Dari Pengamatan." },
  { "en": "Pentingkah Memiliki Jurnal Syukur?", "id": "Meningkatkan Kesejahteraan Mental." },
  { "en": "Bagaimana Cara Menggunakan Teknik Storytelling?", "id": "Membuat Materi Menarik." },
  { "en": "Apa Manfaat Air Alkali?", "id": "Menjaga Keseimbangan pH." },
  { "en": "Bagaimana Cara Menemukan Kelemahan Diri?", "id": "Minta Umpan Balik." },
  { "en": "Apa Itu Transformative Learning?", "id": "Perubahan Perspektif Mendalam." },
  { "en": "Perlukah Mempelajari Keterampilan Finansial?", "id": "Penting Untuk Masa Depan." },
  { "en": "Bagaimana Cara Menggunakan Teknik Jigsaw?", "id": "Metode Belajar Kelompok." },
  { "en": "Apa Manfaat Aroma Peppermint?", "id": "Meningkatkan Memori Energi." },
  { "en": "Bagaimana Cara Menulis Tujuan Pembelajaran?", "id": "Spesifik, Terukur, Relevan." },
  { "en": "Apa Itu Observational Learning?", "id": "Belajar Dengan Mengamati." },
  { "en": "Pentingkah Memiliki Role Model?", "id": "Sumber Inspirasi Positif." },
  { "en": "Bagaimana Cara Mengingat Daftar Belanja?", "id": "Gunakan Metode Pegword." },
  { "en": "Apa Manfaat Aroma Rosemary?", "id": "Meningkatkan Konsentrasi Otak." },
  { "en": "Bagaimana Cara Mengatasi Hambatan Bahasa?", "id": "Gunakan Aplikasi Penerjemah." },
  { "en": "Apa Itu Situated Learning?", "id": "Belajar Dalam Konteks." },
  { "en": "Perlukah Membuat Peta Perjalanan Belajar?", "id": "Visualisasi Kemajuan Diri." },
  { "en": "Bagaimana Cara Menghafal Teks Panjang?", "id": "Bagi Menjadi Paragraf." },
  { "en": "Apa Manfaat Aroma Lemon?", "id": "Meningkatkan Mood Kewaspadaan." },
  { "en": "Bagaimana Cara Membangun Rasa Percaya?", "id": "Jadilah Pribadi Konsisten." },
  { "en": "Apa Itu Collaborative Learning?", "id": "Belajar Secara Bersama." },
  { "en": "Pentingkah Mengelola Jejak Digital?", "id": "Reputasi Online Anda." },
  { "en": "Bagaimana Cara Menggunakan Teknik Rote Rehearsal?", "id": "Pengulangan Terus Menerus." },
  { "en": "Apa Manfaat Aroma Lavender?", "id": "Mengurangi Stres Kecemasan." },
  { "en": "Bagaimana Cara Mengatasi Kehilangan Motivasi?", "id": "Istirahat Dan Refleksi." },
  { "en": "Apa Itu Problem-Based Learning (PBL)?", "id": "Belajar Berbasis Masalah." },
  { "en": "Perlukah Belajar Keterampilan Bertahan Hidup?", "id": "Persiapan Keadaan Darurat." },
  { "en": "Bagaimana Cara Menggunakan Akronim Dengan Efektif?", "id": "Buat Yang Mudah Diingat." },
  { "en": "Apa Manfaat Memiliki Tanaman Hias?", "id": "Meningkatkan Kualitas Udara." },
  { "en": "Bagaimana Cara Berpikir Seperti Detektif?", "id": "Kumpulkan Semua Petunjuk." },
  { "en": "Apa Itu Peer Tutoring?", "id": "Bimbingan Teman Sebaya." },
  { "en": "Pentingkah Memiliki Dana Darurat?", "id": "Keamanan Finansial Pribadi." },
  { "en": "Bagaimana Cara Mengingat Angka Panjang?", "id": "Kelompokkan Menjadi Bagian." },
  { "en": "Apa Manfaat Menggunakan Kursi Bola?", "id": "Melatih Keseimbangan Otot." },
  { "en": "Bagaimana Cara Meningkatkan Keterampilan Observasi?", "id": "Perhatikan Detail Kecil." },
  { "en": "Apa Itu Service Learning?", "id": "Belajar Melalui Pengabdian." },
  { "en": "Perlukah Mempelajari Keterampilan Berkebun?", "id": "Menghubungkan Diri Alam." },
  { "en": "Bagaimana Cara Menggunakan Metode Number Shape?", "id": "Bentuk Angka Mirip Benda." },
  { "en": "Apa Manfaat Berjemur Sinar Matahari Pagi?", "id": "Sumber Vitamin D Alami." },
  { "en": "Bagaimana Cara Membangun Tim Yang Solid?", "id": "Komunikasi Terbuka Jujur." },
  { "en": "Apa Itu Action Learning?", "id": "Belajar Sambil Bertindak." },
  { "en": "Pentingkah Memahami Politik Global?", "id": "Mempengaruhi Kehidupan Sehari-hari." },
  { "en": "Bagaimana Cara Mengingat Urutan Planet?", "id": "Gunakan Kalimat Jembatan." },
  { "en": "Apa Manfaat Berjalan Tanpa Alas Kaki?", "id": "Menstimulasi Titik Saraf." },
  { "en": "Bagaimana Cara Mengasah Intuisi?", "id": "Dengarkan Suara Hati." },
  { "en": "Apa Itu Discovery Learning?", "id": "Belajar Melalui Penemuan." },
  { "en": "Perlukah Mempelajari Keterampilan Memperbaiki?", "id": "Menghemat Uang Waktu." },
  { "en": "Bagaimana Cara Mengingat Arah Mata Angin?", "id": "Gunakan Akronim Mudah." },
  { "en": "Apa Manfaat Menggunakan Meja Berdiri?", "id": "Mengurangi Duduk Terlalu Lama." },
  { "en": "Bagaimana Cara Melatih Berpikir Lateral?", "id": "Cari Solusi Unik." },
  { "en": "Apa Itu Incidental Learning?", "id": "Belajar Secara Tidak Sengaja." },
  { "en": "Pentingkah Memiliki Asuransi Kesehatan?", "id": "Perlindungan Diri Finansial." },
  { "en": "Bagaimana Cara Mengingat Spektrum Warna?", "id": "Gunakan Akronim MeJiKuHiBiNiU." },
  { "en": "Apa Manfaat Terapi Musik?", "id": "Mengurangi Stres Emosional." },
  { "en": "Bagaimana Cara Melakukan Analisis SWOT?", "id": "Strengths, Weaknesses, Opportunities, Threats." },
  { "en": "Apa Itu Informal Learning?", "id": "Belajar Di Luar Sekolah." },
  { "en": "Perlukah Mempelajari Bahasa Pemrograman R?", "id": "Untuk Analisis Statistik." },
  { "en": "Bagaimana Cara Mengingat Not Balok?", "id": "Gunakan Jembatan Keledai." },
  { "en": "Apa Manfaat Tertawa Lepas?", "id": "Melepaskan Hormon Endorfin." },
  { "en": "Bagaimana Cara Mengambil Keputusan Sulit?", "id": "Tulis Pro Dan Kontranya." },
  { "en": "Apa Itu Formal Learning?", "id": "Belajar Di Institusi." },
  { "en": "Pentingkah Memahami Perilaku Konsumen?", "id": "Dasar Pemasaran Efektif." },
  { "en": "Bagaimana Cara Mengingat Tabel Periodik?", "id": "Gunakan Lagu Atau Cerita." },
  { "en": "Apa Manfaat Menggambar Atau Mewarnai?", "id": "Terapi Seni Kreatif." },
  { "en": "Bagaimana Cara Menjadi Lebih Disiplin?", "id": "Buat Komitmen Publik." },
  { "en": "Apa Itu Synchronous Learning?", "id": "Belajarlah Pada Waktu Sama." },
  { "en": "Perlukah Mempelajari Keterampilan Komunikasi Non-Verbal?", "id": "Pesan Tersirat Kuat." },
  { "en": "Bagaimana Cara Mengingat Siklus Air?", "id": "Gunakan Diagram Visual." },
  { "en": "Apa Manfaat Memelihara Hewan Peliharaan?", "id": "Mengurangi Rasa Kesepian." },
  { "en": "Bagaimana Cara Melakukan Refleksi Pembelajaran?", "id": "Tanyakan Apa Yang Dipelajari." },
  { "en": "Apa Itu Asynchronous Learning?", "id": "Belajar Waktu Fleksibel." },
  { "en": "Pentingkah Membangun Kebiasaan Menabung?", "id": "Investasi Masa Depan." },
  { "en": "Bagaimana Cara Mengingat Nama Ibu Kota?", "id": "Asosiasikan Dengan Gambar." },
  { "en": "Apa Manfaat Tidur Dengan Kaus Kaki?", "id": "Meningkatkan Kualitas Tidur." },
  { "en": "Bagaimana Cara Mengatasi Konflik Batin?", "id": "Pahami Nilai-Nilai Diri." },
  { "en": "Apa Itu Hybrid Learning?", "id": "Gabungan Daring Luring." },
  { "en": "Perlukah Mempelajari Dasar Pertolongan Pertama?", "id": "Menyelamatkan Nyawa Seseorang." },
  { "en": "Bagaimana Cara Mengingat Lapisan Atmosfer?", "id": "Buat Akronim Kreatif." },
  { "en": "Apa Manfaat Menulis Dengan Tangan Kiri?", "id": "Merangsang Otak Kanan." },
  { "en": "Bagaimana Cara Membangun Ketahanan (Resilience)?", "id": "Belajar Dari Kesulitan." },
  { "en": "Apa Itu Peer Assessment?", "id": "Penilaian Oleh Teman." },
  { "en": "Apa Itu Epistemology (Epistemologi)?", "id": "Studi Tentang Pengetahuan." },
  { "en": "Bagaimana Cara Melatih Cognitive Endurance?", "id": "Tingkatkan Durasi Belajar." },
  { "en": "Apa Itu Proses Unlearning?", "id": "Melepaskan Pengetahuan Usang." },
  { "en": "Bagaimana Memelihara Rasa Ingin Tahu?", "id": "Jangan Berhenti Bertanya." },
  { "en": "Apa Manfaat Senyawa Flavonoid?", "id": "Melindungi Fungsi Otak." },
  { "en": "Apa Beda Brown Noise?", "id": "Suara Frekuensi Rendah." },
  { "en": "Apa Itu The Ladder of Abstraction?", "id": "Kerangka Berpikir Terstruktur." },
  { "en": "Apa Kunci Utama Belajar Efektif?", "id": "Konsistensi Jangka Panjang." },
  { "en": "Bagaimana Cara Menerapkan Ilmu?", "id": "Lakukan Secara Praktis." },
  { "en": "Apa Itu Pedagogi Kritis?", "id": "Menganalisis Sistem Sosial." },
  { "en": "Pentingkah Memahami Bias Kognitif?", "id": "Menghindari Kesalahan Berpikir." },
  { "en": "Bagaimana Cara Belajar Dari Alam?", "id": "Amati Pola Sekitar." },
  { "en": "Apa Manfaat Senyawa Kolin?", "id": "Penting Untuk Memori." },
  { "en": "Bagaimana Cara Mengatasi Kelelahan Belajar?", "id": "Istirahat Berkualitas Cukup." },
  { "en": "Apa Itu The Spacing Out Effect?", "id": "Memberi Jeda Belajar." },
  { "en": "Pentingkah Mengembangkan Literasi Digital?", "id": "Keterampilan Abad 21." },
  { "en": "Bagaimana Cara Melakukan Analisis Akar Masalah?", "id": "Gunakan Metode 5 Whys." },
  { "en": "Apa Manfaat Mengkonsumsi Probiotik?", "id": "Menjaga Kesehatan Usus." },
  { "en": "Bagaimana Cara Membangun Argumen Logis?", "id": "Gunakan Premis Dan Kesimpulan." },
  { "en": "Apa Itu Tacit Knowledge?", "id": "Pengetahuan Sulit Dijelaskan." },
  { "en": "Perlukah Belajar Keterampilan Berpikir Sistem?", "id": "Melihat Gambaran Utuh." },
  { "en": "Bagaimana Cara Menggunakan Teknik PQRST?", "id": "Preview, Question, Read, Self-Recitation, Test." },
  { "en": "Apa Manfaat Mengkonsumsi Makanan Fermentasi?", "id": "Meningkatkan Kesehatan Otak." },
  { "en": "Bagaimana Cara Menjadi Pribadi Fleksibel?", "id": "Terbuka Perubahan Ide." },
  { "en": "Apa Itu Explicit Knowledge?", "id": "Pengetahuan Mudah Dibagikan." },
  { "en": "Pentingkah Memiliki Visi Pribadi?", "id": "Memberi Arah Hidup." },
  { "en": "Bagaimana Cara Menggunakan Papan Gabus?", "id": "Tempelkan Catatan Penting." },
  { "en": "Apa Manfaat Paparan Sinar Matahari?", "id": "Meningkatkan Produksi Serotonin." },
  { "en": "Bagaimana Cara Mengatasi Rasa Ragu?", "id": "Ambil Langkah Kecil." },
  { "en": "Apa Itu Generative Learning?", "id": "Menciptakan Pemahaman Sendiri." },
  { "en": "Perlukah Mempelajari Keterampilan Lintas Budaya?", "id": "Dunia Semakin Terhubung." },
  { "en": "Bagaimana Cara Menulis Hipotesis?", "id": "Buat Pernyataan Teruji." },
  { "en": "Apa Manfaat Vitamin B12?", "id": "Menjaga Kesehatan Saraf." },
  { "en": "Bagaimana Cara Meningkatkan Kecepatan Membaca?", "id": "Gunakan Penunjuk Jari." },
  { "en": "Apa Itu Peer-Led Team Learning?", "id": "Tim Belajar Dipimpin Teman." },
  { "en": "Pentingkah Memiliki Kecerdasan Emosional?", "id": "Mengelola Emosi Diri." },
  { "en": "Bagaimana Cara Membuat Diorama?", "id": "Model Tiga Dimensi." },
  { "en": "Apa Manfaat Magnesium Untuk Otak?", "id": "Mengurangi Stres Kecemasan." },
  { "en": "Bagaimana Cara Menjadi Lebih Proaktif?", "id": "Ambil Inisiatif Sendiri." },
  { "en": "Apa Itu Learning by Doing?", "id": "Belajar Dengan Melakukan." },
  { "en": "Perlukah Belajar Manajemen Konflik?", "id": "Menyelesaikan Perbedaan Pendapat." },
  { "en": "Bagaimana Cara Menggunakan Google Trends?", "id": "Melihat Popularitas Topik." },
  { "en": "Apa Manfaat Zinc (Seng)?", "id": "Mendukung Fungsi Kognitif." },
  { "en": "Bagaimana Cara Mengembangkan Keterampilan Kolaborasi?", "id": "Kerja Sama Tim." },
  { "en": "Apa Itu Adaptive Learning?", "id": "Pembelajaran Menyesuaikan Individu." },
  { "en": "Pentingkah Belajar Berpikir Jangka Panjang?", "id": "Merencanakan Masa Depan." },
  { "en": "Bagaimana Cara Menggunakan Analogi Efektif?", "id": "Hubungkan Dengan Konsep." },
  { "en": "Apa Manfaat Meditasi Jalan?", "id": "Fokus Pada Setiap Langkah." },
  { "en": "Bagaimana Cara Membangun Reputasi Baik?", "id": "Jaga Integritas Diri." },
  { "en": "Apa Itu Microlearning (Pembelajaran Mikro)?", "id": "Belajar Dalam Porsi Kecil." },
  { "en": "Perlukah Mengatur Tujuan Proses?", "id": "Fokus Pada Tindakan." },
  { "en": "Bagaimana Cara Menggunakan Teknik Elaborasi?", "id": "Kaitkan Dengan Pengetahuan." },
  { "en": "Apa Manfaat Grounding Technique?", "id": "Menghubungkan Diri Bumi." },
  { "en": "Bagaimana Cara Mengelola Energi Diri?", "id": "Kenali Waktu Produktif." },
  { "en": "Apa Itu Mobile Learning?", "id": "Belajar Melalui Gawai." },
  { "en": "Pentingkah Memiliki Keinginan Untuk Belajar?", "id": "Motivasi Internal Kuat." },
  { "en": "Bagaimana Cara Membuat Catatan Linier?", "id": "Tulis Poin Berurutan." },
  { "en": "Apa Manfaat Senam Otak?", "id": "Meningkatkan Koordinasi Otak." },
  { "en": "Bagaimana Cara Mengatasi Kegagalan Ujian?", "id": "Evaluasi Dan Coba Lagi." },
  { "en": "Apa Itu Competency-Based Learning?", "id": "Belajar Berbasis Kompetensi." },
  { "en": "Perlukah Membangun Hubungan Mentor-Mentee?", "id": "Bimbingan Dan Dukungan." },
  { "en": "Bagaimana Cara Menggunakan Diagram Venn?", "id": "Bandingkan Dan Bedakan." },
  { "en": "Apa Manfaat Pernapasan Dalam (Deep Breathing)?", "id": "Mengurangi Hormon Stres." },
  { "en": "Bagaimana Cara Mengatasi Umpan Balik Negatif?", "id": "Jadikan Bahan Perbaikan." },
  { "en": "Apa Itu Flipped Classroom?", "id": "Membalik Metode Belajar." },
  { "en": "Pentingkah Memiliki Tujuan Yang Jelas?", "id": "Arah Belajar Terfokus." },
  { "en": "Bagaimana Cara Menggunakan Bagan Alir?", "id": "Visualisasikan Suatu Proses." },
  { "en": "Apa Manfaat Mendengarkan Suara Alam?", "id": "Meningkatkan Ketenangan Jiwa." },
  { "en": "Bagaimana Cara Meminta Bantuan Efektif?", "id": "Jelaskan Masalahnya Spesifik." },
  { "en": "Apa Itu Work-Integrated Learning?", "id": "Belajar Sambil Bekerja." },
  { "en": "Perlukah Merayakan Pencapaian Kecil?", "id": "Meningkatkan Motivasi Diri." },
  { "en": "Bagaimana Cara Menggunakan Grafik Batang?", "id": "Bandingkan Data Kategori." },
  { "en": "Apa Manfaat Membatasi Gula?", "id": "Mencegah Penurunan Energi." },
  { "en": "Bagaimana Cara Menjadi Pembelajar Otonom?", "id": "Ambil Kendali Belajar." },
  { "en": "Apa Itu Case-Based Learning?", "id": "Belajar Dari Kasus." },
  { "en": "Pentingkah Menjaga Kontak Dengan Teman?", "id": "Sistem Pendukung Sosial." },
  { "en": "Bagaimana Cara Menggunakan Peta Topografi?", "id": "Memahami Bentuk Medan." },
  { "en": "Apa Manfaat Menghindari Makanan Olahan?", "id": "Meningkatkan Kesehatan Umum." },
  { "en": "Bagaimana Cara Mengatasi Perasaan Insecure?", "id": "Fokus Pada Kelebihan." },
  { "en": "Apa Itu Task-Based Learning?", "id": "Belajar Melalui Tugas." },
  { "en": "Perlukah Memiliki Jurnal Kemajuan?", "id": "Melihat Seberapa Jauh." },
  { "en": "Bagaimana Cara Menggunakan Tabel Data?", "id": "Sajikan Informasi Rinci." },
  { "en": "Apa Manfaat Mengurangi Kafein?", "id": "Meningkatkan Kualitas Tidur." },
  { "en": "Bagaimana Cara Membangun Kepercayaan Tim?", "id": "Andalkan Satu Sama Lain." },
  { "en": "Apa Itu Inquiry-Based Learning?", "id": "Belajar Berbasis Penyelidikan." },
  { "en": "Pentingkah Memiliki Waktu Sendiri?", "id": "Untuk Refleksi Diri." },
  { "en": "Bagaimana Cara Membaca Grafik Garis?", "id": "Lihat Tren Waktu." },
  { "en": "Apa Manfaat Olahraga Teratur?", "id": "Meningkatkan Aliran Darah." },
  { "en": "Bagaimana Cara Menjadi Lebih Sabar?", "id": "Pahami Proses Butuh Waktu." },
  { "en": "Apa Itu Personalized Learning?", "id": "Pembelajaran Disesuaikan Individu." },
  { "en": "Perlukah Memiliki Rasa Syukur?", "id": "Menghargai Apa Yang Ada." },
  { "en": "Bagaimana Cara Membaca Diagram Lingkaran?", "id": "Lihat Proporsi Data." },
  { "en": "Apa Manfaat Vitamin K?", "id": "Mendukung Fungsi Kognitif." },
  { "en": "Bagaimana Cara Mengakhiri Kebiasaan Buruk?", "id": "Identifikasi Pemicu Kebiasaan." },
  { "en": "Apa Itu Mastery Learning?", "id": "Belajar Hingga Menguasai." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
