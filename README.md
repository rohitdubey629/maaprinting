# MAA Printing & Advertising: website

A single-page static website for **MAA Printing & Advertising**, Mama Bhanja Ka Talab, Baswar Road, Naini, Prayagraj.

Services shown: flex & banner printing, vinyl, sunboard, acrylic and glow sign boards, 3D LED letters and neon signs, visiting / ID / invitation cards, photocopy and print-outs, design, photo editing and laser cutting.

## What is on the page

- **Hero** with a halftone (CMYK) dot background that reacts to the cursor, and an animated shop wall: lamps switch on, the red 3D "MAA" letters light up, a neon "OPEN" sign flickers on.
- **Services**: eight cards. Each "Quote लें" button opens the quote form with that service already chosen.
- **Board Studio**: the visitor types their shop name, picks one of nine board types (Glow Sign, Acrylic, Sunboard, 3D LED letters, Neon, Flex, ACP with 3D letters, a scrolling LED Display, vinyl on glass), a ready colour or their own board and letter colours, and a size, and sees it on a shop front by day or by night. One button sends that board to WhatsApp for a quote.
- **Visiting cards**: three sample cards that flip on tap or hover.
- **Process** (4 steps), **Instagram** link, **quote form** that opens WhatsApp with the details filled in, address and map.
- Floating WhatsApp and Call buttons; on phones a bottom bar with Call, WhatsApp and Quote.

Nothing is stored on the website: every form opens WhatsApp with the message already written.

## Logo and pictures

All pictures are in the `assets/` folder:

| File | Where it shows |
| --- | --- |
| `logo-light.webp` | Header (dark themes) and footer: the logo with white text |
| `logo-dark.webp` | Header in the Cream theme: the logo with dark text |
| `brand-card.webp` | The visiting card floating in the hero, beside the shop sign |
| `waves-bg.webp` | Background of the Instagram band ("हमारा Latest काम देखें") |
| `og-image.jpg` | The preview picture when the site link is shared on WhatsApp or Facebook |
| `favicon.png`, `apple-touch-icon.png` | Browser tab icon and phone home-screen icon (the red माँ) |

To change one, replace the file with a new one of the same name and shape.

## Colour themes

The page has four colour themes:

| Theme | Look |
| --- | --- |
| `black` | Midnight black with red (the default) |
| `navy` | Royal navy with gold |
| `maroon` | Maroon with gold; the Quote buttons turn gold |
| `cream` | Light cream hero and header; the darker sections in navy |

Visitors can switch with the palette button in the header, and their choice is remembered on that device.

- **Change the default:** edit `const THEME = 'black';` in the small script inside `<head>` at the top of `index.html`.
- **Preview a theme without switching:** add `?theme=navy` (or `maroon`, `cream`) to the page address.

## Change the phone number, WhatsApp, Instagram or address

At the top of the `<script>` near the end of `index.html`:

```js
const PHONE = '+91 88960 80971';
const WHATSAPP = '918896080971';                 // country code + number, digits only
const INSTAGRAM = 'maaprintingandadvertising';
const MAP_LINK = 'https://maps.app.goo.gl/TFPzY5E8fziLNMPf6';  // "रास्ता देखें" buttons open this
const MAP_PIN = '25.3708164,81.8371144';                       // latitude,longitude for the map on the page
const MAP_NAME = 'Maa Printing And Advertising';               // the shop's name on Google Maps, shown on the pin
```

Every call button, WhatsApp link, Instagram link and the map use these values. To get `MAP_PIN`, open the shop in Google Maps: the two numbers after `@` in the address bar are the latitude and longitude. `MAP_NAME` must match the shop's name on Google Maps, so the map shows that name on the pin.

## Run it on your computer

Open `index.html` in a browser. No build step is needed.

## Put it on GitHub Pages

1. Push this folder to a GitHub repository.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-user>.github.io/<repo-name>/`.

To use your own domain, add it under **Settings → Pages → Custom domain** and point a CNAME record at `<your-user>.github.io`.
