# Project memory

## Product intent & audience

- Marketplace/classifieds app where **sellers** list products with photos and contact info, and **buyers** browse/visit product pages and reach out to sellers.
- Sellers manage listings through a listing form and have a public-facing seller dashboard.

## Brand personality & voice

- Described by users as wanting "beautiful, not cookie cutter" production-grade UI; avoid generic templated looks.
- Assistant explanations are practical and feature-focused.

## Visual design & UX direction

- React + Vite + Tailwind CSS; Lucide React for icons; `@/` path alias for `src/` imports.
- Product page includes a photo gallery with arrows and dot indicators to flip through multiple photos.
- Listing form shows uploaded photo thumbnails with remove actions; first photo becomes the cover image.
- Contact method rendered as a single contextual CTA button (call, WhatsApp chat, Instagram, or TikTok profile link) depending on seller's preferred method.
- Seller dashboard shows seller name, contact info, Trusted Seller badge when applicable, listing counts (available/sold), and a full item grid.
- Sign-up form shows a password hint under the input: "At least 6 characters — numbers are fine, like 200812 or 0788998899" to communicate that numeric passwords are acceptable.

## Decisions, constraints & rationale

- Sellers can upload up to **5 photos** per listing (JPG, PNG, WebP; max 5 MB each) directly from device; optional Image URL field remains as an alternative/legacy path.
- First uploaded/photo becomes the cover image.
- Preferred contact method is an explicit field on listings with four options: phone call, WhatsApp, Instagram, TikTok — paired with a phone number or profile link.
- Fallback: if no listing contact entered, product page falls back to seller's profile phone number.
- "Trusted Seller" badge logic exists and is surfaced on the seller dashboard; qualification criteria not yet specified in context.
- A database migration was added to support image/contact fields; project uses a storage backend for uploads (requires live sign-in + real file to fully verify).
- Authentication is powered by **Supabase Auth**; the service enforces a minimum 6-character password that cannot be lowered from app code — only from Supabase dashboard settings. Numeric-only passwords (e.g., 200812, 0788998899) are accepted as long as they meet the 6-character minimum.
- App-side sign-up form does not impose its own password rules; constraints come from Supabase's auth server.

## Open questions & assumptions

- Real photo-upload-to-storage path unverified in-browser (needs live auth + real file).
- "Trusted Seller" qualification criteria unspecified.
- Seller dashboard route/search discoverability (e.g., how buyers navigate beyond "View all items from this seller") not detailed.
- Assumption: Supabase is configured for auth, db, and file storage.
- Whether the user will adjust Supabase dashboard password policy to allow shorter passwords (below 6 chars) is unresolved; current app cannot do this.