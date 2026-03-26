# VR Nederland Brand Assets

Centrale repository voor alle VR Nederland brand assets, gehost via GitHub Pages.

## Wat is dit?

Deze repository bevat alle visuele assets van VR Nederland:
- **Logo's** - In verschillende formaten en varianten
- **Afbeeldingen** - Event foto's, sprekers, media, partners
- **Video's** - Brand video's en event opnames
- **Kleuren** - Complete kleurenpalet met gebruiksrichtlijnen

Alle assets zijn beschikbaar via een centrale `manifest.json` die automatisch wordt bijgewerkt.

## GitHub Pages Activeren

1. Ga naar **Settings** > **Pages** in deze repository
2. Onder "Source", selecteer **Deploy from a branch**
3. Kies de **main** branch en **/ (root)** folder
4. Klik op **Save**

Na een paar minuten zijn je assets beschikbaar op:
```
https://vrnederland.github.io/Brand_Assets_VRNL/
```

## Structuur

```
Brand_Assets_VRNL/
├── README.md              # Deze documentatie
├── manifest.json          # Centrale index van alle assets
├── colors.json            # Uitgebreide kleurinformatie
├── huisstijl.md           # Huisstijl & typography guide
├── logos/
│   ├── vr-nederland/      # VR Nederland logo's (NL branding)
│   │   ├── color-black/   # Logo in kleur, zwarte tekst
│   │   ├── color-white/   # Logo in kleur, witte tekst
│   │   ├── full-white/    # Volledig wit logo
│   │   ├── icons/         # Icoon varianten
│   │   └── social-covers/ # Social media covers (FB, LinkedIn)
│   ├── vr-netherlands/    # VR Netherlands (English branding)
│   ├── vr-op-locatie/     # VR op Locatie logo's
│   │   ├── nl/            # Nederland variant
│   │   └── be/            # Belgie variant
│   ├── vr-on-site/        # VR On Site (English branding)
│   └── vr-portal/         # VR Portal logo's
├── images/
│   ├── events/            # Event en meetup foto's
│   ├── speakers/          # Sprekersfoto's
│   ├── media/             # Media en pers materiaal
│   ├── partners/          # Partner logo's en afbeeldingen
│   └── misc/              # Overige afbeeldingen
└── videos/                # Video bestanden
```

## Assets Toevoegen

### 1. Plaats het bestand in de juiste map

| Type | Map |
|------|-----|
| Logo's | `logos/` |
| Event foto's | `images/events/` |
| Sprekersfoto's | `images/speakers/` |
| Media materiaal | `images/media/` |
| Partner afbeeldingen | `images/partners/` |
| Overige afbeeldingen | `images/misc/` |
| Video's | `videos/` |

### 2. Update manifest.json

Voeg een entry toe aan de juiste sectie in `manifest.json`:

**Voor logo's:**
```json
"logos": {
  "primary": {
    "path": "/logos/vrnederland-logo.svg",
    "width": 200,
    "height": 50,
    "usage": "Default logo voor lichte achtergronden"
  }
}
```

**Voor afbeeldingen:**
```json
"images": {
  "events": [
    {
      "path": "/images/events/meetup-jan-2026.jpg",
      "width": 1920,
      "height": 1080,
      "description": "VR Nederland meetup januari 2026"
    }
  ]
}
```

### 3. Update de `lastUpdated` datum

Vergeet niet de `lastUpdated` waarde aan te passen:
```json
"lastUpdated": "2026-03-26"
```

## Manifest.json Gebruiken

### In JavaScript/TypeScript

```javascript
// Manifest ophalen
const response = await fetch('https://vrnederland.github.io/Brand_Assets_VRNL/manifest.json');
const manifest = await response.json();

// Logo URL samenstellen
const logoUrl = manifest.baseUrl + manifest.logos.primary.path;

// Kleuren gebruiken
const purple = manifest.colors.purple;    // #432581
const pink = manifest.colors.pink;        // #df4584
const orange = manifest.colors.orange;    // #ff8156
```

### In CSS

```css
:root {
  --vrnl-purple: #432581;
  --vrnl-pink: #df4584;
  --vrnl-orange: #ff8156;
  --vrnl-background: #ffffff;
  --vrnl-text: #1a1a2e;
}
```

## Colors.json Gebruiken

Het `colors.json` bestand bevat uitgebreide kleurinformatie:

```javascript
const colors = await fetch('https://vrnederland.github.io/Brand_Assets_VRNL/colors.json')
  .then(res => res.json());

// Verschillende formaten beschikbaar
console.log(colors.palette.purple.hex);  // #432581
console.log(colors.palette.purple.rgb);  // 67, 37, 129

// Gradients
console.log(colors.gradients.primary.css);
// linear-gradient(135deg, #432581 0%, #df4584 100%)
```

## Best Practices

### Bestandsnamen
- Gebruik lowercase en kebab-case: `meetup-jan-2026.jpg`
- Wees beschrijvend: `speaker-jan-de-vries.jpg` in plaats van `IMG_1234.jpg`
- Voeg geen datums toe aan bestandsnamen (versie wordt bijgehouden in Git)

### Afbeeldingen
- **Logo's**: Gebruik SVG waar mogelijk, anders PNG met transparantie
- **Event foto's**: JPEG voor foto's, PNG voor graphics met transparantie
- **Iconen**: SVG of PNG (minimaal 2x resolutie voor retina)

### Optimalisatie
- Comprimeer afbeeldingen voor web gebruik
- Gebruik juiste formaat: WebP/AVIF voor moderne browsers met fallback

## CORS

GitHub Pages staat cross-origin requests toe, dus je kunt de manifest en assets direct fetchen vanuit elke website of applicatie.

## Vragen?

Neem contact op met het VR Nederland team voor vragen over brand assets of het gebruik van deze repository.
