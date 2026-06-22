# Warmteo v3 — Design System

Návod, jak postavit další landing page (LP) ve stejném vizuálním a kódovém stylu jako `Warmteo Landing.html`. Obsahuje **design tokeny**, **komponenty**, **pattern sekcí**, **animace**, **responsive pravidla** a **kód, který se dá copy-paste**.

> Stack: čistý HTML + React 18 přes UMD + Babel Standalone (inline JSX). Bez build-stepu. Jeden `index.html` načítá React/Babel a `.jsx` soubory jako `type="text/babel"`. Šablona je single-file friendly, vhodná do Vercel statického hostingu.

---

## 1. Brand tokeny

```js
const WARMTEO = {
  // ── Signal (žlutá) — accent, CTA, marker ──
  signal:    '#ffd60a',     // primary accent / CTA fill / marker
  signal50:  '#fffbe6',     // velmi světlé pozadí (warning chip)
  signal600: '#c79d00',     // tmavší žlutá (hover/active accent)

  // ── Ink (tmavé pozadí, text) ──
  ink:       '#0b0d11',     // hlavní tmavá (text na světle, dark bg)
  ink2:      '#14171d',     // panel uvnitř dark sekce
  ink3:      '#1c2029',     // form input bg / sub-panel
  ink4:      '#262b35',     // border on dark / hover dark

  // ── Bone (světlé pozadí) ──
  bone:      '#f6f6f4',     // primární light bg (body)
  bone2:     '#ececea',     // alternativa (každá druhá sekce / placeholder)

  // ── Hrany ──
  line:      '#e5e5e3',     // border-light
  lineDark:  '#2a2f3a',     // border on dark

  // ── Sekundární akcenty ──
  mint:      '#b7e4c7',     // partner-variant (zelený fan-out)
  mintDeep:  '#1f6b3b',     // text na mint pozadí
  safety:    '#ff6a00',     // upozornění (rare)
  danger:    '#e0392f',     // chyba/cost-shake
  whatsapp:  '#25D366',     // brand WA
};
```

Vystavené v `window.WARMTEO`. V CSS používáme literal hex hodnoty (žádné CSS proměnné pro barvy).

### Pravidla použití barev

- **`signal` = vždy CTA / marker / focus / "živý" prvek.** Nikdy ne dekorace.
- **`ink` = primární text na světlém pozadí + tmavá pozadí.** `ink2/3/4` = subtle stratifikace uvnitř dark sekce.
- **Sekce alternují bone → bone2 → ink** (rytmus světlé → krémové → tmavé). Footer je vždy `ink2`.
- **`mint` jen v Partner-variantě.** V "Aktion 500 €" se nevyskytuje.

---

## 2. Typografie

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

```css
:root{
  --font-sans:    'Inter', system-ui, sans-serif;
  --font-display: 'Space Grotesk', 'Inter', system-ui, sans-serif;
  --font-mono:    'JetBrains Mono', ui-monospace, monospace;
}
html,body{
  font-family: var(--font-sans);
  font-size: 15px;
  line-height: 1.62;
  background: #f6f6f4;
  color: #0b0d11;
  -webkit-font-smoothing: antialiased;
}
```

### Typografická škála

| Role | Font | Size | Weight | LH | LS |
|---|---|---|---|---|---|
| **H1 (hero)** | Space Grotesk | `clamp(34px, 4.4–5.4vw, 62–76px)` | 700 | 1.02 | -0.028em |
| **H2 (sekce)** | Space Grotesk | `clamp(34px, 4.5vw, 56px)` | 700 | 1.05 | -0.025em |
| **H3 (card/blok)** | Space Grotesk | `clamp(22px, 2.8vw, 32px)` | 700 | 1.12 | -0.02em |
| **Lead** | Inter | 17–18 | 400 | 1.55 | normal |
| **Body** | Inter | 15 | 400 | 1.62 | normal |
| **Caption / chip** | JetBrains Mono | 9.5–11 | 500–700 | 1 | **+0.14–0.22em** |

Pravidla:
- **Display font** (Space Grotesk) — všechny headingy + tlačítka.
- **Mono** — eyebrows, time chipy, čísla countdownu, technical stamps (`02 · TEAM`, `EFH · 11 kW`). Vždy uppercase + tracked.
- **Sans** (Inter) — body, lead, popisky, nav linky.
- `text-wrap: balance` na nadpisech, `text-wrap: pretty` na leadu.
- **Letter-spacing**: záporné na headingy (-0.02 až -0.028em), kladné na mono (0.14–0.22em uppercase).

### Helpery (sections.jsx)

