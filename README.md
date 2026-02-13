<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Undangan Pernikahan han & nana</title>
    
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/all.min.css">
    
    <style>
        :root {
            --romantic-pink: #f8bbd0;
            --romantic-blue: #bbdefb;
            --dark-pink: #e91e63;
            --dark-blue: #1976d2;
        }

        body { font-family: 'Poppins', sans-serif; overflow-x: hidden; }
        h1, h2, .bride-name { font-family: 'Dancing Script', cursive; }

        /* Parallax Effect */
        .parallax {
            background-attachment: fixed;
            background-position: center;
            background-repeat: no-repeat;
            background-size: cover;
            min-height: 100vh;
            padding: 100px 0;
            display: flex;
            align-items: center;
        }

        .bg-pink { background-image: url('https://images.unsplash.com/photo-1518131359073-ad293c3f90c9?auto=format&fit=crop&q=80&w=1500'); background-color: var(--romantic-pink); }
        .bg-blue { background-image: url('https://images.unsplash.com/photo-1510076857177-7470076d4098?auto=format&fit=crop&q=80&w=1500'); background-color: var(--romantic-blue); }

        /* Overlay for Readability */
        .overlay-content {
            background: rgba(255, 255, 255, 0.85);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        /* Floating Nav */
        .floating-nav {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 1000;
            background: rgba(255, 255, 255, 0.9);
            padding: 10px 20px;
            border-radius: 50px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        /* Countdown */
        #countdown div {
            display: inline-block;
            background: var(--dark-pink);
            color: white;
            padding: 15px;
            border-radius: 10px;
            margin: 5px;
            min-width: 80px;
        }

        /* Chat List Style */
        #chat-list {
            height: 300px;
            overflow-y: auto;
            border: 1px solid #ddd;
            padding: 15px;
            border-radius: 10px;
            background: #f9f9f9;
        }
        .chat-bubble {
            background: #fff;
            padding: 10px;
            border-radius: 10px;
            margin-bottom: 10px;
            border-left: 5px solid var(--dark-blue);
        }

        /* QR Button */
        .btn-qr {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1001;
            border-radius: 50%;
            width: 60px;
            height: 60px;
        }
    </style>
