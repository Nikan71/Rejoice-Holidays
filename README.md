# Rejoice Holidays — React frontend

A responsive implementation of the supplied holiday booking design, using HTML, CSS, JavaScript and React with Vite. The production build includes pre-rendered HTML and hydrates into an interactive React application. No backend is required.

## Run locally

Use Node.js 22.12+ (or 24+) and npm.

```sh
npm ci
npm run dev
```

Open the URL Vite prints. To produce the ready-to-upload website:

```sh
npm run build
npm run preview
```

Upload the contents of `dist/` to a static host. The project also includes `.openai/hosting.json` for its private hosted preview. If deploying elsewhere, that manifest is not needed. To change a Sites project identity, register a new Site instead of reusing this preview's ID.

## Included

- Responsive mobile navigation and section links.
- Five vehicle categories covering 4 to 54 passenger seats, with enquiry prefills.
- Eight destination cards, category filters and destination details.
- Vehicle suggestion based on passenger count.
- Accessible native dialogs, keyboard close, focus return and form labels.
- Trip enquiry validation and an encoded WhatsApp handoff to the number in the supplied design.
- A mobile swipeable testimonial section, with sample reviews clearly identified.
- Lightweight CSS transitions and scroll reveals; reduced motion is respected.
- Local WebP images with responsive sizes, lazy loading and a prioritised hero image.
- Locally hosted fonts; no font CDN, animation library, tracking scripts or payment integration.
- Pre-rendered page content for a quicker first paint and readable HTML.

## Update content

- `src/data.js`: contact numbers, fleet, destinations and sample testimonial copy.
- `src/App.jsx`: page sections and interactions.
- `src/styles.css`: brand colours, spacing, responsive breakpoints and animation rules.
- `src/booking.js`: enquiry validation, vehicle suggestion and WhatsApp message generation.
- `public/assets/`: local photos, SVG assets and fonts.

The WhatsApp form prepares a message after validation. The visitor then chooses **Open WhatsApp** to review and send it. The site does not confirm a booking, collect payments or store enquiries on a server. Confirm the contact numbers, actual fleet, prices and business terms before public launch.

The testimonial content is illustrative copy from the design brief, not verified customer feedback. Replace it with permissioned real reviews. Stock vehicle photos represent categories and do not guarantee a particular vehicle model or seating layout.

## Design adaptations

The teal and blue palette, photo-led hero, horizontal fleet cards, destination grid, staggered benefits, booking steps, travel banner and footer form follow the supplied Figma design. The mobile layout reflows into a single column where appropriate. A 12–20-seat traveller option fills the gap in the supplied categories. Spelling and copy were cleaned up, and the Kodaikanal photo was corrected to match its location.

The original elephant-herd hero has been restored as requested. Two original pale circular assets overlap its lower edge, with the travel highlights bar layered above them. The updated Help Me Choose banner uses the supplied transparent adviser portrait, darker blue card and new text/button layout. See `ASSET_CREDITS.md` for sources and supplied-asset source notes.

## Checks

```sh
npm test
npm run build
npm run check:build
```

The automated checks cover date validity, required fields, passenger limits, vehicle boundaries, safe URL encoding, pre-rendered content, local asset references and compressed bundle budgets. Browser checks cover the responsive page and interactive controls. These checks are not a guarantee of a particular Lighthouse score or connection speed.