```js
function headingStyle(tone) {
  return {
    fontFamily: 'var(--font-display)',
    fontSize: 'clamp(34px, 4.5vw, 56px)',
    fontWeight: 700,
    letterSpacing: '-0.025em',
    lineHeight: 1.05,
    color: tone === 'dark' ? '#fff' : WARMTEO.ink,
    margin: '0 0 16px',
    textWrap: 'balance',
  };
}
function paraStyle(tone) {
  return {
    fontFamily: 'var(--font-sans)',
    fontSize: 17, lineHeight: 1.55,
    color: tone === 'dark' ? 'rgba(255,255,255,0.7)' : WARMTEO.ink3,
  };
}
```

---

## 3. Layout & spacing

| Token | Hodnota | Použití |
|---|---|---|
| Container max-width | `1280px` | `<header>`, `<section>` inner div |
| Side padding (desktop) | `32px` | section horizontal padding |
| Section vertical padding | `120px` (top + bottom) | běžná sekce na bone / bone2 |
| Hero padding | `paddingTop: 80` (HEADER_H) + `64px 32px 96px` content | Hero má `min-height: 100vh` |
| Form section | `120px 32px` | dark sekce (form, CTA) |
| Footer | `64px 32px 28px` | |
| Header height | `80px` (`HEADER_H`) | fixed top, white bg |

Sekce mají `scroll-margin-top: 96px` pro hash anchory:

```css
#realitaet,#vergleich,#proof,#faq,#form{ scroll-margin-top: 96px; }
```

---

## 4. Border-radius škála

```css
/* globální v <head><style> */
.photo-slot         { border-radius: 18px; }
button              { border-radius: 14px; }
input, textarea,
select              { border-radius: 12px; }
.reality-bento > *  { border-radius: 18px !important; overflow: hidden; }
.case-grid > article{ border-radius: 18px; overflow: hidden; }
.brand-grid         { border-radius: 18px; overflow: hidden; }
.vol-grid > button  { border-radius: 14px !important; }
.round-card         { border-radius: 22px !important; overflow: hidden; }
.round-md           { border-radius: 14px !important; }
.round-pill         { border-radius: 999px !important; }
```

**Pravidlo**: čím větší prvek, tím větší radius:
- Pill / chip: **999px** (full round)
- Form input: **12px**
- Button: **14px**
- Card (foto, FAQ, vergleich): **18–22px**
- Sticker / OfferBlock: **22–26px** (s halo box-shadow)

---

## 5. Stíny & glow

| Použití | Box-shadow |
|---|---|
| **Primary CTA (default)** | `0 0 0 2px #0b0d11, 0 10px 28px -8px rgba(255,214,10,0.45), 0 0 0 4px rgba(255,214,10,0.12)` |
| **Primary CTA (hover)** | `0 0 0 2px #0b0d11, 0 18px 40px -10px rgba(255,214,10,0.65), 0 0 0 6px rgba(255,214,10,0.18)` |
| **Sticky aktion bar** | `0 0 0 5px rgba(255,214,10,0.30), 0 22px 60px -18px rgba(0,0,0,0.45)` |
| **OfferSticker (aktion)** | `0 0 0 6px rgba(255,214,10,0.18), 0 30px 60px -20px rgba(0,0,0,0.5)` |
| **OfferSticker (partner)** | `0 0 0 6px rgba(183,228,199,0.20), 0 30px 60px -20px rgba(0,0,0,0.55)` |
| **Inline CTA dark** | `0 30px 60px -30px rgba(0,0,0,0.55)` |
| **Inline CTA light** | `0 22px 50px -28px rgba(11,13,17,0.18)` |
| **FAQ hover** | `0 14px 32px -20px rgba(11,13,17,0.25)` |
| **Mobile CTA bar** | `0 -8px 24px -8px rgba(0,0,0,0.12)` |
| **Mobile primary btn** | `0 6px 18px -6px rgba(255,214,10,0.7)` |

Pattern: vždy **dvojitý** box-shadow — `outline halo` (rgba accent, 4–6px) + `drop shadow` (rgba black, negativní spread + blur). Hover navíc zesílí oboje.

---

## 6. Animace & transitions

### Globální keyframes

