<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MUDr. Jan Novák – Praktický lékař</title>
    <meta name="description" content="Ordinace praktického lékaře MUDr. Jana Nováka v Brně. Konzultace, preventivní prohlídky, očkování.">
    <style>
        :root {
            --primary: #1a5276;
            --primary-light: #2980b9;
            --accent: #27ae60;
            --bg: #f8f9fa;
            --text: #2c3e50;
            --text-light: #7f8c8d;
            --white: #ffffff;
            --shadow: 0 2px 12px rgba(0,0,0,0.08);
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', system-ui, sans-serif; color: var(--text); line-height: 1.6; background: var(--bg); }
        a { color: var(--primary-light); text-decoration: none; }
        a:hover { text-decoration: underline; }

        /* Header */
        header {
            background: var(--white);
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .header-inner {
            max-width: 1100px;
            margin: 0 auto;
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo { font-size: 1.3rem; font-weight: 700; color: var(--primary); }
        nav a {
            margin-left: 1.5rem;
            color: var(--text);
            font-weight: 500;
        }
        nav a:hover { color: var(--primary-light); text-decoration: none; }

        /* Hero */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: var(--white);
            padding: 5rem 1.5rem;
            text-align: center;
        }
        .hero h1 { font-size: 2.5rem; margin-bottom: 0.5rem; }
        .hero p { font-size: 1.2rem; opacity: 0.9; max-width: 600px; margin: 0 auto 1.5rem; }
        .btn {
            display: inline-block;
            background: var(--accent);
            color: var(--white);
            padding: 0.8rem 2rem;
            border-radius: 6px;
            font-weight: 600;
            font-size: 1rem;
            transition: transform 0.2s;
        }
        .btn:hover { transform: translateY(-2px); text-decoration: none; }

        /* Sections */
        section { max-width: 1100px; margin: 0 auto; padding: 4rem 1.5rem; }
        section h2 { font-size: 1.8rem; color: var(--primary); margin-bottom: 1.5rem; text-align: center; }

        /* Services grid */
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; }
        .card {
            background: var(--white);
            border-radius: 8px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
        }
        .card h3 { color: var(--primary); margin-bottom: 0.5rem; }
        .card p { color: var(--text-light); font-size: 0.95rem; }

        /* Doctor */
        .doctor-card {
            display: flex;
            gap: 2rem;
            align-items: center;
            background: var(--white);
            border-radius: 8px;
            padding: 2rem;
            box-shadow: var(--shadow);
        }
        .doctor-card img {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--primary-light);
        }
        .doctor-card h3 { font-size: 1.4rem; color: var(--primary); }
        .doctor-card .credentials { color: var(--text-light); font-size: 0.9rem; margin-top: 0.5rem; }

        /* Contact */
        .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }
        .contact-info p { margin-bottom: 0.8rem; }
        .contact-info strong { color: var(--primary); }

        /* Footer */
        footer {
            background: var(--primary);
            color: rgba(255,255,255,0.8);
            padding: 2rem 1.5rem;
            text-align: center;
            font-size: 0.85rem;
        }
        footer a { color: rgba(255,255,255,0.9); }
        footer p { margin: 0.3rem 0; }

        /* Cookie banner */
        #cookie-banner {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: #2c3e50;
            color: var(--white);
            padding: 1rem 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 1rem;
            z-index: 999;
            font-size: 0.9rem;
        }
        #cookie-banner button {
            padding: 0.4rem 1rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
        }
        .cookie-accept { background: var(--accent); color: var(--white); }
        .cookie-reject { background: #e74c3c; color: var(--white); }

        @media (max-width: 768px) {
            .hero h1 { font-size: 1.8rem; }
            .doctor-card { flex-direction: column; text-align: center; }
            .contact-grid { grid-template-columns: 1fr; }
            .header-inner { flex-direction: column; gap: 0.5rem; }
            nav a { margin: 0 0.5rem; }
        }
    </style>
</head>
<body>

<header>
    <div class="header-inner">
        <div class="logo">MUDr. Jan Novák</div>
        <nav>
            <a href="#sluzby">Služby</a>
            <a href="#lekare">Lékař</a>
            <a href="#kontakt">Kontakt</a>
        </nav>
    </div>
</header>

<section class="hero">
    <h1>Ordinace praktického lékaře</h1>
    <p>Kvalitní péče, osobní přístup a moderní diagnostika v centru Brna.</p>
    <a href="#kontakt" class="btn">Domluvit termín</a>
</section>

<section id="sluzby">
    <h2>Naše služby</h2>
    <div class="grid">
        <div class="card">
            <h3>Všeobecná ambulance</h3>
            <p>Konzultace akutních i chronických onemocnění, preventivní prohlídky, očkování, výdej léků.</p>
        </div>
        <div class="card">
            <h3>Preventivní prohlídky</h3>
            <p>Roční preventivní prohlídky dle věkové kategorie, screeningy, kontrolní termíny.</p>
        </div>
        <div class="card">
            <h3>Očkování</h3>
            <p>Standardní i cestovní očkování. Konzultace a individuální očkovací plán.</p>
        </div>
        <div class="card">
            <h3>Domácí návštěvy</h3>
            <p>Pro pacienty, kteří se nemohou dostavit do ordinace. V den návštěvy zavolejte na recepci.</p>
        </div>
        <div class="card">
            <h3>Telemedicína</h3>
            <p>Vzdálená konzultace pro drobné stížnosti, výdej e-receptů a kontrolních termínů.</p>
        </div>
        <div class="card">
            <h3>Správa chronických onemocnění</h3>
            <p>Dlouhodobá péče o diabetes, hypertenzi, astma a další chronická onemocnění.</p>
        </div>
    </div>
</section>

<section id="lekare">
    <h2>Náš lékař</h2>
    <div class="doctor-card">
        <img src="doctor.jpg" alt="MUDr. Jan Novák">
        <div>
            <h3>MUDr. Jan Novák</h3>
            <p>Praktický lékař pro dospělé</p>
            <p class="credentials">
                ČLK: 12345678<br>
                Vzdělání: LF MU Brno, 2005<br>
                Atestace: 2007<br>
                Zkušenosti: 20+ let
            </p>
            <p style="margin-top:1rem; color:var(--text-light);">
                Zaměřuje se na prevenci a dlouhodobou péči o chronická onemocnění.
                Mluví česky a anglicky.
            </p>
        </div>
    </div>
</section>

<section id="kontakt">
    <h2>Kontakt & Otevírací doba</h2>
    <div class="contact-grid">
        <div class="contact-info">
            <p><strong>Adresa:</strong> Nádražní třída 123, 602 00 Brno</p>
            <p><strong>Telefon:</strong> +420 543 123 456</p>
            <p><strong>E-mail:</strong> ordinace@jan-novak.cz</p>
            <p><strong>Rezervace:</strong> Telefonicky nebo e-mailem, minimálně 24 h předem.</p>
        </div>
        <div class="contact-info">
            <p><strong>Otevírací doba:</strong></p>
            <p>Po–Pá: 8:00 – 16:00</p>
            <p>Sobota: 9:00 – 12:00 (akutní stavy)</p>
            <p style="margin-top:1rem;"><strong>Domácí návštěvy:</strong> Po–Pá 16:00 – 18:00 (předem telefonicky)</p>
        </div>
    </div>
</section>

<footer>
    <p>MUDr. Jan Novák, OSVČ · IČO: 12345678</p>
    <p>Adresa: Nádražní třída 123, 602 00 Brno</p>
    <p>Obchodní rejstřík: OSVČ – evidence u Městského úřadu Brno</p>
    <p style="margin-top:0.8rem;">
        <a href="#privacy">Ochrana osobních údajů</a> ·
        <a href="#terms">Obchodní podmínky</a>
    </p>
    <p style="margin-top:0.5rem; font-size:0.75rem; opacity:0.6;">© 2026 MUDr. Jan Novák. Všechna práva vyhrazena.</p>
</footer>

<!-- Cookie Banner -->
<div id="cookie-banner">
    <span>Používáme cookies pro zlepšení uživatelského zážitku. Více v <a href="#privacy" style="color:#2980b9;">zásadách ochrany údajů</a>.</span>
    <button class="cookie-accept" onclick="document.getElementById('cookie-banner').style.display='none'">Souhlasím</button>
    <button class="cookie-reject" onclick="document.getElementById('cookie-banner').style.display='none'">Nesouhlasím</button>
</div>

<script>
// Hide cookie banner if already accepted
if (localStorage.getItem('cookieConsent')) {
    document.getElementById('cookie-banner').style.display = 'none';
}
document.querySelectorAll('#cookie-banner button').forEach(btn => {
    btn.addEventListener('click', () => {
        localStorage.setItem('cookieConsent', btn.classList.contains('cookie-accept') ? 'yes' : 'no');
    });
});
</script>

</body>
</html>   
