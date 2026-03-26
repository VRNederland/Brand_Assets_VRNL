# VR op Locatie - Huisstijl & Typography Guide

## Kleuren

### Primaire Kleuren
| Kleur | Hex Code | RGB | Gebruik |
|-------|----------|-----|---------|
| **Purple** | #432581 | R: 67, G: 37, B: 129 | Primaire merkkleur, headings, accenten |
| **Pink** | #df4584 | R: 223, G: 69, B: 132 | Secundaire kleur, CTA's, highlights |
| **Orange** | #ff8156 | R: 255, G: 129, B: 86 | Tertiaire kleur, hover states, accenten |
| **White** | #ffffff | R: 255, G: 255, B: 255 | Achtergronden, tekst op donkere vlakken |
| **Black** | #000000 | R: 0, G: 0, B: 0 | Body tekst, contrast elementen |

### Gradient
```css
linear-gradient(135deg, #432581 0%, #df4584 50%, #ff8156 100%)
```

---

## Typography

### Font Families Overzicht

| Typography Set | Font Family | Backup Font | Gewicht | Font Size | Line Height | Letter Spacing | Gebruik |
|----------------|-------------|-------------|---------|-----------|-------------|----------------|---------|
| **Headings** | Fredoka | Arial, Helvetica, sans-serif | Semi-Bold 600 | 48px | 1.2 | -0.015em | H1, H2, H3 koppen |
| **Subheadings** | Inter | Arial, Helvetica, sans-serif | Semi-Bold 600 | 24px | 1.1 | 0 | H4, H5, H6, labels |
| **Lead** | Fredoka | Arial, Helvetica, sans-serif | Semi-Bold 600 | 16px | 1.2 | 0.015em | Intro teksten, hero subtitles |
| **Body** | Nunito | Arial, Helvetica, sans-serif | Normal 400 | 18px | 1.72 | 0.015em | Paragrafen, algemene content |
| **Small** | Inter | Arial, Helvetica, sans-serif | Normal 400 | 13px | 1.72 | 0.015em | Kleine tekst, captions, meta |

### Typography Specificaties

#### Headings (Fredoka)
- **Font-size**: 48px
- **Weight**: Semi-Bold 600
- **Line-height**: 1.2
- **Letter-spacing**: -0.015em
- **Text-transform**: None

#### Subheadings (Inter)
- **Font-size**: 24px
- **Weight**: Semi-Bold 600
- **Line-height**: 1.1
- **Letter-spacing**: 0
- **Text-transform**: None

#### Lead Text (Fredoka)
- **Font-size**: 16px
- **Weight**: Semi-Bold 600
- **Line-height**: 1.2
- **Letter-spacing**: 0.015em
- **Text-transform**: None

#### Body Text (Nunito)
- **Font-size**: 18px
- **Weight**: Normal 400
- **Line-height**: 1.72
- **Letter-spacing**: 0.015em
- **Text-transform**: None

#### Small Text (Inter)
- **Font-size**: 13px
- **Weight**: Normal 400
- **Line-height**: 1.72
- **Letter-spacing**: 0.015em
- **Text-transform**: None

### Google Fonts Import
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600&family=Inter:wght@400;600&family=Nunito:wght@400&display=swap" rel="stylesheet">
```

---

## Gebruik Richtlijnen

### Headings & Titles
- **Fredoka Semi-Bold 600** voor alle hoofdtitels
- **48px** met line-height 1.2
- **Letter-spacing -0.015em** voor strakke look
- Gradient toepassen op feature titles

### Subheadings
- **Inter Semi-Bold 600** voor subtitels
- **24px** met line-height 1.1
- Geen letter-spacing

### Lead Text
- **Fredoka Semi-Bold 600** voor intro teksten
- **16px** met line-height 1.2
- **Letter-spacing 0.015em** voor leesbaarheid

### Body Content
- **Nunito Normal 400** voor leesbare body tekst
- **18px** met line-height 1.72
- **Letter-spacing 0.015em** voor optimale leesbaarheid

### Small Text & UI Elements
- **Inter Normal 400** voor kleine tekst en labels
- **13px** met line-height 1.72
- **Letter-spacing 0.015em**

### Hierarchie Voorbeeld
```
Heading: Fredoka 600, 48px, -0.015em - Hoofdtitel
Subheading: Inter 600, 24px - Subtitels
Lead: Fredoka 600, 16px, 0.015em - Intro teksten
Body: Nunito 400, 18px, 0.015em - Algemene content
Small: Inter 400, 13px, 0.015em - Meta informatie
```

---

## Kleurencombinaties

### Aanbevolen Combinaties
1. **Purple op White**: Hoofdteksten, navigatie
2. **White op Purple/Pink gradient**: Hero sections, CTA buttons
3. **Pink accenten**: Hover states, actieve elementen
4. **Orange highlights**: Secundaire CTA's, badges

### Contrast Ratio's
- Purple (#432581) op White: **13.07:1** AAA
- White op Purple: **13.07:1** AAA
- Pink (#df4584) op White: **3.52:1** AA
- Orange (#ff8156) op White: **2.59:1** Alleen voor grote tekst

---

## Speciale Effecten

### Gradient Tekst
```css
background: linear-gradient(135deg, #432581 0%, #df4584 50%, #ff8156 100%);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
```

### Hover Animaties
- Buttons: `transform: translateY(-3px)` met shadow
- Cards: `transform: translateY(-10px)` met enhanced shadow
- Links: Fade naar pink (#df4584)

---

## Responsive Typography

### Mobile (< 768px)
- Headings: 32px
- Subheadings: 20px
- Lead: 14px
- Body: 16px
- Small: 12px

### Tablet (768px - 1024px)
- Headings: 40px
- Subheadings: 22px
- Lead: 15px
- Body: 17px
- Small: 12px

### Desktop (> 1024px)
- Gebruik standaard groottes zoals gespecificeerd