```css
@keyframes pulse        { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.55;transform:scale(1.4)} }
@keyframes slideIn      { from{opacity:0;transform:translateY(8px)} to{opacity:1;transform:none} }
@keyframes fadeUp       { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:none} }
.fade-up                { animation: fadeUp 0.6s ease both; }

/* cost section dramatika */
@keyframes cost-shake   { 0%,100%{transform:translateX(0)} 15%{transform:translateX(-6px)} 30%{transform:translateX(5px)} ... }
@keyframes cost-win-pulse { 0%,100%{transform:rotate(-6deg) scale(1.1)} 50%{transform:rotate(-6deg) scale(1.18)} }

/* form guide arrow nudge */
@keyframes form-guide-nudge { 0%,100%{transform:translateY(0)} 50%{transform:translateY(10px)} }
.form-guide-arrow       { animation: form-guide-nudge 1.35s ease-in-out infinite; filter: drop-shadow(0 0 12px rgba(255,214,10,0.35)); }

/* form slot pulse — pulzující zbytkový počet míst */
@keyframes form-slot-pulse { 0%,100%{transform:scale(1);text-shadow:0 0 14px rgba(255,214,10,0.45)} 50%{transform:scale(1.06);text-shadow:0 0 26px rgba(255,214,10,0.75)} }
.form-slot-pulse        { color:#ffd60a; font-weight:800; letter-spacing:-0.02em; animation: form-slot-pulse 1.85s ease-in-out infinite; }

@media (prefers-reduced-motion:reduce){
  .form-guide-arrow, .form-slot-pulse{ animation:none }
}
```

### Transitions

| Akce | Transition |
|---|---|
| CTA hover | `transform 0.18s ease, box-shadow 0.18s ease, opacity 0.18s ease` |
| Card hover (vol-card, land-card) | `all 0.18s ease` |
| FAQ card open | `all 0.25s ease` |
| Form input focus | `border-color 0.18s ease, background 0.18s ease` |
| Sticky bar reveal | `opacity 0.35s ease, transform 0.35s cubic-bezier(0.34,1.4,0.64,1), box-shadow 0.25s ease` |
| Reveal-on-scroll item | `opacity 0.5s ease ${i*80}ms, transform 0.5s ease ${i*80}ms` (staggered) |

### Count-up & In-view hooks

```js
function useCountUp(target, { duration = 1400, start = false } = {}) {
  // requestAnimationFrame + cubic ease-out
}

function useInView(opts = { threshold: 0.3 }) {
  // IntersectionObserver — fires once, disconnects
}
```

Use case: trust-row stat cards v hero (`2000+`, `48–72h`, `16/16`) se počítají od 0 po vstupu do viewportu.

---

## 7. Komponenty

### 7.1 PrimaryCTA — žluté tlačítko

```jsx
<PrimaryCTA large onClick={scrollToForm}>
  Verfügbarkeit prüfen
</PrimaryCTA>
```

- Background `#ffd60a`, color `#0b0d11`, **bez** borderu (border vyřešen přes box-shadow outline `0 0 0 2px #0b0d11`).
- Padding: `16px 22px` (default) / `20px 28px` (large).
- Font: display, 700, 15 / 17 (large), letter-spacing `-0.005em`.
- Vždy arrow ikona `→` (16×16) za textem, `gap: 10`.
- Hover: `translateY(-1px)` + zesílený halo.

### 7.2 SecondaryCTA — outline tlačítko

```jsx
<SecondaryCTA dark large onClick={openWA} icon={<WhatsAppGlyph size={20} />}>
  WhatsApp
</SecondaryCTA>
```

- Transparent bg, `1.5px solid` border (`ink` na světlu, `rgba(255,255,255,0.4)` na tmavém).
- Padding: `15px 20px` / `20px 28px`.
- Hover: vyplnění `rgba(0,0,0,0.04)` / `rgba(255,255,255,0.08)`.

### 7.3 Marker — žlutý highlighter

```jsx
<h1>Ihre Montagekapazitäten — <Marker>gelöst in 48 Stunden.</Marker></h1>
```

```jsx
<span style={{
  background: '#ffd60a',
  color: '#0b0d11',
  padding: '0 0.15em',
  boxDecorationBreak: 'clone',
  WebkitBoxDecorationBreak: 'clone',
}}>{children}</span>
```

Highlightuje **klíčové slovo / benefit** v nadpisu. Vždy jen 1× za heading, neumisťovat na začátek nebo konec věty.

### 7.4 MonoTag — technical sticker

```jsx
<MonoTag bg="rgba(255,214,10,0.10)" color="#ffd60a">
  ● Live · DE
</MonoTag>
```

- Font mono, 11px, **uppercase + 0.12em tracking**, weight 500.
- Volitelný `bg` (pak má padding `6px 10px`) nebo bez (inline label).
- Často s `●` (dot prefix) — značí status / live indikátor.

### 7.5 PhotoSlot — placeholder / fotka

