# Backend & Technology Plan

This document outlines the recommended database, backend technology options, team permissions, and step-by-step rollout plan for TripYaan.

---

## 1. Best Database Choice: **PostgreSQL**

**PostgreSQL** is the ideal database for TripYaan because:
- **Reliability for Bookings & CRM:** Leads, custom packages, bookings, and follow-ups stay strictly connected—no lost inquiries or mismatched payment balances.
- **Flexible Yet Simple:** Built-in `JSONB` support lets us store multi-day itineraries, 5-step wizard answers, and offline payment logs inside 12 clean tables instead of 30+ complex tables.
- **Easy Hosting & Backups:** Works seamlessly with managed cloud providers like **Supabase**, **Neon**, or **AWS RDS** with automatic daily backups.

---

## 2. Backend Language: **Go (Golang) vs. Next.js API**

### Option A: **Go (Golang) Backend + Next.js Frontend** *(Great if you want a dedicated backend service)*
- **Why Go is strong:** Very fast, low server cost, handles file uploads and high traffic effortlessly, and gives you a standalone API that can also power future mobile apps (iOS/Android).
- **Trade-off:** Requires maintaining two separate projects (the Next.js website + the Go backend) and keeping data types synced between them.

### Option B: **Next.js Backend Routes + PostgreSQL** *(Fastest to build & maintain)*
- **Why it is strong:** Your frontend is already built in Next.js (TypeScript). Adding the API inside the same repository means one codebase, shared types, and one deployment.

**Summary:** Both pair excellently with **PostgreSQL**. Choose **Go** if you want a dedicated, high-performance backend service (or plan to add mobile apps later); choose **Next.js API** if you want the fastest single-repo launch.

---

## 3. Media & Banner Storage

- All banners and package photos uploaded in the Admin Panel are stored in **Cloud Object Storage** (**Cloudflare R2**, **AWS S3**, or **Supabase Storage**) behind a fast CDN.
- The database (`media_assets`) stores only the image link, tags, and metadata—keeping the database fast and lightweight.

---

## 4. Admin Roles & Permissions

| Role | What They Can Access |
|---|---|
| **Super Admin** | Full access: Dashboard, Leads, Bookings, Packages, Categories, Bundles, Custom Packages, Homepage, Banners, Media, and Settings |
| **Content Editor** | Dashboard, Packages, Categories, Bundles, Homepage, Banners, and Media |
| **Travel Planner** | Dashboard, Leads, Follow-Up Queue, Custom Packages, and Bookings (including offline payment recording) |

---

## 5. Phased Rollout Plan

1. **Phase 1 — Database & Cloud Storage Setup**
   - Provision PostgreSQL and cloud image storage.
   - Create the 12 tables and load existing sample packages, categories, and locations.
2. **Phase 2 — Admin Login, Media Library & Banners**
   - Replace prototype demo login with secure staff authentication.
   - Enable direct image/banner uploads from Admin so every website banner is CMS-controlled.
3. **Phase 3 — Live Website Integration**
   - Connect the public website (Domestic, International, Locations, Package Details, Bundles) to live database data.
4. **Phase 4 — CRM, Custom Packages & Offline Bookings**
   - Connect all website forms to Leads and the Planner Follow-Up Queue.
   - Launch private Custom Package links (`/proposal/[token]`) and Booking management with isolated discounts and offline payment tracking (*Advance / Before Trip / After Trip*).
