# TEMURrentUZ — Development Roadmap

This roadmap records the agreed product plan. Features are delivered in stages; listing a feature here does not mean it is already implemented.

## Current foundation
- [x] Astro site hosted through GitHub and Netlify workflow.
- [x] Uzbek and English language choices.
- [x] Vehicle listing form and local preview flow.
- [x] Map panel appears after a vehicle listing is added (current implementation is browser-local).
- [x] Supabase project URL and publishable key added to the frontend Supabase client initialization.
- [ ] Verify the latest Netlify deployment and runtime connection to Supabase.

## Stage 1 — Supabase backend
- [ ] Create database tables for user profiles, vehicle listings, conversations, messages, community groups, group memberships, and reports.
- [ ] Configure Row Level Security (RLS) and least-privilege policies for every table.
- [ ] Configure Supabase Storage for listing photos and videos.
- [ ] Move listings from browser localStorage to the shared database.
- [ ] Add realtime subscriptions where appropriate.
- [ ] Keep all secret/service-role keys on the server; never expose them in browser code.

## Stage 2 — Accounts and identity
- [ ] Email sign-up and sign-in with 6-digit OTP verification.
- [ ] Google OAuth sign-in.
- [ ] Profile creation and editing.
- [ ] Session persistence, sign-out, and account recovery.
- [ ] Configure production email delivery and redirect URLs.

## Stage 3 — Vehicle marketplace
- [ ] Shared vehicle listings visible to all users.
- [ ] Upload and manage vehicle photos and video.
- [ ] Search, filters, sorting, and location-based discovery.
- [ ] Listing details, availability, and contact actions.
- [ ] Map markers based on real listing locations.
- [ ] Owner controls to edit, pause, or remove listings.

## Stage 4 — Messaging and community
- [ ] Private one-to-one conversations between renter and vehicle owner.
- [ ] Message history and realtime updates.
- [ ] One public community chat.
- [ ] User-created open groups that anyone can join.
- [ ] Closed groups with admin approval to join.
- [ ] Group owners/admins, membership controls, and reporting/blocking tools.
- [ ] Notifications for new messages and membership requests.

## Stage 5 — AI assistant
- [ ] Chat-style AI assistant available from a floating button.
- [ ] Natural, open-ended answers (not a fixed FAQ bot).
- [ ] Uzbek and English responses following the selected site language.
- [ ] Help users discover vehicles and understand how to publish listings.
- [ ] Connect to the marketplace data only through a controlled backend.
- [ ] Protect API credentials on the server and apply usage limits.

## Stage 6 — Trust, safety, and quality
- [ ] Report listings, messages, groups, and accounts.
- [ ] Moderation and blocking tools.
- [ ] Input validation, spam protection, and rate limits.
- [ ] Privacy-conscious handling of location and user data.
- [ ] Responsive layout, accessibility, and performance checks.
- [ ] End-to-end testing of signup, listings, chats, and AI assistant.

## Inspiration and future ideas
Review useful patterns from large platforms such as Airbnb, Uber, Telegram, and Booking.com. Adapt ideas to TEMURrentUZ's needs; do not copy their branding, proprietary design, or code.

## Delivery rules
1. Preserve the existing design and working features unless a change is specifically requested.
2. Implement and test one stage at a time.
3. Do not mark a feature complete until it has been tested.
4. A GitHub commit does not by itself prove that Netlify deployed successfully.
5. Never place Supabase service-role/secret keys or AI provider secrets in client-side code.