```jsx
<PhotoSlot
  ratio="4/3"
  tone="dark"
  src="assets/realitaet-monteur.png"
  alt="Monteur in gelbem Shirt..."
  stamp="TEAM-LEAD"
  objectPosition="center 42%"
/>
```

- Pokud `src` chybí → "industrial striped" placeholder (`repeating-linear-gradient`, 14px pruhy).
- Stamp = label v levém dolním rohu (`ink` bg, white text, mono, `● TEAM-LEAD`).
- `objectPosition` umožňuje kotvit důležitou část obrázku.

### 7.6 Section heading patterns

```jsx
{/* Eyebrow (mono) + Marker v H2 + lead */}
<div className="container">
  <div style={{ maxWidth: 720, marginBottom: 56 }}>
    <div style={{
      fontFamily: 'var(--font-mono)', fontSize: 11,
      letterSpacing: '0.18em', textTransform: 'uppercase',
      color: 'rgba(11,13,17,0.55)', marginBottom: 12, fontWeight: 600,
    }}>02 · Team</div>
    <h2 style={headingStyle('light')}>
      Wir montieren <Marker>diese Marken.</Marker>
    </h2>
    <p style={paraStyle('light')}>...lead...</p>
  </div>
  {/* grid / cards */}
</div>
```

### 7.7 InlineCTA — banner v sekci

```jsx
<InlineCTA
  tone="dark"
  eyebrow="Aktions-Bonus · Mai"
  headline="Verfügbarkeit prüfen — 500 € sichern"
  sub="Limitiert auf 10 Plätze..."
  primary="Jetzt anfragen"
  secondary="Mehr erfahren"
  onPrimary={scrollToForm}
/>
```

- Card s `border-radius: 26px`, padding `clamp(28px, 4vw, 44px)`.
- Decorativní žlutý blur dot v rohu (`right: -60; top: -60; width: 200; blur: 10px; opacity: 0.14–0.18`).
- 2-col layout (`headline + sub` ↔ `primary + secondary`), wrap on mobile.

### 7.8 Sticky bars (desktop only ≥1025px)

**AktionStickyBar** (žlutá) — countdown chip vpravo dole, viditelný `scrollY > 70vh`, skrytý když je formulář v dohledu. Dismissible (sessionStorage).

**PartnerStickyBar** (tmavá s mint trim) — stejná logika, jiný design.

```jsx
<AktionStickyBar variant={variant} onCTA={scrollToForm} />
<PartnerStickyBar variant={variant} onCTA={scrollToForm} />
```

CSS:
```css
.aktion-sticky { display: none !important; }
@media (min-width: 1025px) {
  .aktion-sticky { display: flex !important; }
}
```

### 7.9 Mobile CTA bar (sticky bottom)

```jsx
<div className="mobile-cta-bar" style={{
  position:'fixed', left:0, right:0, bottom:0, zIndex:90,
  padding:'10px 12px calc(10px + env(safe-area-inset-bottom))',
  background:'rgba(255,255,255,0.92)',
  backdropFilter:'blur(14px) saturate(160%)',
  borderTop:'1px solid rgba(11,13,17,0.1)',
  display:'none', /* turned on at ≤640px */
  gap:10, alignItems:'center',
}}>
  <button>{ctaLabel}</button>
  <button aria-label="WhatsApp">{wa icon}</button>
</div>
```

```css
@media (max-width: 640px) {
  .mobile-cta-bar{ display: flex !important; }
  body{ padding-bottom: 80px; }
}
```

---

## 8. Header pattern

- **Fixed top, white bg, 80px height.**
- **3-col grid**: `minmax(0, 1fr) auto minmax(0, 1fr)` (brand · center nav · right CTA).
- Brand vlevo: PNG logo s `filter: invert(1)` (logo je v assets bílé, hero header chce tmavé).
- Center nav (4 anchory): mizí na `≤1024px` (`.hd-nav-links { display: none }`).
- Right: variant switch chip (`SegBtn`) + CTA tlačítko.
- Border-bottom se rozsvítí na `scrolled` state (`window.scrollY > 12`).

---

## 9. Hero pattern

```
[ fixed header ]
[ HERO section, position:relative, min-height:100vh, bg: WARMTEO.ink ]
   ├─ .hero-bg-photo-layer  (absolute, z:0, fotka přilepená vpravo dolů)
   ├─ .hero-bg-gradient     (absolute, z:1, linear vertical fade ze shora)
   └─ content (z:1, max-width:880, paddingTop:64)
       ├─ <h1> s <Marker>
       ├─ <p> lead
       ├─ <OfferSticker variant />   ← KLÍČOVÝ prvek
       ├─ CTA row (PrimaryCTA + SecondaryCTA)
       └─ <HeroTrustRow /> — 3 animated stat cards
```

