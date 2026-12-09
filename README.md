# Pallet Quoter

Quoting and shop drawings for timber pallet manufacturers in Australia and New Zealand.

**Live:** [palletquoter.com](https://palletquoter.com) · **App:** [palletquoter.com/app](https://palletquoter.com/app/index.html)

Enter the pallet dimensions and choose your timber. Pallet Quoter costs every board and bearer by the metre at your own rates, applies your labour and markup, and produces a scaled shop drawing and a one-page A4 quote for the customer to approve.

It started as an internal tool for a family-run pallet business in Melbourne, where every custom quote was worked out by hand. It is now a public product for other manufacturers.

## What it does

- **Build:** pallet size, top and bottom boards, bearers and leader boards, with board gaps worked out automatically and a live 3D model you can turn and zoom.
- **Quote:** materials, labour and markup (as a percentage or a dollar amount per pallet), quantity, and GST for Australia (10%) or New Zealand (15%).
- **Documents:** a customer quote PDF and an internal cost breakdown PDF, each on one A4 page, with the business's logo and a scaled shop drawing.
- **History and presets:** saved quotes keep their quote numbers; common pallets can be saved as presets.
- **Prices:** each business keeps its own timber price list.
- **Works without an account:** everything is stored on the device and works offline after the first visit. An optional account (Supabase) backs up prices and quotes and keeps them in sync across devices.

## Tech

React and Vite, three.js through React Three Fiber for the 3D model, Supabase for optional accounts and sync, Vitest for tests. Installable as a web app.

## Running it

```bash
npm install
npm run dev      # http://localhost:5173
npm test         # price, sync and merge tests
npm run build
```

Accounts are optional. To switch them on, copy `.env.example` to `.env.local` and fill in the Supabase values. Without them the app keeps everything on the device.

## Where things are

```
index.html, src/landing/   Landing page
app/index.html, src/       The quoting app (components, styles, utils)
src/utils/calculations.js  Pricing and gap calculations, with tests
src/sync/                  Optional account sync and merge, with tests
privacy/                   Privacy page
```

`HANDOFF.md` has the full development context, branch state and decisions so far.

## Licence

Private - For internal business use
