# PropNaija

**Real Estate Management SaaS for Nigerian Agents**

Track houses for rent, land for sale, payment schedules, property locations and collect payments online via Paystack.

## Implemented Features

- ✅ **Real Authentication** – Supabase Auth (email/password), middleware protection, auto agency creation on signup
- ✅ **Add Property Form** – Full form for Houses for Rent & Land for Sale with location coordinates + Supabase insert
- ✅ **Payment Schedule Wizard** – 3-step wizard (Property+Client → Amounts → Confirm) that auto-generates installments
- ✅ **Paystack Payment Links** – Create payment links + webhook that marks installments as paid
- ✅ **Map View** – Properties with lat/lng shown on OpenStreetMap + list of pins + Google Maps deep link
- ✅ Complete database schema with Row Level Security
- ✅ Dashboard, Properties list, Schedules list, Sidebar navigation

## Quick Start

```bash
cd propnaija
npm install
cp .env.example .env.local
```

1. Create a Supabase project
2. Run `supabase/schema.sql` in the SQL Editor
3. Fill `.env.local` with your Supabase URL, anon key, service role key
4. (Optional) Add Paystack test keys for payment links
5. `npm run dev` → http://localhost:3000

## Key Routes

| Route | Description |
|-------|-------------|
| `/register` | Create account + agency (14-day trial) |
| `/login` | Sign in |
| `/dashboard` | KPIs + upcoming payments |
| `/dashboard/properties` | List properties |
| `/dashboard/properties/new` | **Add Property form** |
| `/dashboard/schedules` | Payment schedules |
| `/dashboard/schedules/new` | **Create Schedule wizard** |
| `/dashboard/map` | **Map view with pins** |
| `/api/paystack/create-link` | **Generate Paystack link** |
| `/api/webhooks/paystack` | Paystack webhook handler |

## Generating a Payment Link (example)

```ts
const res = await fetch('/api/paystack/create-link', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    installment_id: '...',
    amount: 750000,
    client_email: 'tenant@email.com',
    client_name: 'Chinedu Okoro',
  }),
});
const { url } = await res.json();
// Share `url` via WhatsApp
```

## Tech Stack

- Next.js 15 (App Router) + TypeScript + Tailwind
- Supabase (Auth, Postgres, RLS, Realtime)
- Paystack
- date-fns, lucide-react

## Next Steps You Can Add

- Property photo upload (Supabase Storage)
- Edit / delete property
- Schedule detail page with “Generate Payment Link” button per installment
- WhatsApp reminder Edge Function
- Google Maps / Leaflet multi-marker map
- Subscription billing with Paystack subscriptions

## Property Image Upload

1. Run `supabase/storage.sql` in the SQL Editor (creates `property-photos` bucket + RLS policies)
2. On **Add Property** (`/dashboard/properties/new`) you can:
   - Drag & drop or click to upload up to 8 images
   - JPG / PNG / WebP, max 5 MB each
   - Preview thumbnails, remove individual photos
   - First image becomes the cover photo
3. Photos are stored in Supabase Storage under `{agency_id}/...` and public URLs are saved in `properties.photos`
4. Property list and detail pages display the cover image and gallery


## Southeast Asia–Inspired Features

Inspired by platforms like PropertyGuru, 99.co and Rumah123:

### 1. Strong Search & Filters
- Full-text search (title, area, LGA, address)
- Filter by type (House / Land), status, state, bedrooms, min/max price
- URL-based filters (shareable, bookmarkable)

### 2. WhatsApp Share
- One-tap “Share on WhatsApp” on every property detail page
- Pre-filled message with title, price and location

### 3. Payment / Installment Estimator
- Interactive slider for deposit % and number of months
- Shows estimated monthly payment (very common on SEA listing pages)

### 4. Featured Listings
- “Featured” badge on cards when status is Under Offer (can be expanded to a real `is_featured` flag later)

### 5. Interactive Multi-Pin Map
- Leaflet + OpenStreetMap
- Blue pins = Houses for Rent, Green pins = Land for Sale
- Click pin → popup + detail card with photo and links
- Auto-fits bounds when multiple properties exist
- “Open in Google Maps” deep link

