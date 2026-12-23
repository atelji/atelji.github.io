/* =========================================
   Design Tokens (from your Figma palette)
   ========================================= */
:root {
  --bg-ivory: #fcfbf7;
  --bg-sage-tint: #f2f5ee;
  --bg-book-page: #fdfcf8;
  --bg-prompt: #eff2ec;

  --ink-primary: #28332b;
  --ink-secondary: #5e665e;
  --ink-muted: #7c8279;

  --border-subtle: #e5e1d6;
  --border-book: #d9cbb0;

  --font-serif: "Cormorant Garamond", Georgia, serif;
  --font-sans: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, sans-serif;

  --container-max: 1180px;
}

/* =========================================
   Base & Reset
   ========================================= */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background-color: var(--bg-ivory);
  color: var(--ink-primary);
  font-family: var(--font-sans);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(92%, var(--container-max));
  margin-inline: auto;
}

/* =========================================
   Navigation
   ========================================= */
.navbar {
  position: sticky;
  top: 0;
  z-index: 20;
  background-color: rgba(252, 251, 247, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border-subtle);
}

.nav-inner {
  height: 76px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-family: var(--font-serif);
  font-size: 1.55rem;
  font-weight: 500;
  letter-spacing: -0.01em;
}

.brand-icon {
  display: inline-flex;
  color: #9e8c6c;
}

.nav-links {
  display: flex;
  gap: 28px;
  font-size: 0.92rem;
  color: var(--ink-primary);
}

.nav-links a {
  transition: opacity 0.2s ease;
}

.nav-links a:hover {
  opacity: 0.65;
}

/* =========================================
   Shared Typography & Arches
   ========================================= */
.eyebrow {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--ink-muted);
}

.section-header {
  text-align: center;
  margin-bottom: 56px;
}

.section-title {
  font-family: var(--font-serif);
  font-size: clamp(2.6rem, 4.5vw, 3.8rem);
  font-weight: 400;
  line-height: 1.08;
  margin: 10px 0 12px;
  letter-spacing: -0.015em;
}

.section-subtitle {
  font-size: 0.98rem;
  color: var(--ink-secondary);
}

.arch-frame {
  border-top-left-radius: 999px;
  border-top-right-radius: 999px;
  overflow: hidden;
  background-color: #e8ece5;
}

/* =========================================
   Hero Section
   ========================================= */
.hero {
  padding: 64px 0 104px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  align-items: center;
  gap: 56px;
}

.hero-title {
  font-family: var(--font-serif);
  font-size: clamp(3.6rem, 6.2vw, 5.4rem);
  font-weight: 400;
  line-height: 0.98;
  letter-spacing: -0.02em;
  margin: 16px 0 12px;
}

.hero-subtitle {
  font-family: var(--font-serif);
  font-style: italic;
  font-size: clamp(1.5rem, 2.2vw, 1.95rem);
  color: #3f4a42;
  margin-bottom: 18px;
}

.hero-description {
  max-width: 380px;
  font-size: 0.96rem;
  color: var(--ink-secondary);
  margin-bottom: 34px;
}

.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background-color: #2f3a33;
  color: #f7f6f2;
  padding: 13px 24px;
  border-radius: 999px;
  font-size: 0.88rem;
  font-weight: 500;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.btn-primary:hover {
  background-color: #212a24;
  transform: translateY(-2px);
}

.btn-arrow {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 18px;
  height: 18px;
  font-size: 0.72rem;
  border-radius: 4px;
  background-color: rgba(255, 255, 255, 0.16);
}

.hero-visual {
  position: relative;
  display: flex;
  justify-content: center;
}

.hero-arch {
  width: min(100%, 440px);
  aspect-ratio: 4 / 5;
  padding: 10px;
  background-color: transparent;
  border: 1.5px solid #dfd3bc;
  box-shadow: 0 20px 50px rgba(40, 51, 43, 0.06);
}

.hero-arch img {
  border-top-left-radius: 999px;
  border-top-right-radius: 999px;
}

.sparkle {
  position: absolute;
  color: #c2aa7e;
  user-select: none;
}