Background fotka:
- Desktop: `background-size: contain`, `background-position: right bottom` (přilepit dolů vpravo).
- Tablet (641–1024px): `cover` + `background-position: 78% center`.
- Mobile (≤640px): jiný portrait obrázek (`hero-bg-mobile.png`), `cover`, `center bottom`.

Gradient overlay vrchní zatemnění (linear-gradient `0deg` shora od `rgba(11,13,17,0.92)` do `0` v 56 %).

### OfferSticker

Dva varianty: **aktion** (žlutá s countdownem k 31. 5.) a **partner** (tmavá s `10` velkou číslicí a mint icon).

```jsx
function OfferSticker({ variant }) {
  if (variant === 'aktion') {
    return (
      <div style={{
        background: '#0b0d11',
        border: '2px solid #ffd60a',
        borderRadius: 22,
        boxShadow: '0 0 0 6px rgba(255,214,10,0.18), 0 30px 60px -20px rgba(0,0,0,0.5)',
        padding: '20px 22px',
        display: 'flex', gap: 22, flexWrap: 'wrap',
      }}>
        {/* eyebrow + 500 € headline + countdown grid + close × */}
      </div>
    );
  }
  // partner — analogicky, ink bg + mint border + velký "10" jako pozadí
}
```

---

## 10. Section blueprints

### Pattern A — světlá sekce (bone)

```jsx
<section id="realitaet" style={{
  background: '#f6f6f4',
  padding: '120px 32px',
  position: 'relative',
}}>
  <div style={{ maxWidth: 1280, margin: '0 auto' }}>
    <div style={{ maxWidth: 720, marginBottom: 56 }}>
      {/* eyebrow */}
      {/* H2 with Marker */}
      {/* lead p */}
    </div>
    {/* content grid */}
    <SectionCTA onCTA={scrollToForm}>Verfügbarkeit prüfen</SectionCTA>
  </div>
</section>
```

### Pattern B — tmavá sekce (form / CTA)

```jsx
<section id="form" style={{
  background: '#0b0d11', color: '#fff',
  padding: '120px 32px',
  position: 'relative',
}}>
  {/* form-guide-arrow svg na začátku */}
  <div style={{ maxWidth: 720, margin: '0 auto', textAlign: 'center' }}>
    {/* headline */}
    {/* sub */}
  </div>
  {/* form card s ink2/ink3 background */}
</section>
```

### Pattern C — bento grid (Reality sekce)

```jsx
<div className="reality-bento" style={{
  display: 'grid',
  gridTemplateColumns: 'repeat(12, 1fr)',
  gridAutoRows: 'minmax(180px, auto)',
  gap: 14,
}}>
  {items.map((it, i) => <RealityCard key={i} it={it} />)}
</div>
```

`RealityCard` má 3 varianty:
- `kind: 'photo'` — `PhotoSlot` (volitelně velký 2×2 s overlay quote)
- `kind: 'spec'` — neutrální tmavá card s velkým `4` číslem a `× Monteure` labelem
- `kind: 'stat'` — žlutě podsvícená live stat (`14 Crews · DE`, signal background)

Responsive grid: `repeat(6, 1fr)` na ≤1024px.

### Pattern D — Comparison switcher (Problem vs Lösung)

- Dva karty side-by-side (`cmp-card`), na mobile se ze stranou skládají pod sebe.
- Switcher chips nahoře (`.cmp-switch`) — aktivní side má signal bg.
- Autoplay 4s interval, zastaví se kliknutím.

### Pattern E — Cost grid (problem framing)

- `cost-grid` — 2-col na desktopu (1fr na mobile), levá strana je "internal team" (shake animation, danger červené detaily), pravá je "Warmteo" (win-pulse animation, signal žluté stampy).
- Cost stamp (`Spar +N%`) v rohu se rotuje a pulzuje.

### Pattern F — FAQ akordeon

```jsx
<button className="faq-card" data-open={open ? '1' : '0'} style={{
  display: 'flex', width: '100%', alignItems: 'flex-start', gap: 16,
  padding: 22, background: '#fff',
  border: `1.5px solid ${WARMTEO.line}`,
  borderRadius: 18, textAlign: 'left', cursor: 'pointer',
}}>
  <div className="faq-plus" />
  <div>...</div>
</button>
```

- Border vzlíká na hover na `ink`, plus chip dostane signal bg.
- Open state: plus se otočí na `×`, content fade-in.