</head>
<body>

    <button class="btn btn-primary btn-qr shadow" data-bs-toggle="modal" data-bs-target="#qrModal">
        <i class="fas fa-qrcode"></i>
    </button>

    <nav class="floating-nav d-flex gap-3">
        <a href="#home" class="btn btn-sm btn-outline-danger rounded-pill">Home</a>
        <a href="#acara" class="btn btn-sm btn-outline-primary rounded-pill">Acara</a>
        <a href="#gift" class="btn btn-sm btn-outline-danger rounded-pill">Gift</a>
        <a href="#wish" class="btn btn-sm btn-outline-primary rounded-pill">Ucapan</a>
    </nav>

    <section id="home" class="parallax bg-pink text-center">
        <div class="container">
            <div id="heroCarousel" class="carousel slide carousel-fade" data-bs-ride="carousel">
                <div class="carousel-inner">
                    <div class="carousel-item active">
                        <h1 class="display-1 bride-name text-white drop-shadow">han & nana</h1>
                    </div>
                    <div class="carousel-item">
                        <h2 class="display-3 text-white">Menuju Hari Bahagia</h2>
                    </div>
                </div>
            </div>
            
            <div id="countdown" class="mt-5">
                <div id="days">00</div>
                <div id="hours">00</div>
                <div id="minutes">00</div>
                <div id="seconds">00</div>
            </div>
        </div>
    </section>

    <section id="acara" class="parallax bg-blue">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-md-8 overlay-content text-center">
                    <h2 class="mb-4">Informasi Acara</h2>
                    <p class="lead">Minggu, 19 April 2026</p>
                    <p><i class="fas fa-clock"></i> Pukul 09.00 WIB - Selesai</p>
                    <p><i class="fas fa-map-marker-alt"></i> Jalan Maju Mundur 12, Surabaya</p>
                    <a href="https://www.google.com/maps?q=-7.2823682,112.6994013" target="_blank" class="btn btn-primary rounded-pill px-4">
                        <i class="fas fa-directions"></i> Buka Navigasi Map
                    </a>
                </div>
            </div>
        </div>
    </section>

    <section id="gift" class="parallax bg-pink">
        <div class="container text-center">
            <div class="row justify-content-center">
                <div class="col-md-6 overlay-content">
                    <h2 class="mb-4">Wedding Gift</h2>
                    <p>Kehadiran Anda adalah kado terindah, namun jika ingin memberi lebih:</p>
                    <div class="card border-0 bg-light p-3 mb-3">
                        <h5>Bank BCA</h5>
                        <p id="rekNum" class="fw-bold fs-4">12374892</p>
                        <p>a/n han Hamarlambang</p>
                        <button class="btn btn-outline-secondary btn-sm" onclick="copyText()">
                            <i class="fas fa-copy"></i> Copy Rekening
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="wish" class="parallax bg-blue">
        <div class="container">
            <div class="row">
                <div class="col-md-5 mb-4">
                    <div class="overlay-content">
                        <h3>Kirim Ucapan</h3>
                        <form id="wishForm">
                            <input type="text" id="guestName" class="form-control mb-2" placeholder="Nama Anda" required>
                            <textarea id="guestMsg" class="form-control mb-2" placeholder="Berikan ucapan manis..." rows="3" required></textarea>
                            <button type="submit" class="btn btn-primary w-100 rounded-pill">Kirim Ucapan</button>
                        </form>
                    </div>
                </div>
                <div class="col-md-7">
                    <div class="overlay-content">
                        <h3>Ucapan Teman & Keluarga</h3>
                        <div id="chat-list">
                            <div class="chat-bubble"><strong>Budi:</strong> Selamat menempuh hidup baru han!</div>
                            <div class="chat-bubble"><strong>Siska:</strong> Happy wedding nana, cantik banget hari ini!</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <div class="modal fade" id="qrModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content text-center p-4">
                <h3>QR Code Check-in</h3>
                <div class="py-3">
                    <img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=hannana-CheckIn" alt="QR Code">
                </div>
                <p>Tunjukkan QR ini kepada petugas di lokasi acara.</p>
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>

    <div class="toast-container position-fixed bottom-0 end-0 p-3">
        <div id="liveToast" class="toast" role="alert" aria-live="assertive" aria-atomic="true">
            <div class="toast-header bg-primary text-white">
                <strong class="me-auto">Sistem</strong>
                <button type="button" class="btn-close" data-bs-dismiss="toast"></button>
            </div>
            <div class="toast-body" id="toastMsg">
                Pesan berhasil disalin!
            </div>
        </div>
    </div>

    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    
    <script>
        // 1. Countdown Timer
        const targetDate = new Date("April 19, 2026 09:00:00").getTime();
        
        setInterval(function() {
            const now = new Date().getTime();
            const diff = targetDate - now;

            const d = Math.floor(diff / (1000 * 60 * 60 * 24));
            const h = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const s = Math.floor((diff % (1000 * 60)) / 1000);

            $("#days").text(d);
            $("#hours").text(h);
            $("#minutes").text(m);
            $("#seconds").text(s);
        }, 1000);

        // 2. Copy to Clipboard
        function copyText() {
            const text = $("#rekNum").text();
            navigator.clipboard.writeText(text);
            showToast("Nomor rekening berhasil disalin!");
        }

        // 3. Live Chat / Guestbook Logic
        $("#wishForm").submit(function(e) {
            e.preventDefault();
            const name = $("#guestName").val();
            const msg = $("#guestMsg").val();
            
            const newChat = `<div class="chat-bubble"><strong>${name}:</strong> ${msg}</div>`;
            $("#chat-list").prepend(newChat);
            
            $("#guestName").val('');
            $("#guestMsg").val('');
            showToast("Terima kasih atas ucapannya!");
        });

        // 4. Toast Helper
        function showToast(msg) {
            $("#toastMsg").text(msg);
            const toast = new bootstrap.Toast(document.getElementById('liveToast'));
            toast.show();
        }

        // Smooth Scroll
        $('a[href^="#"]').on('click', function(event) {
            var target = $(this.getAttribute('href'));
            if( target.length ) {
                event.preventDefault();
                $('html, body').stop().animate({
                    scrollTop: target.offset().top
                }, 800);
            }
        });
    </script>
</body>
</html>
