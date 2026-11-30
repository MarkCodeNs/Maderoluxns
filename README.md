[index.html](https://github.com/user-attachments/files/35638244/index.html)
<!DOCTYPE html>
<html lang="sr" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Madero Lux NS | Tretmani tela i oblikovanje — Novi Sad</title>
  <meta name="description" content="Madero Lux NS — maderoterapija, presoterapija, termo ćebe i EMS ZERO. Stručan pristup iza kojeg stoji Tea (završena medicina) i preko 3.000 zadovoljnih klijentkinja." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-deep: #071411;
      --bg-emerald: #0c221d;
      --bg-emerald-soft: #13332b;
      --bg-card: rgba(16, 41, 35, 0.78);
      --bg-card-hover: rgba(23, 59, 49, 0.92);
      --gold: #d6b16a;
      --gold-light: #edd298;
      --gold-dim: rgba(214, 177, 106, 0.2);
      --text-main: #f5f2eb;
      --text-muted: #b8c7c1;
      --border-subtle: rgba(214, 177, 106, 0.22);
      --border-strong: rgba(214, 177, 106, 0.48);
      --radius-xl: 28px;
      --radius-lg: 22px;
      --radius-md: 14px;
      --radius-sm: 10px;
      --shadow-gold: 0 20px 50px -16px rgba(214, 177, 106, 0.25);
      --shadow-deep: 0 24px 60px -20px rgba(0, 0, 0, 0.65);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-padding-top: 90px;
    }

    body {
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      background:
        radial-gradient(circle at 12% 8%, rgba(30, 96, 77, 0.45), transparent 44%),
        radial-gradient(circle at 88% 18%, rgba(214, 177, 106, 0.13), transparent 42%),
        linear-gradient(180deg, var(--bg-deep) 0%, var(--bg-emerald) 52%, var(--bg-deep) 100%);
      color: var(--text-main);
      line-height: 1.65;
      min-height: 100vh;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-serif {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-weight: 600;
      letter-spacing: 0.01em;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font-family: inherit;
      color: inherit;
    }

    .container {
      width: 100%;
      max-width: 1160px;
      margin: 0 auto;
      padding: 0 20px;
    }

    .ambient-orb {
      position: fixed;
      border-radius: 50%;
      filter: blur(95px);
      pointer-events: none;
      z-index: 0;
      animation: floatOrb 13s ease-in-out infinite alternate;
    }

    .orb-1 {
      width: 340px;
      height: 340px;
      background: rgba(214, 177, 106, 0.09);
      top: 7%;
      right: -80px;
    }

    .orb-2 {
      width: 430px;
      height: 430px;
      background: rgba(27, 118, 92, 0.22);
      bottom: 8%;
      left: -130px;
      animation-delay: -6s;
    }

    @keyframes floatOrb {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(-20px, 26px) scale(1.08); }
    }

    .urgency-bar {
      position: relative;
      z-index: 35;
      background: linear-gradient(90deg, rgba(214, 177, 106, 0.14), rgba(237, 210, 152, 0.25), rgba(214, 177, 106, 0.14));
      border-bottom: 1px solid var(--border-subtle);
      padding: 9px 16px;
      text-align: center;
      font-size: 0.84rem;
      color: var(--gold-light);
    }

    .urgency-bar strong {
      color: #ffffff;
      font-weight: 600;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 40;
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      background: rgba(7, 20, 17, 0.84);
      border-bottom: 1px solid rgba(214, 177, 106, 0.16);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 74px;
      gap: 14px;
    }

    .brand {
      display: flex;
      flex-direction: column;
    }

    .brand-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.7rem;
      font-weight: 700;
      line-height: 1;
      background: linear-gradient(120deg, var(--gold-light), var(--gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .brand-tag {
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 0.2em;
      color: var(--text-muted);
      margin-top: 3px;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 20px;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .nav-links a {
      position: relative;
      padding: 4px 0;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--gold-light);
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 1px;
      background: var(--gold);
      transition: width 0.25s ease;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 22px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.9rem;
      border: 1px solid transparent;
      cursor: pointer;
      transition: transform 0.24s ease, box-shadow 0.24s ease, background 0.24s ease, border-color 0.24s ease;
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold-light) 0%, var(--gold) 100%);
      color: #081713;
      box-shadow: 0 10px 26px -8px rgba(214, 177, 106, 0.55);
    }

    .btn-gold:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 32px -6px rgba(237, 210, 152, 0.72);
    }

    .btn-outline {
      background: rgba(214, 177, 106, 0.06);
      border-color: var(--border-subtle);
      color: var(--gold-light);
    }

    .btn-outline:hover {
      background: rgba(214, 177, 106, 0.15);
      border-color: var(--gold);
      transform: translateY(-2px);
    }

    .btn-sm {
      padding: 9px 14px;
      font-size: 0.8rem;
      border-radius: var(--radius-sm);
    }

    section {
      position: relative;
      z-index: 1;
      padding: 72px 0;
    }

    .hero {
      padding: 58px 0 48px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.22fr 0.78fr;
      gap: 34px;
      align-items: center;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(214, 177, 106, 0.11);
      border: 1px solid var(--border-subtle);
      color: var(--gold-light);
      font-size: 0.76rem;
      font-weight: 600;
      letter-spacing: 0.09em;
      text-transform: uppercase;
      margin-bottom: 18px;
    }

    .eyebrow-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--gold-light);
      box-shadow: 0 0 10px var(--gold-light);
    }

    .hero h1 {
      font-size: clamp(2.5rem, 5vw, 4.05rem);
      line-height: 1.06;
      margin-bottom: 18px;
    }

    .hero h1 span {
      background: linear-gradient(120deg, var(--gold-light), var(--gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-style: italic;
    }

    .hero p.lead {
      font-size: 1.04rem;
      color: var(--text-muted);
      max-width: 600px;
      margin-bottom: 26px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 30px;
    }

    .stats-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }

    .stat-box {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 16px;
      backdrop-filter: blur(10px);
    }

    .stat-num {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      font-weight: 700;
      color: var(--gold-light);
      line-height: 1.1;
    }

    .stat-label {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-top: 4px;
    }

    .spotlight-card {
      background: linear-gradient(160deg, rgba(21, 55, 46, 0.92), rgba(8, 22, 18, 0.96));
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-xl);
      padding: 28px;
      box-shadow: var(--shadow-gold), var(--shadow-deep);
      position: relative;
      overflow: hidden;
    }

    .spotlight-card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at top right, rgba(237, 210, 152, 0.16), transparent 60%);
      pointer-events: none;
    }

    .badge-gold {
      display: inline-block;
      background: var(--gold-dim);
      border: 1px solid var(--gold);
      color: var(--gold-light);
      font-size: 0.72rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 14px;
    }

    .spotlight-card h2 {
      font-size: 2.05rem;
      line-height: 1.12;
      margin-bottom: 8px;
    }

    .price-tag {
      display: flex;
      align-items: baseline;
      gap: 10px;
      margin: 14px 0 18px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .price-main {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.65rem;
      font-weight: 700;
      color: var(--gold-light);
      line-height: 1;
    }

    .price-note {
      font-size: 0.84rem;
      color: var(--text-muted);
    }

    .treatment-list {
      list-style: none;
      display: grid;
      gap: 10px;
      margin-bottom: 22px;
    }

    .treatment-list li {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 14px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(214, 177, 106, 0.15);
      font-size: 0.92rem;
    }

    .treatment-list span.meta {
      font-size: 0.78rem;
      color: var(--gold-light);
      font-weight: 600;
    }

    .section-head {
      max-width: 690px;
      margin-bottom: 38px;
    }

    .section-head h2 {
      font-size: clamp(2.1rem, 4vw, 3.05rem);
      line-height: 1.12;
      margin-bottom: 12px;
    }

    .section-head h2 span {
      color: var(--gold-light);
      font-style: italic;
    }

    .section-head p {
      color: var(--text-muted);
      font-size: 1rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 22px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 24px;
      backdrop-filter: blur(10px);
      transition: transform 0.28s ease, border-color 0.28s ease, background 0.28s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: var(--border-strong);
      background: var(--bg-card-hover);
    }

    .card-num {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.75rem;
      font-weight: 700;
      color: var(--gold);
      margin-bottom: 8px;
      line-height: 1.1;
    }

    .card h3 {
      font-size: 1.52rem;
      margin-bottom: 8px;
      color: #ffffff;
    }

    .card p {
      font-size: 0.92rem;
      color: var(--text-muted);
    }

    .service-thumb-wrap {
      width: 112px;
      height: 112px;
      margin: 0 auto 16px;
      border-radius: 50%;
      padding: 4px;
      background: linear-gradient(135deg, var(--gold-light), var(--gold), rgba(214, 177, 106, 0.25));
      box-shadow: 0 12px 28px -10px rgba(214, 177, 106, 0.45);
      position: relative;
      overflow: hidden;
      transition: transform 0.32s ease, box-shadow 0.32s ease;
    }

    .card:hover .service-thumb-wrap {
      transform: scale(1.05);
      box-shadow: 0 16px 34px -8px rgba(237, 210, 152, 0.6);
    }

    .service-thumb-inner {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 35%, #173c33, #071411);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .service-thumb-inner img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .service-thumb-fallback {
      width: 100%;
      height: 100%;
      display: none;
      align-items: center;
      justify-content: center;
    }

    .service-thumb-inner.is-fallback img {
      display: none;
    }

    .service-thumb-inner.is-fallback .service-thumb-fallback {
      display: flex;
    }

    .service-meta-line {
      display: flex;
      justify-content: center;
      align-items: center;
      flex-wrap: nowrap;
      white-space: nowrap;
      gap: 8px;
      margin-bottom: 10px;
      font-size: 0.78rem;
      font-weight: 600;
    }

    .guide-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .guide-card {
      background: linear-gradient(165deg, rgba(18, 46, 39, 0.84), rgba(8, 22, 18, 0.94));
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 26px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 18px;
      transition: transform 0.28s ease, border-color 0.28s ease;
    }

    .guide-card:hover {
      transform: translateY(-4px);
      border-color: var(--border-strong);
    }

    .guide-header {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .guide-meta-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 4px 12px;
      border-radius: 999px;
      background: rgba(214, 177, 106, 0.12);
      border: 1px solid var(--border-subtle);
      color: var(--gold-light);
      font-size: 0.78rem;
      font-weight: 600;
      margin-bottom: 10px;
    }

    .guide-points {
      display: grid;
      gap: 10px;
      border-top: 1px solid var(--border-subtle);
      padding-top: 16px;
    }

    .guide-point {
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid rgba(214, 177, 106, 0.14);
      border-radius: var(--radius-sm);
      padding: 11px 14px;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .guide-point strong {
      color: var(--gold-light);
      display: block;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      margin-bottom: 2px;
    }

    .guide-results-badge {
      background: linear-gradient(90deg, rgba(214, 177, 106, 0.16), rgba(214, 177, 106, 0.06));
      border-left: 3px solid var(--gold);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
      padding: 10px 14px;
      font-size: 0.86rem;
      color: var(--text-main);
    }

    .guide-results-badge strong {
      color: var(--gold-light);
    }

    .gallery-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      margin-bottom: 24px;
    }

    .filter-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .filter-btn {
      padding: 8px 16px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      background: rgba(255, 255, 255, 0.03);
      color: var(--text-muted);
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn.active,
    .filter-btn:hover {
      border-color: var(--gold);
      background: rgba(214, 177, 106, 0.18);
      color: var(--gold-light);
    }

    .gallery-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.28s ease, border-color 0.28s ease;
      cursor: pointer;
    }

    .gallery-card:hover {
      transform: translateY(-4px);
      border-color: var(--border-strong);
    }

    .gallery-media {
      aspect-ratio: 4 / 3;
      width: 100%;
      background: linear-gradient(155deg, rgba(22, 58, 48, 0.9), rgba(7, 20, 17, 0.96));
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      border-bottom: 1px solid var(--border-subtle);
    }

    .gallery-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .gallery-placeholder {
      padding: 20px;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.84rem;
    }

    .gallery-placeholder strong {
      display: block;
      color: var(--gold-light);
      font-size: 1rem;
      margin-bottom: 4px;
    }

    .gallery-body {
      padding: 18px;
    }

    .gallery-body h3 {
      font-size: 1.35rem;
      margin-bottom: 4px;
    }

    .gallery-body p {
      font-size: 0.86rem;
      color: var(--text-muted);
    }

    .medical-box {
      background: linear-gradient(135deg, rgba(214, 177, 106, 0.12), rgba(14, 43, 36, 0.9));
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-xl);
      padding: 34px;
      display: grid;
      grid-template-columns: 1.3fr 0.7fr;
      gap: 28px;
      align-items: center;
      box-shadow: var(--shadow-deep);
    }

    .medical-box h3 {
      font-size: 2.1rem;
      line-height: 1.12;
      margin-bottom: 12px;
      color: var(--gold-light);
    }

    .medical-box p {
      color: var(--text-main);
      margin-bottom: 12px;
      font-size: 0.96rem;
    }

    .callout-note {
      background: rgba(7, 20, 17, 0.78);
      border-left: 3px solid var(--gold);
      border-radius: 0 var(--radius-md) var(--radius-md) 0;
      padding: 18px;
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .callout-note strong {
      color: var(--gold-light);
      display: block;
      font-size: 1rem;
      margin-bottom: 6px;
    }

    .team-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 26px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 18px;
    }

    .team-role {
      font-size: 0.76rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--gold);
      font-weight: 600;
    }

    .team-phone {
      display: inline-block;
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.05rem;
      font-weight: 700;
      color: #ffffff;
      letter-spacing: 0.02em;
      margin-top: 2px;
    }

    .channel-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .channel-btn {
      flex: 1 1 auto;
      text-align: center;
      padding: 9px 12px;
      border-radius: var(--radius-sm);
      font-size: 0.82rem;
      font-weight: 600;
      border: 1px solid var(--border-subtle);
      background: rgba(255, 255, 255, 0.03);
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .channel-btn:hover {
      border-color: var(--gold);
      background: rgba(214, 177, 106, 0.16);
      color: var(--gold-light);
    }

    .partners-box {
      background: rgba(9, 25, 21, 0.88);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 28px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
      margin-top: 24px;
    }

    .partner-pill {
      padding: 14px 22px;
      border-radius: var(--radius-md);
      border: 1px solid rgba(214, 177, 106, 0.32);
      background: rgba(214, 177, 106, 0.06);
      display: flex;
      flex-direction: column;
      gap: 2px;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .partner-pill:hover {
      border-color: var(--gold);
      transform: translateY(-2px);
    }

    .partner-pill strong {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.35rem;
      color: var(--gold-light);
    }

    .partner-pill span {
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    footer {
      position: relative;
      z-index: 1;
      border-top: 1px solid var(--border-subtle);
      padding: 34px 0;
      color: var(--text-muted);
      font-size: 0.86rem;
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(4, 12, 10, 0.82);
      backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 540px;
      background: linear-gradient(165deg, #123129, #081814);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-xl);
      padding: 28px;
      box-shadow: var(--shadow-deep);
      position: relative;
    }

    .modal-close {
      position: absolute;
      top: 16px;
      right: 16px;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      border: 1px solid var(--border-subtle);
      background: rgba(255, 255, 255, 0.04);
      color: var(--gold-light);
      font-size: 1.1rem;
      cursor: pointer;
    }

    .modal-option {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 16px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-subtle);
      background: rgba(255, 255, 255, 0.03);
      margin-top: 12px;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .modal-option:hover {
      border-color: var(--gold);
      background: rgba(214, 177, 106, 0.1);
    }

    @media (max-width: 960px) {
      .hero-grid,
      .medical-box,
      .grid-4,
      .grid-3,
      .guide-grid {
        grid-template-columns: 1fr;
      }

      .grid-2 {
        grid-template-columns: 1fr;
      }

      .nav-links {
        display: none;
      }
    }

    @media (max-width: 580px) {
      .stats-row {
        grid-template-columns: 1fr;
      }

      .nav-actions .btn-outline {
        display: none;
      }
    }
  </style>
</head>
<body>
  <div class="ambient-orb orb-1" aria-hidden="true"></div>
  <div class="ambient-orb orb-2" aria-hidden="true"></div>

  <div class="urgency-bar" role="status">
    <strong>Termini se brzo popunjavaju</strong> — preporučujemo da svoj termin obezbedite unapred preko Bloommarks-a ili direktno kod Ivane i Tee.
  </div>

  <header>
    <div class="container nav-inner">
      <a href="#" class="brand" aria-label="Madero Lux NS početna">
        <span class="brand-name">Madero Lux NS</span>
        <span class="brand-tag">BY TEA • NOVI SAD</span>
      </a>

      <nav class="nav-links" aria-label="Glavna navigacija">
        <a href="#zasto-zene">Zašto tretmani</a>
        <a href="#cenovnik">Cenovnik</a>
        <a href="#detaljan-vodic">Vodič</a>
        <a href="#galerija">Galerija</a>
        <a href="#paketi">Paketi</a>
        <a href="#zakazivanje">Zakazivanje</a>
      </nav>

      <div class="nav-actions">
        <button type="button" class="btn btn-outline btn-sm" id="openBookingModalBtn">Brzi izbor</button>
        <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-gold btn-sm">
          Zakaži termin
        </a>
      </div>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Medicinski utemeljen pristup • Novi Sad
          </div>
          <h1>Vaše telo, naša briga — <span>rezultati</span> koje ćete zagrliti.</h1>
          <p class="lead">
            <strong>Madero Lux BY TEA</strong> spaja ciljane tretmane oblikovanja i drenaže sa stručnošću vlasnice <strong>Tee</strong>, koja je završila medicinu. Iza nas je <strong>preko 3.000 zadovoljnih klijentkinja</strong>, a zbog velikog interesovanja termini se popunjavaju unapred.
          </p>

          <div class="hero-actions">
            <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-gold">
              Online zakazivanje (Bloommarks)
            </a>
            <a href="#zakazivanje" class="btn btn-outline">
              Poziv / Viber / WhatsApp
            </a>
            <a href="https://www.instagram.com/maderoluxns/" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
              @maderoluxns
            </a>
          </div>

          <div class="stats-row">
            <div class="stat-box">
              <div class="stat-num">3.000+</div>
              <div class="stat-label">Zadovoljnih klijentkinja</div>
            </div>
            <div class="stat-box">
              <div class="stat-num">Medicina</div>
              <div class="stat-label">Stručna osnova vlasnice Tee</div>
            </div>
            <div class="stat-box">
              <div class="stat-num">8 Tretmana</div>
              <div class="stat-label">Individualno ili u paketu</div>
            </div>
          </div>
        </div>

        <aside class="spotlight-card" aria-label="Izdvojeni paket tretmana">
          <span class="badge-gold">Najtraženiji izbor • 4 tretmana po dolasku</span>
          <h2>Paket od 4 tretmana po dolasku</h2>
          <p style="color: var(--text-muted); font-size: 0.9rem;">
            Sve uradimo u jednom dolasku — po 30 minuta svakog tretmana za kompletan efekat.
          </p>

          <div class="price-tag">
            <div class="price-main">Samo 2.500 RSD</div>
            <div class="price-note"><span style="text-decoration: line-through; opacity: 0.65;">4.000 RSD</span> • ušteda 1.500 RSD</div>
          </div>

          <ul class="treatment-list">
            <li>
              <strong>Maderoterapija</strong>
              <span class="meta">30 min</span>
            </li>
            <li>
              <strong>Presoterapija</strong>
              <span class="meta">30 min</span>
            </li>
            <li>
              <strong>Termo ćebe</strong>
              <span class="meta">30 min</span>
            </li>
            <li>
              <strong>EMS ZERO</strong>
              <span class="meta">30 min</span>
            </li>
          </ul>

          <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-gold" style="width: 100%;">
            Rezerviši paket na Bloommarks-u
          </a>
        </aside>
      </div>
    </section>

    <section id="zasto-zene">
      <div class="container">
        <div class="section-head">
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Zašto žene treba da koriste ove tretmane
          </div>
          <h2>Šta ove procedure znače za <span>ženu</span> u svakodnevnom životu?</h2>
          <p>
            Žene često stavljaju porodicu, posao i obaveze na prvo mesto, dok telo trpi zadržavanje tečnosti, napetost i umor. Ciljani tretmani pomažu da se vrati osećaj lakoće, energije i samopouzdanja.
          </p>
        </div>

        <div class="grid-2">
          <article class="card">
            <div class="card-num">01</div>
            <h3>Olakšanje kod teških i otečenih nogu</h3>
            <p>
              Dugotrajno sedenje, stajanje na poslu ili hormonske promene često dovode do osećaja težine i zadržavanja vode. Limfna stimulacija i presoterapija pomažu da se višak tečnosti pokrene i donose primetno olakšanje.
            </p>
          </article>

          <article class="card">
            <div class="card-num">02</div>
            <h3>Bolja cirkulacija i negovaniji izgled kože</h3>
            <p>
              Stimulacija mikrocirkulacije podstiče dotok kiseonika i hranljivih materija u tkivo. Uz kontinuitet, koža postaje mekša, elastičnija i ujednačenija na dodir i pogled.
            </p>
          </article>

          <article class="card">
            <div class="card-num">03</div>
            <h3>Tonus mišića i rasterećenje od stresa</h3>
            <p>
              Kombinacija dubinskog zagrevanja, mišićne stimulacije i ritmičnog rada pomaže telu da otpusti napetost i dobije čvršći tonus — uz dragocenih sat-dva posvećenih isključivo vama.
            </p>
          </article>

          <article class="card">
            <div class="card-num">04</div>
            <h3>Samopouzdanje kroz postepen i siguran rad</h3>
            <p>
              Pravi rezultati dolaze postepeno i bezbedno. Kada žena vidi da brine o sebi na promišljen i bezbedan način, to se ogleda u stavu, raspoloženju i sigurnosti u sopstvenom telu.
            </p>
          </article>
        </div>
      </div>
    </section>

    <section id="cenovnik">
      <div class="container">
        <div class="section-head">
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Cenovnik pojedinačnih tretmana
          </div>
          <h2>Svaki tretman po <span>30 minuta — 1.000 RSD</span></h2>
          <p>
            Odaberite pojedinačni tretman ili kliknite na 2, 3 ili 4 tretmana u kalkulatoru ispod da odmah vidite paket cenu sa popustom.
          </p>
        </div>

        <div class="grid-4" id="servicesGrid">
          <!-- 1. Maderoterapija -->
          <article class="card service-card" data-service="Maderoterapija" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/Maderoterapija.jpg" alt="Maderoterapija — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <line x1="16" y1="64" x2="64" y2="16" stroke="#EDD298" stroke-width="3.2" stroke-linecap="round"/>
                      <rect x="24" y="34" width="32" height="12" rx="6" transform="rotate(-45 40 40)" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>Maderoterapija</h3>
              <p>Precizna masaža anatomski oblikovanim drvenim oklagijama za stimulaciju limfe, razbijanje celulita i oblikovanje kontura.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="Maderoterapija">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 2. Termo ćebe -->
          <article class="card service-card" data-service="Termo ćebe" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/termocebe.png" alt="Termo ćebe — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <rect x="18" y="38" width="44" height="22" rx="8" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                      <path d="M30 31C28 27 32 24 30 20M40 31C38 27 42 24 40 20M50 31C48 27 52 24 50 20" stroke="#EDD298" stroke-width="2.4" stroke-linecap="round"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>Termo ćebe</h3>
              <p>Dubinsko infracrveno zagrevanje koje podstiče detoksikaciju znojenjem, opušta napete mišiće i ubrzava cirkulaciju.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="Termo ćebe">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 3. Presoterapija -->
          <article class="card service-card" data-service="Presoterapija" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/Presoterapija.jpg" alt="Presoterapija — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <path d="M27 16H37L35 55L41 61H24L27 16Z" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4" stroke-linejoin="round"/>
                      <path d="M45 16H55L53 55L59 61H42L45 16Z" fill="rgba(214,177,106,0.22)" stroke="#EDD298" stroke-width="2.4" stroke-linejoin="round"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>Presoterapija</h3>
              <p>Aparativna limfna drenaža kontrolisanim talasima vazduha koja izbacuje višak tečnosti i donosi trenutnu lakoću u nogama.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="Presoterapija">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 4. Laserska lipoliza -->
          <article class="card service-card" data-service="Laserska lipoliza" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/laserska lipoliza.jpg" alt="Laserska lipoliza — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <rect x="22" y="20" width="36" height="16" rx="6" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                      <line x1="30" y1="36" x2="26" y2="58" stroke="#EDD298" stroke-width="2.2" stroke-linecap="round"/>
                      <line x1="40" y1="36" x2="40" y2="62" stroke="#EDD298" stroke-width="2.4" stroke-linecap="round"/>
                      <line x1="50" y1="36" x2="54" y2="58" stroke="#EDD298" stroke-width="2.2" stroke-linecap="round"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>Laserska lipoliza</h3>
              <p>Neinvazivni hladni laser koji ciljano deluje na lokalizovane masne naslage i pomaže smanjenju obima bez bola i oporavka.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="Laserska lipoliza">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 5. Kavitacija -->
          <article class="card service-card" data-service="Kavitacija" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/kavitacija.jpg" alt="Kavitacija — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <path d="M35 16H45V32L52 40H28L35 32V16Z" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4" stroke-linejoin="round"/>
                      <path d="M24 49C34 54 46 54 56 49M20 57C33 63 47 63 60 57" stroke="#EDD298" stroke-width="2.2" stroke-linecap="round"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>Kavitacija</h3>
              <p>Ultrazvučni tretman za ciljano oblikovanje kritičnih regija (stomak, bokovi, butine) uz vidljivo smanjenje obima.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="Kavitacija">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 6. Radiotalasni lifting -->
          <article class="card service-card" data-service="Radiotalasni lifting" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/Radiotalasni lifting.jpg" alt="Radiotalasni lifting — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <circle cx="40" cy="40" r="22" stroke="#D6B16A" stroke-width="2" stroke-dasharray="4 4"/>
                      <path d="M24 44C30 34 50 34 56 44" stroke="#EDD298" stroke-width="2.6" stroke-linecap="round"/>
                      <circle cx="40" cy="48" r="4.5" fill="#EDD298"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>Radiotalasni lifting</h3>
              <p>Stimulacija prirodnog kolagena i elastina za zatezanje opuštene kože, bolji tonus i glatku teksturu tretirane zone.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="Radiotalasni lifting">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 7. EMS ZERO -->
          <article class="card service-card" data-service="EMS ZERO" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/EMS ZERO.jpg" alt="EMS ZERO — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <rect x="18" y="28" width="44" height="24" rx="12" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                      <path d="M41 22L34 40H41L39 58L47 38H40L41 22Z" fill="#EDD298"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>EMS ZERO</h3>
              <p>Elektromagnetna stimulacija visokog intenziteta koja izaziva duboke mišićne kontrakcije za zatezanje i jačanje muskulature.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="EMS ZERO">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>

          <!-- 8. G5 masaža -->
          <article class="card service-card" data-service="G5 masaža" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px; text-align: center;">
            <div>
              <div class="service-thumb-wrap">
                <div class="service-thumb-inner">
                  <img src="images/G5 masaža.jpg" alt="G5 masaža — Madero Lux NS" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                  <div class="service-thumb-fallback" aria-hidden="true">
                    <svg width="54" height="54" viewBox="0 0 80 80" fill="none">
                      <circle cx="40" cy="40" r="15" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                      <circle cx="40" cy="40" r="23" stroke="#EDD298" stroke-width="1.8" stroke-dasharray="3 4"/>
                    </svg>
                  </div>
                </div>
              </div>
              <div class="service-meta-line">
                <span style="padding: 3px 10px; border-radius: 999px; background: rgba(214,177,106,0.12); color: var(--gold-light); border: 1px solid var(--border-subtle);">30 min</span>
                <span style="color: var(--gold-light); font-size: 0.94rem;">1.000 RSD</span>
              </div>
              <h3>G5 masaža</h3>
              <p>Dubinska vibro-masaža koja razbija tvrdokorne masne naslage, opušta zategnute mišiće i intenzivno podstiče prokrvljenost.</p>
            </div>
            <div style="display: flex; gap: 8px; margin-top: 6px;">
              <button type="button" class="channel-btn toggle-combo-btn" data-name="G5 masaža">+ U paket</button>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="channel-btn" style="background: rgba(214,177,106,0.12); color: var(--gold-light);">Zakaži</a>
            </div>
          </article>
        </div>

        <!-- Interactive Build Your Own Package Calculator -->
        <div class="spotlight-card" style="margin-top: 32px;" id="comboBuilder">
          <div style="display: flex; flex-wrap: wrap; justify-content: space-between; align-items: flex-start; gap: 20px;">
            <div style="max-width: 620px;">
              <span class="badge-gold">Interaktivni kalkulator paketa</span>
              <h3 style="font-size: 2rem; line-height: 1.15; margin-bottom: 8px;">Sastavite svoj paket po dolasku</h3>
              <p style="color: var(--text-muted); font-size: 0.92rem;">
                Kliknite na dugme <strong>„+ U paket“</strong> kod bilo kog od 8 tretmana iznad (ili izaberite brzi preset) i sistem automatski obračunava paket popust:
                <strong>2 tretmana = 1.500 RSD</strong> • <strong>3 tretmana = 2.000 RSD</strong> • <strong>4 tretmana = 2.500 RSD</strong>.
              </p>
            </div>

            <div style="display: flex; flex-wrap: wrap; gap: 8px;">
              <button type="button" class="btn btn-outline btn-sm" id="presetSignatureBtn">Preset: 4 hit tretmana (2.500 RSD)</button>
              <button type="button" class="btn btn-outline btn-sm" id="clearComboBtn">Poništi izbor</button>
            </div>
          </div>

          <div id="selectedChips" style="display: flex; flex-wrap: wrap; gap: 8px; margin: 18px 0; min-height: 36px; align-items: center;"></div>

          <div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; padding-top: 16px; border-top: 1px solid var(--border-subtle);">
            <div>
              <div style="font-size: 0.82rem; color: var(--text-muted);" id="comboSummaryLabel">Odabrano: 0 tretmana</div>
              <div style="display: flex; align-items: baseline; gap: 12px;">
                <span class="price-main" style="font-size: 2.2rem;" id="comboFinalPrice">0 RSD</span>
                <span style="font-size: 0.85rem; color: var(--gold-light);" id="comboSavingsLabel"></span>
              </div>
            </div>

            <div style="display: flex; flex-wrap: wrap; gap: 10px;">
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-gold">
                Zakaži na Bloommarks-u
              </a>
              <a href="https://wa.me/381691805499" target="_blank" rel="noopener noreferrer" class="btn btn-outline" id="sendComboWhatsApp">
                Pošalji izbor na WhatsApp
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="detaljan-vodic">
      <div class="container">
        <div class="section-head">
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Detaljan vodič kroz tretmane
          </div>
          <h2>Kako deluje svaka usluga, <span>zašto je dobra</span> i kada se vide rezultati?</h2>
          <p>
            Upoznavanje sa mehanizmom svakog tretmana pomaže vam da lakše odaberete idealnu kombinaciju za svoje telo i ciljeve — uz stručnu preporuku našeg tima.
          </p>
        </div>

        <div class="guide-grid">
          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/Maderoterapija.jpg" alt="Maderoterapija" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <line x1="16" y1="64" x2="64" y2="16" stroke="#EDD298" stroke-width="3.2" stroke-linecap="round"/>
                        <rect x="24" y="34" width="32" height="12" rx="6" transform="rotate(-45 40 40)" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">Maderoterapija</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Intenzivna ručna tehnika specijalno oblikovanim drvenim elementima koja ciljano stimuliše limfni sistem, razbija fibrozne nakupine celulita i preoblikuje konture nogu, zadnjice i struka.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobra za žene</strong>
                  Žene su prirodno sklonije zadržavanju vode i pojavi celulita u donjem delu tela. Maderoterapija podstiče cirkulaciju, zateže kožu i vraća osećaj lakoće u nogama bez agresivnih metoda.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Već nakon 1. do 3. tretmana oseća se rasterećenje i manja otečenost, dok se vidljivo zaglađivanje kože i oblikovanje obima primećuju u seriji od 5 do 10 dolazaka.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/termocebe.png" alt="Termo ćebe" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <rect x="18" y="38" width="44" height="22" rx="8" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                        <path d="M30 31C28 27 32 24 30 20M40 31C38 27 42 24 40 20M50 31C48 27 52 24 50 20" stroke="#EDD298" stroke-width="2.4" stroke-linecap="round"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">Termo ćebe</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Kontrolisano dubinsko zagrevanje tela podstiče znojenje, širi krvne sudove, ubrzava lokalni metabolizam i priprema tkivo za maksimalan učinak drenažnih i anticelulit tretmana.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobro za žene</strong>
                  Odlično je za žene koje osećaju ukočenost, hladnu perifernu cirkulaciju, zadržavanje tečnosti ili hroničan stres — istovremeno detoksikuje organizam i dubinski opušta muskulaturu.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Osećaj lakoće, opuštenosti i smanjenja nadutosti javlja se odmah nakon prvog tretmana, a u paketu sa maderoterapijom ubrzava gubitak centimetara.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/Presoterapija.jpg" alt="Presoterapija" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <path d="M27 16H37L35 55L41 61H24L27 16Z" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4" stroke-linejoin="round"/>
                        <path d="M45 16H55L53 55L59 61H42L45 16Z" fill="rgba(214,177,106,0.22)" stroke="#EDD298" stroke-width="2.4" stroke-linejoin="round"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">Presoterapija</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Aparativna sekvencijalna limfna drenaža koja blagim, ritmičnim talasima pritiska pokreće limfu od stopala naviše i pomaže telu da prirodno izbaci nakupljenu tečnost i toksine.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobra za žene</strong>
                  Idealna za žene koje dugo sede u kancelariji, mnogo stoje ili imaju osećaj „olovnih“ i otečenih nogu. Poboljšava vensku i limfnu cirkulaciju i pojačava efekat svih drugih tretmana.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Olakšanje u nogama i osećaj rasterećenja primećuju se odmah posle prvih 30 minuta, dok se smanjenje obima usled zadržane vode vidi već posle 2–4 dolaska.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/laserska lipoliza.jpg" alt="Laserska lipoliza" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <rect x="22" y="20" width="36" height="16" rx="6" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                        <line x1="40" y1="36" x2="40" y2="62" stroke="#EDD298" stroke-width="2.4" stroke-linecap="round"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">Laserska lipoliza</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Neinvazivna energija lasera deluje direktno na masne ćelije u potkožnom sloju, podstičući oslobađanje njihovog sadržaja koji organizam potom prirodno metaboliše i eliminiše.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobra za žene</strong>
                  Omogućava ciljano delovanje na uporne zone (donji stomak, unutrašnja strana butina, bokovi, nadlaktice) gde dijeta i trening najsporije daju promenu — potpuno bezbolno i bez oporavka.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Prve promene u mekoći tkiva i obimu uočavaju se nakon 3 do 4 tretmana, a pun efekat oblikovanja postiže se kroz seriju od 6 do 8 dolazaka.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/kavitacija.jpg" alt="Kavitacija" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <path d="M35 16H45V32L52 40H28L35 32V16Z" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4" stroke-linejoin="round"/>
                        <path d="M24 49C34 54 46 54 56 49" stroke="#EDD298" stroke-width="2.2" stroke-linecap="round"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">Kavitacija</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Niskofrekventni ultrazvučni talasi ciljano razgrađuju lokalizovane masne naslage i neravnine, čime se direktno smanjuje obim tretirane regije bez hirurške intervencije.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobra za žene</strong>
                  Savršena za reoblikovanje struka, stomaka i bokova kada želite konkretan gubitak u centimetrima, naročito kada se odmah nakon nje uradi limfna drenaža ili maderoterapija.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Smanjenje obima često se meri već nakon 1. do 3. tretmana, dok serija od 4 do 6 dolazaka daje jasnu, stabilnu promenu siluete.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/Radiotalasni lifting.jpg" alt="Radiotalasni lifting" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <circle cx="40" cy="40" r="22" stroke="#D6B16A" stroke-width="2" stroke-dasharray="4 4"/>
                        <path d="M24 44C30 34 50 34 56 44" stroke="#EDD298" stroke-width="2.6" stroke-linecap="round"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">Radiotalasni lifting</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Kontrolisana radiofrekventna energija zagreva dublje slojeve dermisa, zateže postojeća kolagenska vlakna i podstiče stvaranje novog kolagena i elastina.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobar za žene</strong>
                  Nezamenljiv kada koži nedostaje čvrstina — posle mršavljenja, porođaja ili usled prirodnog gubitka tonusa. Vraća jedrinu, glatkoću i zategnutiji izgled kože lica i tela.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Trenutni efekat blagog zatezanja vidi se odmah posle tretmana, dok se dugoročna sinteza novog kolagena razvija tokom 3 do 6 nedelja kroz seriju tretmana.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/EMS ZERO.jpg" alt="EMS ZERO" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <rect x="18" y="28" width="44" height="24" rx="12" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                        <path d="M41 22L34 40H41L39 58L47 38H40L41 22Z" fill="#EDD298"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">EMS ZERO</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Fokusirana elektromagnetna stimulacija izaziva hiljade dubokih supramaksimalnih mišićnih kontrakcija u 30 minuta, čime istovremeno jača mišićna vlakna i podstiče potrošnju masnoća.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobar za žene</strong>
                  Podiže i učvršćuje gluteus, zateže stomak i poboljšava držanje tela čak i kada nemate vremena za naporne treninge u teretani — bez opterećenja zglobova i kičme.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Čvršći tonus mišića oseća se već nakon 2. tretmana, a vidljivo podizanje i definicija regije postižu se u ciklusu od 4 do 6 dolazaka.
            </div>
          </article>

          <article class="guide-card">
            <div>
              <div class="guide-header">
                <div class="service-thumb-wrap">
                  <div class="service-thumb-inner">
                    <img src="images/G5 masaža.jpg" alt="G5 masaža" loading="lazy" onerror="this.parentElement.classList.add('is-fallback')" />
                    <div class="service-thumb-fallback" aria-hidden="true">
                      <svg width="48" height="48" viewBox="0 0 80 80" fill="none">
                        <circle cx="40" cy="40" r="15" fill="rgba(214,177,106,0.22)" stroke="#D6B16A" stroke-width="2.4"/>
                        <circle cx="40" cy="40" r="23" stroke="#EDD298" stroke-width="1.8" stroke-dasharray="3 4"/>
                      </svg>
                    </div>
                  </div>
                </div>
                <span class="guide-meta-pill">30 min • 1.000 RSD</span>
                <h3 style="font-size: 1.75rem; margin-bottom: 6px;">G5 masaža</h3>
              </div>

              <div class="guide-points">
                <div class="guide-point">
                  <strong>Zašto se radi</strong>
                  Intenzivna dubinska vibro-masaža sa anatomskim aplikatorima koja prodire u dublje slojeve tkiva, razbija tvrdokorni celulit i snažno podstiče lokalnu cirkulaciju i drenažu.
                </div>
                <div class="guide-point">
                  <strong>Zašto je dobra za žene</strong>
                  Odlična je kod upornog, zbijenog celulita na butinama i zadnjici, ali i za opuštanje duboke mišićne napetosti u leđima i nogama posle napornog dana.
                </div>
              </div>
            </div>

            <div class="guide-results-badge">
              <strong>Koliko brzo daje rezultate:</strong> Koža je odmah prokrvljenija i mekša, a vidljivo smanjenje „pomorandžine kore“ dolazi već nakon 3 do 5 tretmana.
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="galerija">
      <div class="container">
        <div class="section-head">
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Galerija radova
          </div>
          <h2>Rezultati i atmosfera iz <span>Madero Lux NS</span></h2>
          <p>
            Slike se učitavaju iz foldera <strong>images/galerija/</strong> preko niza <code>GALLERY_ITEMS</code> u kodu — kada ubaciš nove fajlove, samo ih dodaj u niz i odmah se pojavljuju u galeriji.
          </p>
        </div>

        <div class="gallery-toolbar">
          <div class="filter-group" role="tablist" aria-label="Filter galerije">
            <button type="button" class="filter-btn active" data-filter="sve">Sve slike</button>
            <button type="button" class="filter-btn" data-filter="rezultati">Rezultati tretmana</button>
            <button type="button" class="filter-btn" data-filter="ambijent">Salon i oprema</button>
          </div>
          <span style="font-size: 0.82rem; color: var(--text-muted);">Kliknite na bilo koju sliku za uvećan prikaz</span>
        </div>

        <div class="grid-3" id="galleryGrid"></div>
      </div>
    </section>

    <section id="paketi">
      <div class="container">
        <div class="section-head">
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Specijalni paketi po dolasku
          </div>
          <h2>Kombinacije tretmana uz <span>značajnu uštedu</span></h2>
          <p>
            Svi tretmani u okviru paketa rade se u istom dolasku — maksimalan efekat za vaše telo i vaš budžet.
          </p>
        </div>

        <div class="grid-2" style="margin-bottom: 22px;">
          <div class="card" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px;">
            <div>
              <span class="badge-gold">Kombinacija po izboru</span>
              <h3>Kombinacija 2 tretmana po izboru</h3>
              <p>Izaberite bilo koja 2 tretmana iz cenovnika (2 × 30 min = 60 minuta nege u jednom dolasku).</p>
            </div>
            <div style="display: flex; align-items: baseline; justify-content: space-between; padding-top: 14px; border-top: 1px solid var(--border-subtle);">
              <div>
                <span style="font-family: 'Cormorant Garamond', serif; font-size: 2.2rem; font-weight: 700; color: var(--gold-light);">1.500 RSD</span>
                <span style="font-size: 0.82rem; color: var(--text-muted); margin-left: 8px; text-decoration: line-through;">2.000 RSD</span>
              </div>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-outline btn-sm">Zakaži paket</a>
            </div>
          </div>

          <div class="card" style="display: flex; flex-direction: column; justify-content: space-between; gap: 16px;">
            <div>
              <span class="badge-gold">Kombinacija po izboru</span>
              <h3>Kombinacija 3 tretmana po izboru</h3>
              <p>Izaberite bilo koja 3 tretmana iz cenovnika (3 × 30 min = 90 minuta kompletne nege po dolasku).</p>
            </div>
            <div style="display: flex; align-items: baseline; justify-content: space-between; padding-top: 14px; border-top: 1px solid var(--border-subtle);">
              <div>
                <span style="font-family: 'Cormorant Garamond', serif; font-size: 2.2rem; font-weight: 700; color: var(--gold-light);">2.000 RSD</span>
                <span style="font-size: 0.82rem; color: var(--text-muted); margin-left: 8px; text-decoration: line-through;">3.000 RSD</span>
              </div>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-outline btn-sm">Zakaži paket</a>
            </div>
          </div>
        </div>

        <div class="spotlight-card">
          <div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 22px;">
            <div style="max-width: 650px;">
              <span class="badge-gold">Specijalna ponuda • Sve uradimo po dolasku</span>
              <h3 style="font-size: 2.2rem; margin-bottom: 8px;">Paket od 4 tretmana po dolasku</h3>
              <p style="color: var(--text-main); font-size: 0.98rem; margin-bottom: 6px;">
                <strong>Maderoterapija + Presoterapija + Termo ćebe + EMS ZERO</strong> (svaki tretman po 30 minuta).
              </p>
              <p style="color: var(--text-muted); font-size: 0.9rem;">
                Sinergija ručne drenaže, limfne presoterapije, dubinskog zagrevanja i mišićne stimulacije u jednoj poseti.
              </p>
            </div>

            <div style="text-align: left;">
              <div style="font-size: 0.82rem; color: var(--text-muted); text-decoration: line-through;">Redovna cena: 4.000 RSD</div>
              <div class="price-main" style="margin: 4px 0 12px;">Samo 2.500 RSD</div>
              <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-gold">
                Rezerviši paket od 4 tretmana
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="strucnost">
      <div class="container">
        <div class="medical-box">
          <div>
            <div class="eyebrow">
              <span class="eyebrow-dot"></span>
              Medicinska osnova i iskustvo
            </div>
            <h3>Vlasnica Tea je završila medicinu — prednost koja pravi razliku</h3>
            <p>
              Razumevanje anatomije, venske i limfne cirkulacije, kao i reakcija organizma ključni su za bezbedan i pametan rad sa klijentkinjama. Činjenica da je vlasnica <strong>Tea završila medicinu</strong> uliva dodatnu sigurnost i poverenje od prvog razgovora.
            </p>
            <p style="margin-bottom: 0; color: var(--text-muted);">
              Sa <strong>preko 3.000 zadovoljnih klijentkinja</strong>, salon gradi reputaciju na posvećenosti, tačnosti i jasnim preporukama prilagođenim svakoj ženi.
            </p>
          </div>

          <div class="callout-note">
            <strong>Zbog velike potražnje, rezervišite unapred</strong>
            Termini u salonu Madero Lux NS su često popunjeni po nekoliko dana ili nedelja unapred. Da biste uskladili željeni termin sa svojim rasporedom, najbolje je da zakažete na vreme.
          </div>
        </div>
      </div>
    </section>

    <section id="zakazivanje">
      <div class="container">
        <div class="section-head">
          <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            Zakazivanje termina
          </div>
          <h2>Rezervišite svoj termin <span>na vreme</span></h2>
          <p>
            Izaberite direktan online kalendar na Bloommarks-u ili se javite telefonom, putem Vibera ili WhatsApp-a Ivani ili Tei.
          </p>
        </div>

        <div class="grid-2">
          <div class="team-card">
            <div>
              <div class="team-role">Zakazivanje &amp; Informacije</div>
              <h3 style="font-size: 1.8rem; margin: 4px 0 6px;">Ivana</h3>
              <a href="tel:+381691805499" class="team-phone">069 180 5499</a>
            </div>
            <div class="channel-row">
              <a href="tel:+381691805499" class="channel-btn">Poziv</a>
              <a href="viber://chat?number=%2B381691805499" class="channel-btn">Viber</a>
              <a href="https://wa.me/381691805499" target="_blank" rel="noopener noreferrer" class="channel-btn">WhatsApp</a>
            </div>
          </div>

          <div class="team-card">
            <div>
              <div class="team-role">Vlasnica • Završena medicina</div>
              <h3 style="font-size: 1.8rem; margin: 4px 0 6px;">Tea</h3>
              <a href="tel:+381616577716" class="team-phone">061 657 7716</a>
            </div>
            <div class="channel-row">
              <a href="tel:+381616577716" class="channel-btn">Poziv</a>
              <a href="viber://chat?number=%2B381616577716" class="channel-btn">Viber</a>
              <a href="https://wa.me/381616577716" target="_blank" rel="noopener noreferrer" class="channel-btn">WhatsApp</a>
            </div>
          </div>
        </div>

        <div class="card" style="margin-top: 22px; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 18px;">
          <div>
            <h3 style="font-size: 1.6rem; margin-bottom: 4px;">Online zakazivanje i Instagram profil</h3>
            <p>Brza rezervacija na <strong>Bloommarks</strong> platformi ili aktuelne objave na <strong>@maderoluxns</strong>.</p>
          </div>
          <div style="display: flex; flex-wrap: wrap; gap: 12px;">
            <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="btn btn-gold">
              Bloommarks zakazivanje
            </a>
            <a href="https://www.instagram.com/maderoluxns/" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
              Instagram @maderoluxns
            </a>
          </div>
        </div>

        <div class="partners-box">
          <div>
            <div class="eyebrow" style="margin-bottom: 6px;">
              <span class="eyebrow-dot"></span>
              Partneri
            </div>
            <h3 style="font-size: 1.65rem;">Bloommarks &amp; Akademija Milagro</h3>
          </div>
          <div style="display: flex; flex-wrap: wrap; gap: 14px;">
            <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="partner-pill">
              <strong>Bloommarks</strong>
              <span>Partner • Online zakazivanje</span>
            </a>
            <div class="partner-pill">
              <strong>Akademija Milagro</strong>
              <span>Partner</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <div>
        <strong style="color: var(--gold-light);">Madero Lux BY TEA</strong> • Novi Sad • <em>Zagrlite svoje telo rezultatom</em> • Preko 3.000 zadovoljnih klijentkinja
      </div>
      <div>
        Partneri: <strong>Bloommarks</strong> &amp; <strong>Akademija Milagro</strong> • <a href="https://www.instagram.com/maderoluxns/" target="_blank" rel="noopener noreferrer" style="color: var(--gold-light);">@maderoluxns</a>
      </div>
    </div>
  </footer>

  <!-- Quick Booking Modal -->
  <div class="modal-backdrop" id="bookingModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-card">
      <button type="button" class="modal-close" id="closeBookingModal" aria-label="Zatvori prozor">&times;</button>
      <div class="eyebrow" style="margin-bottom: 8px;">
        <span class="eyebrow-dot"></span>
        Brzo povezivanje
      </div>
      <h3 id="modalTitle" style="font-size: 1.9rem; margin-bottom: 6px;">Izaberite način zakazivanja</h3>
      <p style="color: var(--text-muted); font-size: 0.9rem;">
        Termini se brzo popunjavaju — izaberite online rezervaciju ili direktan kontakt.
      </p>

      <a href="https://bloommarks.app/saloni/maderoluxns" target="_blank" rel="noopener noreferrer" class="modal-option">
        <div>
          <strong style="color: var(--gold-light); display: block;">Bloommarks Online Zakazivanje</strong>
          <span style="font-size: 0.8rem; color: var(--text-muted);">bloommarks.app/saloni/maderoluxns</span>
        </div>
        <span class="btn btn-gold btn-sm">Otvori</span>
      </a>

      <div class="modal-option" style="flex-direction: column; align-items: stretch;">
        <div style="display: flex; justify-content: space-between; align-items: center;">
          <strong>Ivana — 069 180 5499</strong>
          <span style="font-size: 0.78rem; color: var(--gold-light);">Zakazivanje</span>
        </div>
        <div class="channel-row" style="margin-top: 10px;">
          <a href="tel:+381691805499" class="channel-btn">Poziv</a>
          <a href="viber://chat?number=%2B381691805499" class="channel-btn">Viber</a>
          <a href="https://wa.me/381691805499" target="_blank" rel="noopener noreferrer" class="channel-btn">WhatsApp</a>
        </div>
      </div>

      <div class="modal-option" style="flex-direction: column; align-items: stretch;">
        <div style="display: flex; justify-content: space-between; align-items: center;">
          <strong>Tea — 061 657 7716</strong>
          <span style="font-size: 0.78rem; color: var(--gold-light);">Vlasnica • Medicina</span>
        </div>
        <div class="channel-row" style="margin-top: 10px;">
          <a href="tel:+381616577716" class="channel-btn">Poziv</a>
          <a href="viber://chat?number=%2B381616577716" class="channel-btn">Viber</a>
          <a href="https://wa.me/381616577716" target="_blank" rel="noopener noreferrer" class="channel-btn">WhatsApp</a>
        </div>
      </div>
    </div>
  </div>

  <!-- Lightbox Modal for Gallery -->
  <div class="modal-backdrop" id="lightboxModal" role="dialog" aria-modal="true" aria-labelledby="lightboxTitle">
    <div class="modal-card" style="max-width: 640px;">
      <button type="button" class="modal-close" id="closeLightboxModal" aria-label="Zatvori prikaz slike">&times;</button>
      <div id="lightboxMediaWrap" style="border-radius: var(--radius-md); overflow: hidden; margin-bottom: 14px; background: rgba(7, 20, 17, 0.9); border: 1px solid var(--border-subtle); max-height: 420px; display: flex; align-items: center; justify-content: center;"></div>
      <h3 id="lightboxTitle" style="font-size: 1.8rem; margin-bottom: 6px;"></h3>
      <p id="lightboxCaption" style="color: var(--text-muted); font-size: 0.92rem;"></p>
    </div>
  </div>

  <script>
    /* =========================================================================
       SPISAK SLIKA ZA GALERIJU — ovde kasnije samo dodaj nove stavke
       Ubaci slike u folder: images/galerija/
       ========================================================================= */
    const GALLERY_ITEMS = [
      {
        src: "images/galerija/rad-1.jpg",
        title: "Oblikovanje i drenaža — primer 01",
        category: "rezultati",
        caption: "Ubaci svoj fajl images/galerija/rad-1.jpg i upiši opis rezultata."
      },
      {
        src: "images/galerija/rad-2.jpg",
        title: "Oblikovanje i drenaža — primer 02",
        category: "rezultati",
        caption: "Ubaci svoj fajl images/galerija/rad-2.jpg i upiši opis rezultata."
      },
      {
        src: "images/galerija/salon-1.jpg",
        title: "Radna atmosfera — Madero Lux NS",
        category: "ambijent",
        caption: "Ubaci svoj fajl images/galerija/salon-1.jpg za prikaz salona i opreme."
      }
    ];

    (function initBookingModal() {
      const modal = document.getElementById('bookingModal');
      const openBtns = [document.getElementById('openBookingModalBtn')].filter(Boolean);
      const closeBtn = document.getElementById('closeBookingModal');

      if (!modal || !closeBtn) return;

      const openModal = () => modal.classList.add('open');
      const closeModal = () => modal.classList.remove('open');

      openBtns.forEach((btn) => btn.addEventListener('click', openModal));
      closeBtn.addEventListener('click', closeModal);

      modal.addEventListener('click', (event) => {
        if (event.target === modal) closeModal();
      });

      document.addEventListener('keydown', (event) => {
        if (event.key === 'Escape' && modal.classList.contains('open')) closeModal();
      });
    })();

    (function initGallery() {
      const grid = document.getElementById('galleryGrid');
      const filterBtns = document.querySelectorAll('.filter-btn');
      const lightbox = document.getElementById('lightboxModal');
      const lightboxClose = document.getElementById('closeLightboxModal');
      const lightboxMediaWrap = document.getElementById('lightboxMediaWrap');
      const lightboxTitle = document.getElementById('lightboxTitle');
      const lightboxCaption = document.getElementById('lightboxCaption');

      if (!grid) return;

      let activeFilter = 'sve';

      function openLightbox(item, hasImage) {
        if (!lightbox || !lightboxMediaWrap || !lightboxTitle || !lightboxCaption) return;
        lightboxTitle.textContent = item.title;
        lightboxCaption.textContent = item.caption;
        lightboxMediaWrap.innerHTML = hasImage
          ? `<img src="${item.src}" alt="${item.title}" style="width: 100%; max-height: 420px; object-fit: contain; display: block;" />`
          : `<div class="gallery-placeholder" style="padding: 40px 24px;"><strong>${item.title}</strong><span>Putanja: ${item.src}</span></div>`;
        lightbox.classList.add('open');
      }

      if (lightbox && lightboxClose) {
        const closeLb = () => lightbox.classList.remove('open');
        lightboxClose.addEventListener('click', closeLb);
        lightbox.addEventListener('click', (e) => {
          if (e.target === lightbox) closeLb();
        });
        document.addEventListener('keydown', (e) => {
          if (e.key === 'Escape' && lightbox.classList.contains('open')) closeLb();
        });
      }

      function renderGallery() {
        const filtered = activeFilter === 'sve'
          ? GALLERY_ITEMS
          : GALLERY_ITEMS.filter((item) => item.category === activeFilter);

        grid.innerHTML = '';

        filtered.forEach((item) => {
          const card = document.createElement('article');
          card.className = 'gallery-card';

          const media = document.createElement('div');
          media.className = 'gallery-media';

          const placeholder = document.createElement('div');
          placeholder.className = 'gallery-placeholder';
          placeholder.innerHTML = `<strong>${item.title}</strong><span>Dodaj fajl u <code>${item.src}</code></span>`;

          const img = document.createElement('img');
          img.src = item.src;
          img.alt = item.title;
          img.loading = 'lazy';

          let loaded = false;
          img.addEventListener('load', () => {
            loaded = true;
            placeholder.style.display = 'none';
          });
          img.addEventListener('error', () => {
            loaded = false;
            img.style.display = 'none';
            placeholder.style.display = 'block';
          });

          media.appendChild(img);
          media.appendChild(placeholder);

          const body = document.createElement('div');
          body.className = 'gallery-body';
          body.innerHTML = `<h3>${item.title}</h3><p>${item.caption}</p>`;

          card.appendChild(media);
          card.appendChild(body);

          card.addEventListener('click', () => openLightbox(item, loaded));
          grid.appendChild(card);
        });
      }

      filterBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          filterBtns.forEach((b) => b.classList.remove('active'));
          btn.classList.add('active');
          activeFilter = btn.getAttribute('data-filter') || 'sve';
          renderGallery();
        });
      });

      renderGallery();
    })();

    (function initComboBuilder() {
      const selected = new Set(['Maderoterapija', 'Presoterapija', 'Termo ćebe', 'EMS ZERO']);
      const toggleBtns = document.querySelectorAll('.toggle-combo-btn');
      const chipsContainer = document.getElementById('selectedChips');
      const summaryLabel = document.getElementById('comboSummaryLabel');
      const finalPriceEl = document.getElementById('comboFinalPrice');
      const savingsLabelEl = document.getElementById('comboSavingsLabel');
      const waLink = document.getElementById('sendComboWhatsApp');
      const presetBtn = document.getElementById('presetSignatureBtn');
      const clearBtn = document.getElementById('clearComboBtn');

      if (!chipsContainer || !finalPriceEl) return;

      function calculatePrice(count) {
        if (count === 0) return { total: 0, regular: 0, note: '' };
        if (count === 1) return { total: 1000, regular: 1000, note: 'Pojedinačni tretman (30 min)' };
        if (count === 2) return { total: 1500, regular: 2000, note: 'Paket 2 tretmana — ušteda 500 RSD!' };
        if (count === 3) return { total: 2000, regular: 3000, note: 'Paket 3 tretmana — ušteda 1.000 RSD!' };
        if (count === 4) return { total: 2500, regular: 4000, note: 'Paket 4 tretmana — ušteda 1.500 RSD!' };
        const extra = (count - 4) * 1000;
        const total = 2500 + extra;
        const regular = count * 1000;
        return { total, regular, note: `Paket 4 + dodatni tretmani — ušteda ${regular - total} RSD!` };
      }

      function renderBuilder() {
        const items = Array.from(selected);
        const count = items.length;
        const pricing = calculatePrice(count);

        toggleBtns.forEach((btn) => {
          const name = btn.getAttribute('data-name');
          const isSelected = selected.has(name);
          btn.textContent = isSelected ? '✓ U paketu' : '+ U paket';
          btn.style.borderColor = isSelected ? 'var(--gold)' : 'var(--border-subtle)';
          btn.style.background = isSelected ? 'rgba(214, 177, 106, 0.22)' : 'rgba(255, 255, 255, 0.03)';
          btn.style.color = isSelected ? 'var(--gold-light)' : 'inherit';
        });

        if (count === 0) {
          chipsContainer.innerHTML = '<span style="color: var(--text-muted); font-size: 0.88rem;">Još niste odabrali nijedan tretman — kliknite „+ U paket“ na karticama iznad.</span>';
        } else {
          chipsContainer.innerHTML = items
            .map(
              (item) =>
                `<span style="display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:999px;background:rgba(214,177,106,0.15);border:1px solid var(--gold);color:var(--gold-light);font-size:0.82rem;font-weight:600;">${item}</span>`
            )
            .join('');
        }

        summaryLabel.textContent = `Odabrano: ${count} ${count === 1 ? 'tretman' : 'tretmana'} (${count * 30} min ukupno)`;
        finalPriceEl.textContent = `${pricing.total.toLocaleString('sr-RS')} RSD`;
        savingsLabelEl.textContent = pricing.note;

        if (waLink) {
          const text =
            count > 0
              ? `Zdravo! Želim da zakažem paket u Madero Lux NS (${items.join(', ')}) — ukupno ${pricing.total} RSD.`
              : 'Zdravo! Želim da zakažem termin u Madero Lux NS.';
          waLink.href = `https://wa.me/381691805499?text=${encodeURIComponent(text)}`;
        }
      }

      toggleBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          const name = btn.getAttribute('data-name');
          if (!name) return;
          if (selected.has(name)) {
            selected.delete(name);
          } else {
            selected.add(name);
          }
          renderBuilder();
        });
      });

      if (presetBtn) {
        presetBtn.addEventListener('click', () => {
          selected.clear();
          ['Maderoterapija', 'Presoterapija', 'Termo ćebe', 'EMS ZERO'].forEach((t) => selected.add(t));
          renderBuilder();
        });
      }

      if (clearBtn) {
        clearBtn.addEventListener('click', () => {
          selected.clear();
          renderBuilder();
        });
      }

      renderBuilder();
    })();
  </script>
</body>
</html>