### Pattern G — Multi-step form

```jsx
<section id="form" style={{ background: '#0b0d11', color: '#fff', padding: '120px 32px' }}>
  <div className="form-card" style={{
    maxWidth: 720, margin: '0 auto',
    background: '#14171d', /* ink2 */
    border: `1.5px solid ${WARMTEO.lineDark}`,
    borderRadius: 22, padding: 'clamp(28px, 4vw, 48px)',
  }}>
    {/* Steps: 1) Volumen 2) Bundesland 3) Kontakt */}
    <div className="vol-grid" /> ← cards, signal hover, signal aktivní
    <select className="form-select" />
    <input className="form-input" />
    <PrimaryCTA large />
  </div>
</section>
```

Form-specific patterny:
- **vol-card / land-card**: button card s ikonou + label + sub. Hover = signal bg/border + `translateY(-2px)`. Aktivní (`data-active="1"`) zůstává podsvícený.
- **form-input / form-select**: dark bg (`ink3` na focus), bílý text, `caret-color: #ffd60a`, focus shadow `0 0 0 3px rgba(255,214,10,0.18)`. Důležité: `-webkit-tap-highlight-color: transparent` (zabraňuje černému blikání na mobilu).
- **form-slot-pulse**: zbývající počet míst pulzuje signal text-shadowem.
- **form-guide-arrow**: žlutá SVG šipka nahoře, nudge animation, navádí oko k formuláři.

### Pattern H — Footer

```jsx
<footer style={{ background: '#14171d', color: '#fff', padding: '64px 32px 28px' }}>
  <div style={{ maxWidth: 1280, margin: '0 auto' }}>
    <div className="footer-cols" style={{
      display: 'grid',
      gridTemplateColumns: '1.4fr 1fr 1fr 1fr',
      gap: 40,
    }}>
      {/* Brand / Kontakt / Programm / Rechtliches */}
    </div>
    <div style={{ paddingTop: 24, borderTop: '1px solid rgba(255,255,255,0.08)' }}>
      © 2026 Warmteo Deutschland GmbH
    </div>
  </div>
</footer>
```

Link styles: white 78% → signal žlutá na hover. Col labels: mono 10px, tracked 0.16em, uppercase, 42% white.

---

## 11. Responsive breakpointy

```css
@media (max-width: 1024px) {
  .hero-grid       { grid-template-columns: 1fr !important; gap: 40px !important; }
  .hd-nav-links a  { display: none !important; }
  .reality-bento   { grid-template-columns: repeat(6, 1fr) !important; }
  .cost-grid       { grid-template-columns: 1fr !important; }
  .case-grid       { grid-template-columns: repeat(2, 1fr) !important; }
  .brand-grid      { grid-template-columns: repeat(2, 1fr) !important; }
}

@media (max-width: 1024px) and (min-width: 641px) {
  /* tablet hero — cover + anchor right */
  .hero-bg-photo-layer{ background-size: cover; background-position: 78% center; }
}

@media (max-width: 640px) {
  /* mobile hero — switch to portrait photo */
  .hero-bg-photo-layer{ background-image: url("assets/hero-bg-mobile.png"); background-position: center bottom; background-size: cover; }

  .vol-grid     { grid-template-columns: repeat(2, 1fr) !important; }
  .case-grid    { grid-template-columns: 1fr !important; }
  .form-row     { grid-template-columns: 1fr !important; }
  .footer-cols  { grid-template-columns: 1fr 1fr !important; gap: 28px !important; }
  .hd-bar-cta   { display: none !important; }       /* header CTA hidden, mobile bar replaces */
  .cmp-switch   { min-width: 0 !important; width: 100% !important; }
  .cmp-card     { min-height: 0 !important; }
  .cmp-face     { position: relative !important; height: 200px !important; opacity: .7 !important; }
  .mobile-cta-bar { display: flex !important; }
  body          { padding-bottom: 80px; }
}

@media (max-width: 480px) {
  .footer-cols  { grid-template-columns: 1fr !important; }
}
```

---

## 12. Asset konvence

- `assets/` = stabilní obrázky používané v komponentách (`hero-bg.avif`, `realitaet-*.png`, brand logos, carousel images).
- `uploads/` = zdrojové bitmapy / pasted screens.
- **Cache-busting**: `?v=w3-20260521c` query string na všech asset URL — při výměně obrázku se inkrementuje suffix datem/verzí. Helper `bust(path)` v `sections.jsx`.
- Logo: `assets/warmteo-logo.png`, vykresleno s `filter: invert(1)` na světlé header bar.
- Hero obrázek: AVIF + PNG fallback přes `image-set()`. Preload v `<head>`.