.sparkle-1 {
  top: 28%;
  left: 6%;
  font-size: 0.9rem;
}

.sparkle-2 {
  top: 42%;
  right: 8%;
  font-size: 1.1rem;
}

/* =========================================
   Gallery Section (01 / The Gallery)
   ========================================= */
.gallery-section {
  padding: 88px 0 112px;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 28px;
}

.work-card {
  transition: transform 0.25s ease;
}

.work-card:hover {
  transform: translateY(-6px);
}

.card-arch {
  aspect-ratio: 1 / 1.18;
  margin-bottom: 18px;
  border: 1px solid rgba(229, 225, 214, 0.6);
}

.card-meta {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--ink-muted);
  margin-bottom: 4px;
}

.card-title {
  font-family: var(--font-serif);
  font-size: 1.55rem;
  font-weight: 400;
  line-height: 1.2;
  margin-bottom: 4px;
}

.card-desc {
  font-size: 0.82rem;
  color: var(--ink-secondary);
}

/* =========================================
   Process Section (02 / The Spellbook)
   ========================================= */
.process-section {
  background-color: var(--bg-sage-tint);
  padding: 100px 0 120px;
}

.spellbook {
  display: grid;
  grid-template-columns: 1fr 1fr;
  background-color: var(--bg-book-page);
  border: 6px solid #cbb794;
  border-radius: 14px;
  box-shadow: 0 24px 60px rgba(40, 51, 43, 0.1);
  overflow: hidden;
  position: relative;
}

/* Center spine shadow */
.spellbook::before {
  content: "";
  position: absolute;
  top: 0;
  bottom: 0;
  left: 50%;
  width: 28px;
  transform: translateX(-50%);
  background: linear-gradient(
    to right,
    rgba(203, 183, 148, 0),
    rgba(160, 142, 110, 0.14),
    rgba(203, 183, 148, 0)
  );
  pointer-events: none;
}

.book-page {
  padding: 36px 40px 28px;
  display: flex;
  flex-direction: column;
}

.page-chapter {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: #8c8270;
  padding-bottom: 14px;
  margin-bottom: 24px;
  border-bottom: 1px solid #e7e1d4;
}

.page-steps {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
  flex: 1;
}

.step-num {
  display: block;
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: #a19784;
  margin-bottom: 2px;
}

.step-title {
  font-family: var(--font-serif);
  font-size: 1.55rem;
  font-weight: 400;
  margin-bottom: 12px;
}

.step-media {
  aspect-ratio: 16 / 10;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 12px;
  background-color: #ecefe9;
}

.prompt-box {
  display: flex;
  align-items: center;
  padding: 16px;
  background-color: var(--bg-prompt);
  font-size: 0.78rem;
  line-height: 1.5;
  color: #3f4a42;
}

.step-desc {
  font-size: 0.78rem;
  line-height: 1.48;
  color: var(--ink-secondary);
}

.page-folio {
  margin-top: 28px;
  font-size: 0.7rem;
  letter-spacing: 0.1em;
  color: #8c8270;
}

.folio-right {
  text-align: right;
}

/* =========================================
   Footer
   ========================================= */
.site-footer {
  padding: 40px 0;
  border-top: 1px solid var(--border-subtle);
  background-color: var(--bg-ivory);
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.footer-brand {
  font-family: var(--font-serif);
  font-size: 1.2rem;
}

.footer-copy,
.footer-meta {
  font-size: 0.82rem;
  color: var(--ink-muted);
}

/* =========================================
   Responsive Breakpoints
   ========================================= */
@media (max-width: 980px) {
  .hero-grid {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .hero-description {
    margin-inline: auto;
  }

  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .spellbook {
    grid-template-columns: 1fr;
  }

  .spellbook::before {
    display: none;
  }

  .book-left {
    border-bottom: 1px solid #e7e1d4;
  }
}

@media (max-width: 600px) {
  .gallery-grid {
    grid-template-columns: 1fr;
  }

  .page-steps {
    grid-template-columns: 1fr;
  }

  .book-page {
    padding: 28px 22px;
  }

  .footer-inner {
    flex-direction: column;
    text-align: center;
  }
}
