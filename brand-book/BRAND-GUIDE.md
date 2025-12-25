# 🚗 BALKAN TEHNIČKI PREGLED - Brand Book (2.0)

**Verzija:** 2.0 (Premium Modern)  
**Datum:** Decembar 2025  
**Projekat:** Redizajn sajta za registraciju vozila - Premium Edition

---

## 📋 Sadržaj

1. [O Brendu](#o-brendu)
2. [Evolucija Dizajna](#evolucija-dizajna)
3. [Paleta Boja](#paleta-boja)
4. [Tipografija](#tipografija)
5. [UI Sistem](#ui-sistem)
6. [Komponente](#komponente)
7. [Ikonografija](#ikonografija)
8. [Animacije](#animacije)

---

## 🎯 O Brendu

### Misija
Pružanje vrhunske, moderne i efikasne usluge tehničkog pregleda i registracije. Mi nismo samo servis, mi smo tehnološki lider u industriji.

### Vizija
Digitalizovan, transparentan i premium pristup obaveznim procedurama za vozila. "Click & Drive" iskustvo.

### Vrednosti (2.0)
- **Premium Kvalitet** - Crna i plava kombinacija odražava sofisticiranost.
- **Inovacija** - Online zakazivanje, digitalni pristup.
- **Poverenje** - Transparentnost, Google Reviews integracija.
- **Brzina** - Efikasnost bez kompromisa.

---

## 🎨 Paleta Boja

Dizajn koristi strogu, visokokontrastnu paletu od samo 3 ključne boje + akcentna crvena za akciju.

### Primarne Boje

| Ime Boje | HEX | Upotreba |
|----------|-----|----------|
| **Pure Black** | `#000000` | Dominantna pozadina, daje dubinu i premium osećaj |
| **Tech Blue** | `#4796FF` | Glavni brend akcent, naslovi, ikone, hover stanja |
| **Clean White** | `#FFFFFF` | Tekst, sadržaj, kontrast |

### Funkcionalne Boje

| Ime Boje | HEX | Upotreba |
|----------|-----|----------|
| **Signal Red** | `#E63946` | **Samo** za primarna CTA dugmad ("Zakaži") |
| **Dark Gray** | `#111111` | Alternativne pozadine sekcija |
| **Blue Glow** | `rgba(71, 150, 255, 0.4)` | Efekti sjaja, senke |

### CSS Varijable

```css
:root {
  /* Core Palette */
  --color-black: #000000;
  --color-white: #FFFFFF;
  --color-dark: #111111;
  
  /* Brand Accent */
  --color-blue: #4796FF;
  --color-blue-dark: #3A7FD9;
  --color-blue-glow: rgba(71, 150, 255, 0.4);
  
  /* Action Color */
  --color-secondary: #E63946; /* Red CTA */
  
  /* Aliases */
  --color-accent: var(--color-blue);
}
```

---

## ✍️ Tipografija

Zadržavamo moćnu kombinaciju koja spaja industrijski autoritet sa modernom čitljivošću.

### Display Font - Bebas Neue
Za masivne naslove, brojeve i kratke, udarne poruke.
*   **Upotreba:** Hero naslovi, Section Headers, "1" background.
*   **Karakter:** Bold, Condensed, Uppercase.

### Body Font - Inter
Za sav ostali tekst, informacije, dugmad i labele.
*   **Upotreba:** Paragrafi, meni, kartice.
*   **Karakter:** Čitljiv, geometrijski, moderan.

---

## 🧩 UI Sistem

### Dizajn Principi (Glass & Glow)
Novi dizajn koristi elemente "Glassmorphism" stila (polu-providne pozadine na tamnoj podlozi) i "Glow" efekte za naglašavanje interaktivnosti.

### Senke i Sjaj
Umesto klasičnih drop-shadows, koristimo **colored glow** efekte.

```css
/* Plavi sjaj na hover */
.card:hover {
  box-shadow: 0 0 40px var(--color-blue-glow);
  border-color: var(--color-blue);
}

/* Pulsirajući crveni sjaj za CTA */
@keyframes glow-red {
  0%, 100% { box-shadow: 0 0 20px rgba(230, 57, 70, 0.5); }
  50% { box-shadow: 0 0 40px rgba(230, 57, 70, 0.8); }
}
```

### Zaobljenja (Border Radius)
Pomeramo se sa oštrih ivica na **umereno zaobljene** kako bi dizajn delovao modernije i pristupačnije.
*   **Kartice:** 12px
*   **Dugmad:** 8px
*   **Inputi:** 8px
*   **Badges:** 999px (Full pill shape)

---

## 📦 Komponente

### 1. Kartice (Cards)
Crna ili bela pozadina sa suptilnim borderom. Na hover dobijaju plavi border i sjaj.
*   **Features:** Ikona + Naslov + Tekst + "Saznaj više" link.
*   **Blog:** Slika sa overlay efektom + Kategorija + Naslov.
*   **Testimonials:** Glassmorphism stil (providna pozadina), zvezdice, citat.

### 2. Dugmad (Buttons)

*   **Primary (CTA):** Crvena (#E63946) sa belim tekstom. Koristi se za konverziju ("Zakaži Termin").
*   **Accent:** Plava (#4796FF) sa belim tekstom. Za sekundarne akcije.
*   **Ghost/Outline:** Providna sa belim/plavim borderom.

### 3. Google Reviews
Integrisana sekcija sa specifičnim dizajnom:
*   Google Logo u bojama brenda.
*   5 Zvezdica u zlatnoj/žutoj boji (#FBBC05) - *jedini izuzetak u paleti boja*.
*   Autor sa avatarom.

---

## 🎬 Animacije

Sajt mora da "pršti" od dinamike, ali da ostane upotrebljiv.

1.  **Scroll Reveal:** Elementi (kartice) ulaze odozdo sa stagger delay-om.
2.  **Parallax:** Ogroman broj "1" u pozadini se pomera sporije od ostatka sajta.
3.  **Floating Shapes:** Geometrijski oblici u hero sekciji lebde.
4.  **Pulse:** Brojevi koraka u "Kako Radi" sekciji pulsiraju.
5.  **Glow Border:** CTA dugmad imaju animirani sjajni okvir.

---

## 📱 Responsive

Dizajn je **Mobile-First**.
*   **Grid:** Na desktopu 3 ili 4 kolone, na tabletu 2, na mobilnom 1.
*   **Navigacija:** Sticky header koji menja boju na scroll. Hamburger meni na mobilnom.
*   **Fontovi:** Skaliraju se pomoću `clamp()` funkcije za savršenu čitljivost na svim uređajima.