```html
<link rel="preload" href="assets/hero-bg.avif?v=w3hero-desk-v6" as="image" type="image/avif" />
<link rel="preload" href="assets/hero-bg-mobile.png?v=w3hero-mbl-v2" as="image" media="(max-width: 640px)" />
```

---

## 13. Voice & content rules

- **Jazyk**: němčina (`<html lang="de">`).
- **Headlines**: výrazně benefit-oriented + 1× `<Marker>` (žlutý highlight) na klíčové slovo. *Příklad:* "Ihre Montagekapazitäten — gelöst in 48 Stunden."
- **Eyebrows**: vždy číslo + bullet + label (`02 · Team`, `Aktions-Bonus · Mai`).
- **Stamps na fotkách**: krátké uppercase s `●` (`● TEAM-LEAD`, `● PV · DETAIL`).
- **Trust stats**: 3 čísla + label (počet instalací, čas dojezdu, počet bundesländerů). Count-up animace na vstupu.
- **CTAs**: 2 varianty — primární (`Verfügbarkeit prüfen` / `Partnerschaft anfragen`) + WhatsApp sekundární. Vždy ve dvojici.
- **Marker NIKDY na celou větu** — jen na 1–3 slova.
- **Žlutá NIKDY není textová** mimo signal-on-dark — v body textu se nepoužívá.

---

## 14. Variant switching (Aktion vs Partner)

LP má dva režimy: `aktion` (žlutá kampaň s countdownem) a `partner` (mint partnerský program). Switchování přes `useTweaks` hook + dev tweak panel v rohu.

```jsx
const [t, setTweak] = useTweaks(TWEAK_DEFAULTS); // {variant: 'partner' | 'aktion'}
const variant = t.variant === 'partner' ? 'partner' : 'aktion';

<Hero variant={variant} onCTA={scrollToForm} onWA={openWA} />
<ComparisonSection variant={variant} onCTA={scrollToForm} />
<CostSection variant={variant} onCTA={scrollToForm} />
<FormSection variant={variant} />
<ProofSection variant={variant} onCTA={scrollToForm} />
```

Pravidla:
- `variant === 'aktion'` → CTA "Verfügbarkeit prüfen · 500 €", žlutá headline, countdown, sticky **AktionStickyBar**.
- `variant === 'partner'` → CTA "Partner werden", mint accent v Offer stickeru ("Jede 10. Installation gratis"), sticky **PartnerStickyBar**.
- Default v build-bake configu (`EDITMODE-BEGIN ... EDITMODE-END` marker).

---

## 15. Stack & dependencies

```html
<!-- Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />

<!-- React 18 UMD + Babel Standalone — bez build stepu -->
<script src="https://unpkg.com/react@18.3.1/umd/react.development.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js" crossorigin></script>
<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js" crossorigin></script>

<!-- Page modules (inline JSX přes Babel) -->
<script type="text/babel" src="components.jsx?v=..."></script>
<script type="text/babel" src="hero.jsx?v=..."></script>
<script type="text/babel" src="sections.jsx?v=..."></script>
<script type="text/babel" src="tweaks-panel.jsx?v=..."></script>
```

Dále:
- **reCAPTCHA v3** — site key v `window.WARMTEO_RECAPTCHA_SITE_KEY`, badge skryt CSS (`.grecaptcha-badge { visibility: hidden }`), nutný textový hinweis v form footer (Google podmínky).
- **Make.com webhook** — `window.WARMTEO_WEBHOOK_URL` (POST JSON: `{ ...formData, recaptchaToken, submittedAt, pageUrl, userAgent, referrer }`).
- **TweaksPanel** — dev-only floating panel pro switchování variant; v produkci odstranit nebo zamknout do `?dev=1` query parametru.
- **SessionStorage** — pro dismissed sticky bars (`warmteo:aktion-bar-closed`, `warmteo:partner-bar-closed`).

Globální namespace: všechny komponenty se exportují přes `Object.assign(window, { ... })` na konci každého `.jsx` (Babel scripts sdílí scope).

---

## 16. Quick-start: nová LP

