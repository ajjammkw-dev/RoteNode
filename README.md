<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SummitSync | Hiking Group Portal</title>
    <style>
        /* CSS INTERNAL UNTUK INSTAN */
        :root {
            --primary: #2d4635; --accent: #d4a373; --dark: #1a1a1a; --light: #f1f1f1; --gray: #a0a0a0;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; background-color: var(--dark); color: var(--light); scroll-behavior: smooth; }
        
        .navbar { display: flex; justify-content: space-between; align-items: center; padding: 20px 8%; background: rgba(26, 26, 26, 0.95); position: fixed; width: 100%; z-index: 1000; border-bottom: 1px solid #333; }
        .logo { font-weight: 800; font-size: 1.5rem; letter-spacing: 2px; }
        .logo span { color: var(--accent); }
        .nav-links { display: flex; list-style: none; }
        .nav-links li { margin-left: 30px; }
        .nav-links a { text-decoration: none; color: var(--light); font-size: 0.9rem; transition: 0.3s; }
        .nav-links a:hover { color: var(--accent); }

        .hero { height: 100vh; background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1200&q=80'); background-size: cover; background-position: center; display: flex; align-items: center; justify-content: center; text-align: center; }
        .hero-content h1 { font-size: clamp(2rem, 5vw, 3.5rem); margin-bottom: 20px; }
        .badge { background: var(--accent); padding: 5px 15px; border-radius: 20px; font-size: 0.8rem; font-weight: bold; color: var(--dark); margin-bottom: 15px; display: inline-block; }
        
        .container { width: 85%; margin: auto; }
        .section { padding: 80px 0; }
        .plan-card { background: var(--primary); padding: 40px; border-radius: 20px; border-left: 10px solid var(--accent); }
        .btn-primary { background: var(--accent); color: var(--dark); padding: 12px 25px; text-decoration: none; border-radius: 5px; font-weight: bold; display: inline-block; transition: 0.3s; border: none; cursor: pointer; }
        .btn-primary:hover { transform: translateY(-3px); opacity: 0.9; }

        .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; }
        .card { background: #252525; padding: 30px; border-radius: 15px; }
        .history-item { height: 250px; border-radius: 15px; display: flex; flex-direction: column; justify-content: flex-end; padding: 20px; background-size: cover; background-position: center; position: relative; overflow: hidden; }
        .history-item h4 { position: relative; z-index: 2; }
        .history-item::after { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: linear-gradient(transparent, rgba(0,0,0,0.8)); }

        input, textarea { width: 100%; padding: 12px; margin-bottom: 15px; border-radius: 5px; border: 1px solid #444; background: #333; color: white; }
        footer { text-align: center; padding: 40px; border-top: 1px solid #333; margin-top: 50px; color: var(--gray); }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="logo">SUMMIT<span>SYNC</span></div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#plan">Plan</a></li>
            <li><a href="#history">History</a></li>
            <li><a href="#contact">Join</a></li>
        </ul>
    </nav>

    <header id="home" class="hero">
        <div class="hero-content">
            <span class="badge">Next Hike: Gn. Rinjani</span>
            <h1>Explore the Wild,<br>Respect the Peak.</h1>
            <p style="max-width: 600px; margin: 0 auto 30px;">Platform internal koordinasi untuk pendakian yang aman dan terencana.</p>
            <a href="#plan" class="btn-primary">View Hiking Plan</a>
        </div>
    </header>

    <div class="container">
        <section id="plan" class="section">
            <div class="plan-card">
                <h2>Gunung Rinjani (3.726 MDPL)</h2>
                <p><strong>Tanggal:</strong> 15 - 18 Agustus 2026 | <strong>Level:</strong> Sulit</p>
                <hr style="margin: 20px 0; opacity: 0.2;">
                <div class="grid-2">
                    <div>
                        <p>📍 Via Sembalun - Turun Torean</p>
                        <p>⛺ 3 Malam Camp (Sembalun, Danau, Senaru)</p>
                    </div>
                    <div style="text-align: right;">
                        <p>Estimasi Budget:</p>
                        <h3 style="color: var(--accent);">Rp 2.250.000 / orang</h3>
                    </div>
                </div>
            </div>
        </section>

        <section id="history" class="section">
            <h2 style="margin-bottom: 30px;">Past Expeditions</h2>
            <div class="grid-2">
                <div class="history-item" style="background-image: url('https://images.unsplash.com/photo-1589182373726-e4f658ab50f0?auto=format&fit=crop&w=500&q=80')">
                    <h4>Gn. Merbabu</h4>
                    <p style="font-size: 0.8rem; z-index: 2;">Mei 2025</p>
                </div>
                <div class="history-item" style="background-image: url('https://images.unsplash.com/photo-1454496522488-7a8e488e8606?auto=format&fit=crop&w=500&q=80')">
                    <h4>Gn. Prau</h4>
                    <p style="font-size: 0.8rem; z-index: 2;">Februari 2025</p>
                </div>
            </div>
        </section>

        <section id="contact" class="section">
            <div class="card" style="max-width: 600px; margin: auto;">
                <h2 style="text-align: center; margin-bottom: 20px;">Join Next Hike</h2>
                <form onsubmit="event.preventDefault(); alert('Data terkirim! Tim kami akan menghubungimu.');">
                    <input type="text" placeholder="Nama Lengkap" required>
                    <input type="email" placeholder="Email WhatsApp" required>
                    <textarea placeholder="Ceritakan pengalaman mendakimu..." rows="4"></textarea>
                    <button type="submit" class="btn-primary" style="width: 100%;">Daftar Sekarang</button>
                </form>
            </div>
        </section>
    </div>

    <footer>
        <p>&copy; 2026 SummitSync Hiking Group. Leave No Trace.</p>
    </footer>

</body>
</html>
