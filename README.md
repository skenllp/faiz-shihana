# Faiz & Shihana — Nikah Invitation Website

A luxury Muslim wedding invitation built with pure HTML5, CSS3 and vanilla JavaScript. Static — works on GitHub Pages, Vercel, Netlify, etc.

## Details

- **Groom:** Faiz Mangool, S/o Hameed Mangool & Kadeeja — Fazil Manzil, Vadakaramukku, Kanhangad
- **Bride:** Shihana, D/o Muhammed Saeed & Sabira — Safa Marwa House, Kalluravi, Kanhangad
- **Nikah Ceremony:** Sunday, 10 January 2027, 4:00 PM — Palladium Convention Center, Kanhangad

## Structure

```
index.html
css/        style.css · animations.css · responsive.css
js/         main.js (gate, music, nav, lightbox) · animations.js (scroll reveal) · countdown.js
assets/
  music.mp3
  images/   hero-bg.jpg · gallery/gallery-01.jpg … gallery-06.jpg
og-image.jpg   (1200×630 link-preview image)
```

## Before publishing

1. **Site URL:** in `index.html`, the URLs (canonical, `og:url`, `og:image`, `twitter:image`) point to `https://faiz-shihana.vercel.app/`; update them if the domain changes. WhatsApp requires absolute URLs for the preview image.
2. **Photos:** replace `assets/images/gallery/gallery-01…06.jpg` with the couple's photos (same names, ~1200px wide JPG; tiles are cropped to 4:3, so keep faces near the centre). To show a couple photo in the "Groom & Bride" section, replace the `.couple-monogram` div in `index.html` with an `<img>` (instructions are in the HTML comment).
3. **Map:** the *View Map* buttons use a Google Maps search for "Palladium Convention Center Kanhangad". For a precise pin, paste the venue's Google Maps share link into the two `href`s.

## Countdown

`js/countdown.js` counts down to `2027-01-10T16:00:00+05:30` (IST), so every guest sees the same moment regardless of timezone.

## Music

Starts when the guest taps *Open Invitation* (browsers require a user gesture); the round button bottom-right toggles it.