1. **Zkopíruj** `Warmteo Landing.html`, `components.jsx`, `hero.jsx`, `sections.jsx`, `tweaks-panel.jsx`, `assets/` jako základ.
2. **Přejmenuj** brand tokeny (klíčové barvy v `components.jsx` zachovej, jen `signal` a `mint` můžeš překlopit).
3. **Nahraď fotky** v `assets/` — používej `image-set(avif, png)` pro hero (vyžaduje preload v `<head>`). Použij verzi v `?v=` querystring.
4. **Přepiš obsah** (headlines, eyebrowy, stamps, trust stats) — drž **strukturu komponent** beze změny.
5. **Drž typografickou hierarchii** — Display 700 pro H1/H2/H3, Mono uppercase + tracked pro eyebrow/stamps, Inter pro body.
6. **Drž rytmus sekcí** — bone → ink → bone2 → ink → bone (alternace, ne 3× tmavé za sebou).
7. **Drž žlutou jako jediný akcent** — neimplementuj druhou primární barvu. Mint = pouze partner variant.
8. **Vždy** přidej:
   - `<Marker>` v hero headline na klíčové slovo
   - `<OfferSticker>` velký pod heroem
   - `<HeroTrustRow>` se 3 animated count-up staty
   - Mobile sticky CTA bar
   - Sekce má eyebrow + H2 + lead + content + (optional) `SectionCTA`
9. **Testuj na 3 viewportech**: 375 (mobile), 768 (tablet), 1280 (desktop). Header center nav mizí pod 1025, sticky bars jen nad 1025.
10. **A11y**: `lang="de"`, `aria-label` na nav / sticky / close buttony, focus visible nikdy vypnutý úplně (jen replaced glow shadow), `prefers-reduced-motion` respektovaný (count-up + nudge animations se vypnou).

---

## 17. Cheat-sheet — copy-paste primitives

```jsx
// Container
<div style={{ maxWidth: 1280, margin: '0 auto', padding: '0 32px' }}>

// Section (light)
<section style={{ background: '#f6f6f4', padding: '120px 32px' }}>

// Section (dark)
<section style={{ background: '#0b0d11', color: '#fff', padding: '120px 32px' }}>

// Eyebrow
<div style={{
  fontFamily: 'var(--font-mono)', fontSize: 11,
  letterSpacing: '0.18em', textTransform: 'uppercase',
  color: 'rgba(11,13,17,0.55)', fontWeight: 600, marginBottom: 12,
}}>02 · Team</div>

// H2 (sekce)
<h2 style={{
  fontFamily: 'var(--font-display)',
  fontSize: 'clamp(34px, 4.5vw, 56px)', fontWeight: 700,
  letterSpacing: '-0.025em', lineHeight: 1.05,
  color: '#0b0d11', margin: '0 0 16px', textWrap: 'balance',
}}>
  Wir montieren <span style={{ background: '#ffd60a', padding: '0 0.1em' }}>diese Marken.</span>
</h2>

// Lead
<p style={{
  fontFamily: 'var(--font-sans)', fontSize: 17,
  lineHeight: 1.55, color: '#1c2029', maxWidth: 540,
}}>...</p>

// Primary CTA
<button style={{
  background: '#ffd60a', color: '#0b0d11', border: 'none',
  padding: '16px 22px', borderRadius: 14,
  fontFamily: 'var(--font-display)', fontWeight: 700, fontSize: 15,
  cursor: 'pointer',
  boxShadow: '0 0 0 2px #0b0d11, 0 10px 28px -8px rgba(255,214,10,0.45), 0 0 0 4px rgba(255,214,10,0.12)',
  display: 'inline-flex', alignItems: 'center', gap: 10,
}}>
  Verfügbarkeit prüfen
  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
    <path d="M5 12h14M13 5l7 7-7 7" />
  </svg>
</button>

// Marker
<span style={{
  background: '#ffd60a', color: '#0b0d11',
  padding: '0 0.15em',
  boxDecorationBreak: 'clone', WebkitBoxDecorationBreak: 'clone',
}}>klíčové slovo</span>

// Card (foto)
<div style={{
  background: '#ececea', borderRadius: 18, overflow: 'hidden',
  aspectRatio: '4/3', position: 'relative',
}}>
  <img src="..." alt="..." style={{
    position: 'absolute', inset: 0, width: '100%', height: '100%',
    objectFit: 'cover', objectPosition: 'center 42%',
  }} />
  <div style={{
    position: 'absolute', left: 12, bottom: 12,
    background: '#0b0d11', color: '#fff', padding: '4px 8px',
    fontFamily: 'var(--font-mono)', fontSize: 9,
    letterSpacing: '0.14em', textTransform: 'uppercase',
  }}>● TEAM-LEAD</div>
</div>
```

---

**Hotovo.** S tímto dokumentem + zkopírovanými `.jsx` soubory máš všechno potřebné, abys postavil další LP, která bude vizuálně i strukturálně sednoucí s Warmteo v3.
