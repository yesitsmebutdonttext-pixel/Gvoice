# Gvoice
Voice agent 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>King George | Classic Country Boy Portal</title>
  <style>
    :root {
      --bg-dark: #14110f;
      --bg-card: #1e1916;
      --bg-accent: #29221d;
      --gold: #d4a359;
      --gold-light: #f0ca86;
      --saddle: #8c4a27;
      --text-main: #f5efe6;
      --text-muted: #b5a795;
      --border: #382e26;
      --radius: 12px;
      --shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Georgia, "Times New Roman", serif;
      background:
        radial-gradient(circle at top center, rgba(140, 74, 39, 0.22), transparent 45%),
        var(--bg-dark);
      color: var(--text-main);
      line-height: 1.65;
      min-height: 100vh;
    }

    .sans {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(20, 17, 15, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-wrap {
      max-width: 1120px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      text-decoration: none;
      color: var(--gold-light);
      font-size: 1.25rem;
      font-weight: bold;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .brand-star {
      color: var(--gold);
      font-size: 1.35rem;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 18px;
    }

    nav a {
      color: var(--text-muted);
      text-decoration: none;
      font-size: 0.9rem;
      letter-spacing: 0.6px;
      text-transform: uppercase;
      transition: color 0.2s ease;
    }

    nav a:hover {
      color: var(--gold-light);
    }

    /* Hero Section */
    .hero {
      max-width: 1120px;
      margin: 0 auto;
      padding: 72px 20px 56px;
      text-align: center;
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border: 1px solid var(--gold);
      border-radius: 999px;
      color: var(--gold-light);
      font-size: 0.78rem;
      letter-spacing: 1.4px;
      text-transform: uppercase;
      margin-bottom: 20px;
      background: rgba(212, 163, 89, 0.08);
    }

    .hero h1 {
      font-size: clamp(2.4rem, 5.5vw, 4.2rem);
      color: var(--text-main);
      line-height: 1.12;
      margin-bottom: 18px;
      text-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
    }

    .hero h1 span {
      color: var(--gold);
    }

    .hero p {
      max-width: 680px;
      margin: 0 auto 30px;
      color: var(--text-muted);
      font-size: 1.12rem;
    }

    .hero-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 14px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 12px 24px;
      border-radius: 8px;
      font-size: 0.92rem;
      font-weight: 600;
      letter-spacing: 0.5px;
      text-decoration: none;
      cursor: pointer;
      border: 1px solid transparent;
      transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--gold);
      color: #14110f;
    }

    .btn-primary:hover {
      background: var(--gold-light);
    }

    .btn-secondary {
      background: transparent;
      color: var(--gold-light);
      border-color: var(--border);
    }

    .btn-secondary:hover {
      border-color: var(--gold);
      background: rgba(212, 163, 89, 0.08);
    }

    /* Stats Strip */
    .stats-grid {
      max-width: 1120px;
      margin: 0 auto 56px;
      padding: 0 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px;
    }

    .stat-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      text-align: center;
      box-shadow: var(--shadow);
    }

    .stat-num {
      font-size: 2rem;
      color: var(--gold-light);
      font-weight: bold;
      margin-bottom: 4px;
    }

    .stat-label {
      color: var(--text-muted);
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.8px;
    }

    /* Sections */
    section {
      max-width: 1120px;
      margin: 0 auto 64px;
      padding: 0 20px;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 24px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
    }

    .section-header h2 {
      font-size: 1.85rem;
      color: var(--gold-light);
    }

    .section-header p {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    /* Jukebox / Classic Tracks Player */
    .jukebox {
      display: grid;
      grid-template-columns: 1.15fr 1fr;
      gap: 24px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 26px;
      box-shadow: var(--shadow);
    }

    .now-playing {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      background: var(--bg-accent);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 24px;
    }

    .vinyl-row {
      display: flex;
      align-items: center;
      gap: 20px;
      margin-bottom: 20px;
    }

    .vinyl {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      flex-shrink: 0;
      background:
        radial-gradient(circle, var(--gold) 0 14%, #14110f 15% 18%, #2a2420 19% 40%, #14110f 41% 43%, #2a2420 44% 70%, #111 71% 100%);
      border: 2px solid var(--gold);
      box-shadow: 0 0 20px rgba(0, 0, 0, 0.6);
      position: relative;
    }

    .vinyl.spinning {
      animation: spin 3.2s linear infinite;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .track-meta h3 {
      font-size: 1.45rem;
      color: var(--text-main);
      margin-bottom: 4px;
    }

    .track-meta .meta-sub {
      color: var(--gold);
      font-size: 0.9rem;
      margin-bottom: 6px;
    }

    .track-meta .meta-note {
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    .controls {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-top: 14px;
    }

    .progress-bar {
      width: 100%;
      height: 6px;
      background: #14110f;
      border-radius: 999px;
      overflow: hidden;
      margin-top: 14px;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--saddle), var(--gold-light));
      transition: width 0.25s linear;
    }

    .time-row {
      display: flex;
      justify-content: space-between;
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-top: 6px;
    }

    .track-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      max-height: 330px;
      overflow-y: auto;
      padding-right: 4px;
    }

    .track-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      background: var(--bg-dark);
      border: 1px solid var(--border);
      border-radius: 8px;
      cursor: pointer;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .track-item:hover,
    .track-item.active {
      border-color: var(--gold);
      background: rgba(212, 163, 89, 0.1);
    }

    .track-item-title {
      font-weight: 600;
      color: var(--text-main);
      font-size: 0.96rem;
    }

    .track-item-sub {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .track-year {
      font-size: 0.8rem;
      color: var(--gold);
      white-space: nowrap;
    }

    /* Discography Cards */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 20px;
    }

    .filter-btn {
      background: var(--bg-card);
      color: var(--text-muted);
      border: 1px solid var(--border);
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn.active,
    .filter-btn:hover {
      background: var(--gold);
      color: #14110f;
      border-color: var(--gold);
      font-weight: 600;
    }

    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 18px;
    }

    .album-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .album-card:hover {
      transform: translateY(-4px);
      border-color: var(--gold);
    }

    .album-era {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--gold);
      margin-bottom: 6px;
    }

    .album-card h3 {
      font-size: 1.2rem;
      margin-bottom: 6px;
      color: var(--text-main);
    }

    .album-card p {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 10px;
    }

    .album-hit {
      font-size: 0.82rem;
      color: var(--gold-light);
      border-top: 1px solid var(--border);
      padding-top: 10px;
    }

    /* Quote Generator */
    .quote-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-left: 4px solid var(--gold);
      border-radius: var(--radius);
      padding: 28px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 16px;
      align-items: flex-start;
    }

    .quote-text {
      font-size: 1.35rem;
      font-style: italic;
      color: var(--text-main);
    }

    .quote-source {
      font-size: 0.9rem;
      color: var(--gold);
      text-transform: uppercase;
      letter-spacing: 0.8px;
    }

    /* Fan Club Signup */
    .signup-card {
      background: linear-gradient(135deg, var(--bg-card), #241b15);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 32px;
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 24px;
      align-items: center;
    }

    .signup-form {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .signup-form input {
      width: 100%;
      padding: 12px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg-dark);
      color: var(--text-main);
      font-size: 0.95rem;
      outline: none;
    }

    .signup-form input:focus {
      border-color: var(--gold);
    }

    .form-msg {
      font-size: 0.88rem;
      color: var(--gold-light);
      min-height: 20px;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 28px 20px;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    @media (max-width: 820px) {
      .jukebox,
      .signup-card {
        grid-template-columns: 1fr;
      }

      .hero {
        padding-top: 48px;
      }

      .nav-wrap {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="nav-wrap">
      <a href="#top" class="brand sans">
        <span class="brand-star">★</span> Classic Country Boy
      </a>
      <nav class="sans">
        <a href="#jukebox">Jukebox</a>
        <a href="#albums">Albums</a>
        <a href="#quotes">Lines</a>
        <a href="#club">Fan Club</a>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <main id="top">
    <section class="hero">
      <div class="badge sans">Texas Honky-Tonk &amp; Pure Country</div>
      <h1>Timeless Sound of <span>King George</span></h1>
      <p>
        Built for every true country boy—celebrating neon lights, two-step floors,
        old dirt roads, and the unmatched legacy of George Strait.
      </p>
      <div class="hero-actions sans">
        <a href="#jukebox" class="btn btn-primary">▶ Spin the Jukebox</a>
        <a href="#albums" class="btn btn-secondary">Browse Classic Albums</a>
      </div>
    </section>

    <!-- Career Stats -->
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-num">60+</div>
        <div class="stat-label sans">No. 1 Hit Singles</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">30+</div>
        <div class="stat-label sans">Studio Albums</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">1981</div>
        <div class="stat-label sans">Debut Release Year</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">100%</div>
        <div class="stat-label sans">Pure Country Soul</div>
      </div>
    </div>

    <!-- Interactive Jukebox -->
    <section id="jukebox">
      <div class="section-header">
        <div>
          <h2>Honky-Tonk Jukebox</h2>
          <p class="sans">Select a classic track to preview the groove, story, and simulated vinyl spin.</p>
        </div>
      </div>

      <div class="jukebox">
        <div class="now-playing">
          <div>
            <div class="vinyl-row">
              <div class="vinyl" id="vinylDisc"></div>
              <div class="track-meta">
                <h3 id="npTitle">Amarillo by Morning</h3>
                <div class="meta-sub sans" id="npAlbum">From Strait from the Heart (1982)</div>
                <div class="meta-note sans" id="npNote">
                  Fiddle-driven rodeo anthem widely regarded as one of the greatest country songs ever cut.
                </div>
              </div>
            </div>

            <div class="progress-bar">
              <div class="progress-fill" id="progressFill"></div>
            </div>
            <div class="time-row sans">
              <span id="timeCurrent">0:00</span>
              <span id="timeTotal">2:53</span>
            </div>
          </div>

          <div class="controls sans">
            <button class="btn btn-secondary" id="prevBtn" type="button">⏮ Prev</button>
            <button class="btn btn-primary" id="playBtn" type="button">▶ Play</button>
            <button class="btn btn-secondary" id="nextBtn" type="button">Next ⏭</button>
          </div>
        </div>

        <div class="track-list" id="trackList"></div>
      </div>
    </section>

    <!-- Discography -->
    <section id="albums">
      <div class="section-header">
        <div>
          <h2>Essential Albums</h2>
          <p class="sans">Filter landmark records by era.</p>
        </div>
      </div>

      <div class="filter-bar sans" id="filterBar">
        <button class="filter-btn active" data-era="all" type="button">All Eras</button>
        <button class="filter-btn" data-era="80s" type="button">1980s</button>
        <button class="filter-btn" data-era="90s" type="button">1990s</button>
        <button class="filter-btn" data-era="2000s" type="button">2000s &amp; Beyond</button>
      </div>

      <div class="card-grid" id="albumGrid"></div>
    </section>

    <!-- Country Boy Lines -->
    <section id="quotes">
      <div class="section-header">
        <div>
          <h2>Country Boy Wisdom</h2>
          <p class="sans">Tap to cycle classic cowboy philosophy and honky-tonk spirit.</p>
        </div>
      </div>

      <div class="quote-box">
        <div class="quote-text" id="quoteText">
          "I’ve always been a traditional country singer. I just love the fiddle and the steel guitar."
        </div>
        <div class="quote-source sans" id="quoteSource">Classic Country Spirit</div>
        <button class="btn btn-primary sans" id="newQuoteBtn" type="button">↻ Next Line</button>
      </div>
    </section>

    <!-- Fan Club Signup -->
    <section id="club">
      <div class="signup-card">
        <div>
          <h2 style="color: var(--gold-light); margin-bottom: 10px;">Join the Classic Country Crew</h2>
          <p style="color: var(--text-muted);">
            Save your spot for weekly throwback playlists, vinyl recommendations, and
            fan-club updates straight from the heart of country music.
          </p>
        </div>

        <form class="signup-form sans" id="fanForm">
          <input type="text" id="fanName" placeholder="Your name or cowboy handle" required />
          <input type="email" id="fanEmail" placeholder="Your email address" required />
          <button class="btn btn-primary" type="submit" style="justify-content: center;">
            ★ Join the Crew
          </button>
          <div class="form-msg" id="formMsg"></div>
        </form>
      </div>
    </section>
  </main>

  <footer class="sans">
    Built with pure HTML, CSS &amp; JavaScript • Tribute to Classic Country &amp; George Strait Fans
  </footer>

  <script>
    // ---- Data ----
    const tracks = [
      {
        title: "Amarillo by Morning",
        album: "Strait from the Heart",
        year: "1982",
        durationSec: 173,
        durationLabel: "2:53",
        note: "Fiddle-driven rodeo anthem widely regarded as one of the greatest country songs ever cut."
      },
      {
        title: "All My Ex's Live in Texas",
        album: "Ocean Front Property",
        year: "1987",
        durationSec: 199,
        durationLabel: "3:19",
        note: "Playful Texas swing classic that turned into an all-time sing-along favorite."
      },
      {
        title: "Check Yes or No",
        album: "Strait Out of the Box",
        year: "1995",
        durationSec: 200,
        durationLabel: "3:20",
        note: "Timeless small-town love story told from third-grade notes to forever."
      },
      {
        title: "The Chair",
        album: "Something Special",
        year: "1985",
        durationSec: 169,
        durationLabel: "2:49",
        note: "Smooth, story-first country songwriting built on one unforgettable barstool conversation."
      },
      {
        title: "I Cross My Heart",
        album: "Pure Country",
        year: "1992",
        durationSec: 210,
        durationLabel: "3:30",
        note: "Signature ballad from the beloved film soundtrack Pure Country."
      },
      {
        title: "Troubadour",
        album: "Troubadour",
        year: "2008",
        durationSec: 173,
        durationLabel: "2:53",
        note: "Reflective anthem celebrating a lifetime spent playing real country music."
      }
    ];

    const albums = [
      {
        title: "Strait Country",
        year: "1981",
        era: "80s",
        desc: "The debut album that kicked off the neotraditional country revival.",
        hit: "Key Track: Unwound"
      },
      {
        title: "Strait from the Heart",
        year: "1982",
        era: "80s",
        desc: "Packed with steel guitar, honky-tonk grit, and cowboy storytelling.",
        hit: "Key Track: Amarillo by Morning"
      },
      {
        title: "Ocean Front Property",
        year: "1987",
        era: "80s",
        desc: "First album in history to debut at No. 1 on the Billboard Top Country Albums chart.",
        hit: "Key Track: All My Ex's Live in Texas"
      },
      {
        title: "Pure Country",
        year: "1992",
        era: "90s",
        desc: "Soundtrack masterpiece that became one of the best-selling records of his career.",
        hit: "Key Track: I Cross My Heart"
      },
      {
        title: "C
