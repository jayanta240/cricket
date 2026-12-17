# Cricket Connect

Responsive React + Vite website based on the supplied Cricket Connect reference video.

## Pages and features
- Home page with stadium hero, platform overview, featured tournaments and latest stories
- Domestic tournaments with category filters and live text search
- International tours and destination highlights
- Player and organization opportunities
- Player community page
- News and cricket insights
- Image gallery with category filters and detail modal
- Contact form with client-side submission feedback
- Admin CMS sign-in presentation (authentication is not connected yet)

## Run locally
Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Production notes
This is currently a frontend implementation. The contact form does not yet send data to an API or email service, and the admin portal is a UI shell without authentication. Tournament entries, dates, contact details and article cards are sample content and should be replaced with verified business data before launch. Photography is loaded from Unsplash and requires internet access.
