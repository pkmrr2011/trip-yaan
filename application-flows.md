# Application Flows — How TripYaan Works

This document explains every journey in TripYaan from start to finish, both for your **customers** and for your **internal team**.

---

## 1. Website & Admin Banner Management Flow

**Goal:** Your marketing/content team controls every banner, photo, and section on the website directly from the Admin Panel.

1. An Admin or Content Editor opens the **Media Library** in the Admin Panel and uploads images/banners from their computer.
2. In the **Banners / Homepage** section, they choose where the banner appears (e.g., *Main Hero Banner*, *Spotlight Banner*, *Build-Your-Trip Banner*, *Why TripYaan Banner*, *Offers Strip*, or *Locations Page Header*).
3. They can upload both a **Desktop** and a **Mobile** banner image, set the headline, button text, and link, and choose whether it shows on **National (Domestic)**, **International**, or **Both**.
4. As soon as they click Save, the live website updates automatically.

---

## 2. Public Package Browsing Flow

**Goal:** Every published package is visible to all visitors—no login required.

1. A visitor opens the website and switches between **Domestic** and **International** views, or visits the **Locations** / **Packages** pages.
2. They filter packages by **Category** (a single package can belong to multiple categories, such as *Mountains* and *Honeymoon*), **Destination**, or **Travel Mode** (*Flight, Train, Bus, Cab*).
3. Opening a package shows its full itinerary, route stops, highlights, photo gallery, inclusions, and exclusions.
4. From there, the visitor can either **Send an Inquiry / Request a Callback** or **Customize** the trip.

---

## 3. Custom Package Flow (Self-Service or Admin-Assisted)

**Goal:** Visitors do not need to create an account or log in. Every custom trip is tied to their inquiry and shared via a private link visible only to them and your team.

### Path A — Customer Builds Their Own Custom Trip
1. The visitor clicks **Build Your Trip / Customize** and completes the **5-step journey**:
   - **Step 1 (Destination):** Picks up to 3 destinations, domestic/international, must-see places, first-time vs. repeat visit, and departure city.
   - **Step 2 (Dates & Travellers):** Chooses fixed dates, flexible month, or undecided; enters adults, children, child ages, rooms, and occasion (e.g., Honeymoon, Family).
   - **Step 3 (Travel Style):** Picks trip styles, travel pace (*Relaxed / Balanced / Packed*), and preferred activities.
   - **Step 4 (Budget & Stays):** Selects budget (per-person or whole-trip), preferred travel modes, local transport, stay types, hotel category, and food preference.
   - **Step 5 (Your Details):** Enters name, phone, email, city, preferred contact method (*WhatsApp / Call / Email*), best time to call, passport/visa/insurance needs, and notes.
2. Submitting this creates:
   - A **Lead** record for your sales/planner team.
   - A **Private Custom Package** linked to that lead, with a unique private link.

### Path B — Customer Connects with Admin (Admin Builds on Their Behalf)
1. A visitor submits a quick inquiry or calls/messages your team.
2. A **Travel Planner** opens the Lead in the Admin Panel, creates a **Custom Package** from scratch or from an existing package template, adjusts the itinerary, hotels, images, and quoted price, and saves it.
3. The Planner sends the **private link** to the customer via WhatsApp or Email.
4. **Only that customer** (with the private link) and your Admin team can view that custom package—it never appears on the public website.

---

## 4. Lead & Follow-Up CRM Flow

**Goal:** No customer inquiry is ever forgotten. Planners always know who to call next and why.

1. Every form on the website (Package Inquiry, 5-Step Customizer, Build-Trip Form, Contact/Query Page, Newsletter) automatically creates a **Lead** in the Admin Panel.
2. A **Travel Planner** is assigned to the lead and sets its priority (**Hot, Warm, Cold**).
3. Whenever the planner calls, messages on WhatsApp, or emails the customer, they log the **Follow-Up**:
   - What happened (*Connected, No Answer, Callback Requested, Quote Sent, Not Interested*).
   - When to follow up next (exact **date & time** + channel).
4. Each morning, planners open their **Today's Follow-Ups / Overdue Callbacks** list to work through scheduled calls in order.

---

## 5. Booking, Discounts & Offline Payment Flow

**Goal:** Keep standard package prices untouched when giving customer-specific discounts, and track offline payments across multiple stages.

1. When a customer confirms either a **Public Package** or a **Custom Package**, the team converts it into a **Booking**.
2. **Discounts without changing package data:**
   - The booking records the **Base Price**, any **Discount** (flat amount or percentage, promo code, and reason—e.g., *"Group discount"* or *"Festive offer"*), and the **Final Amount**.
   - A frozen copy (**Snapshot**) of the package details is saved inside the booking, so future edits to the public package never affect past bookings.
3. **Offline Payment Tracking (No Online Gateway):**
   - Payments are collected offline (UPI, Bank Transfer, Cash).
   - Each time money is received, Admin records an entry tagged by stage:
     - **Advance** (at booking confirmation)
     - **Before Trip** (balance cleared prior to departure)
     - **After Trip** (any post-trip settlement)
   - The booking automatically tracks **Total Final Amount**, **Collected Amount**, **Remaining Amount**, and **Payment Status** (*Unpaid, Partial, Paid*).
4. Follow-ups can also be linked directly to a Booking (e.g., *"Call 3 days before travel to collect remaining balance"*).
