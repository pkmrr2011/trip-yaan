# Database & Tables Explained (Client Guide)

TripYaan stores all website content, uploaded banners, customer inquiries, custom trips, and bookings in **12 organized tables** inside a **PostgreSQL** database.

Below is a plain-English explanation of what each table stores and what every field means.

---

## 1. Admin Users (`admin_users`)
Stores the staff accounts who can log into the TripYaan Admin Panel.

| Field | What It Means |
|---|---|
| **ID** | Unique system number for the staff member |
| **Email** | Login email address |
| **Name** | Staff member's display name (e.g., *Aman*, *Riya*) |
| **Password Hash** | Securely encrypted password (never stored in plain text) |
| **Role** | Permission level: **Super Admin**, **Content Editor**, or **Travel Planner** |
| **Is Active** | Whether the staff member can currently log in |
| **Created At** | Date and time the account was created |

---

## 2. Media Library (`media_assets`)
Stores every photo and banner image uploaded by your team from the Admin Panel.

| Field | What It Means |
|---|---|
| **ID** | Unique system number for the image |
| **Name** | Friendly file name (e.g., *Kashmir Winter Banner*) |
| **Kind** | Whether it was **Uploaded** directly or added via an **External URL** |
| **Storage Key** | Internal file location in cloud storage |
| **Public URL** | Web link used to display the image on the site |
| **Mime Type** | Image format (e.g., JPG, PNG, WebP) |
| **File Size** | Size of the uploaded file |
| **Tags** | Searchable labels (e.g., *hero, kashmir, banner*) |
| **Uploaded By** | Which admin user uploaded it |
| **Created At** | Date and time it was uploaded |

---

## 3. Website Banners (`banners`)
Controls **every promotional and section banner** across the website—all uploaded and managed from Admin.

| Field | What It Means |
|---|---|
| **ID** | Unique system number for the banner |
| **Placement** | Where the banner appears (*Hero, Spotlight, Build Trip, Why Us, Offer Strip, Locations Header, International Header*) |
| **Market** | Which version of the site shows it (*National, International, or Both*) |
| **Eyebrow** | Small label text above the main headline |
| **Title** | Main banner headline |
| **Subtitle** | Supporting description text |
| **CTA Label** | Button text (e.g., *Explore Trips*) |
| **CTA Link** | Page URL the button opens |
| **Desktop Image** | Link to the uploaded desktop banner image in Media Library |
| **Mobile Image** | Optional separate banner image optimized for mobile screens |
| **Sort Order** | Display order if multiple banners share a spot |
| **Is Active** | Turn the banner On or Off without deleting it |
| **Updated At** | Last time the banner was edited |

---

## 4. Categories (`categories`)
Stores trip themes such as *Mountains, Beaches, Heritage, Adventure, Wildlife, Road Trips, Honeymoon*.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Slug** | Web-friendly URL name (e.g., `honeymoon`) |
| **Name** | Short category name |
| **Title** | Display heading shown on category cards |
| **Description** | Short summary of this trip style |
| **Image** | Link to the uploaded category image in Media Library |
| **Is Visible** | Show or hide this category on the website |
| **Sort Order** | Display order on the website |

---

## 5. Locations (`locations`)
Stores destinations featured on the **Locations** and **International** pages (e.g., *Goa, Manali, Ladakh, Bali, Thailand*).

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Slug** | Web-friendly URL name (e.g., `goa`, `bali`) |
| **Name** | Destination name |
| **Region** | State or region (e.g., *Himachal*, *South India*) |
| **Country** | Country name (e.g., *India*, *Indonesia*) |
| **Market** | Whether it is **Domestic** or **International** |
| **Image** | Link to the uploaded destination photo in Media Library |
| **Starting Price** | Lowest "starting from" price shown on the card |
| **Tagline** | Short catchy line (e.g., *Pine forests and mountain air*) |
| **Is Visible** | Show or hide this destination on the website |
| **Sort Order** | Display order |

---

## 6. Packages (`packages`)
Stores all **public travel packages** visible to every website visitor.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Slug** | Web-friendly URL (e.g., `kashmir-valley-in-bloom`) |
| **Trip Code** | Internal reference code (e.g., `TY-KAS-01`) |
| **Status** | **Published** (live on site) or **Draft** (hidden) |
| **Market** | **Domestic** or **International** |
| **Title** | Package title |
| **Location** | Links to the main destination in **Locations** |
| **Categories** | List of **Categories** this package belongs to (supports multiple categories per package) |
| **Nights / Days** | Trip duration (e.g., 5 Nights / 6 Days) |
| **Stops** | Route summary (e.g., *Srinagar • Gulmarg • Pahalgam*) |
| **Summary** | Overview description of the trip |
| **Cover Image** | Main package photo from Media Library |
| **Gallery** | Additional photos shown on the package detail page |
| **Rating & Reviews** | Star rating and review count |
| **Original Price** | Standard/strikethrough price |
| **Default Travel Mode** | Default mode selected (*Flight, Train, Bus, or Cab*) |
| **Mode Pricing** | Price and availability for each travel mode (*Flight, Train, Bus, Cab*) |
| **Style Tags** | Tags like *Family, Scenic, Luxury* |
| **Trip Notes** | Best time to visit, highest altitude, driving notes, and vehicle notes |
| **Highlights** | Key experiences with badge, description, and photo |
| **Route Stops** | Stop-by-stop route with nights stayed and notes |
| **Day-by-Day Itinerary** | Full daily plan (title, description, photo, activities, stay, meals) |
| **Included / Excluded** | What is covered in the price and what is not |
| **Created / Updated At** | Timestamps for creation and last edit |

---

## 7. Bundles (`bundles`)
Stores combo offers that group multiple packages together with optional add-ons and bundle discounts.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Slug** | Web-friendly URL |
| **Status** | **Published** or **Draft** |
| **Name** | Bundle title |
| **Tagline & Description** | Short hook and detailed explanation |
| **Cover Image** | Bundle photo from Media Library |
| **Included Packages** | List of packages included in this bundle |
| **Add-ons** | Optional paid extras (name and price) |
| **Discount Type & Value** | None, Percentage, or Flat amount off |
| **Homepage Placement** | Where it shows (*None, National, International, Both*) |
| **Show In Offers** | Whether it appears in the Homepage Offers section |
| **Created / Updated At** | Timestamps |

---

## 8. Leads (`leads`)
Every customer who submits any form on the website is stored here—no customer login needed.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Source** | Where they came from (*Package Inquiry, Customize Wizard, Build Trip Form, Query Page, Newsletter*) |
| **Status** | Pipeline stage (*New, Contacted, Quote Sent, Booked, Archived*) |
| **Priority** | Lead temperature (*Hot, Warm, Cold*) |
| **Is Read** | Whether a team member has opened this inquiry |
| **Full Name, Phone, Email** | Customer's contact details |
| **Message** | Customer's notes or message |
| **Destination & Budget** | Where they want to go and their budget range |
| **Interested Package** | Link to the package they inquired about (if applicable) |
| **Details** | Structured answers from the form or wizard |
| **Assigned To** | Which Travel Planner owns this lead |
| **Next Follow-Up At** | Exact date and time scheduled for the next call/message |
| **Follow-Up Channel** | How to reach them (*Call, WhatsApp, Email, Meeting*) |
| **Last Contacted At** | When the team last spoke to them |
| **Lost Reason** | Reason if the lead was archived/not converted |
| **Created / Updated At** | Timestamps |

---

## 9. Custom Packages (`custom_packages`)
Stores **private, tailor-made trips** created either by the customer through the 5-step wizard or by a Travel Planner on their behalf. Visible **only** to that customer (via their private link) and the Admin team.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Code** | Human-readable quote number (e.g., `CP-2026-018`) |
| **Access Token** | Private security code used in the shareable link (`/proposal/[token]`) |
| **Lead** | Connects this custom trip to the customer's **Lead** record |
| **Base Package** | Optional starting template from **Packages** |
| **Created By Type** | Whether created by the **Customer** or by **Admin** |
| **Created By Admin** | Which Travel Planner built or edited it |
| **Status** | *Draft, Submitted, Quoted, Accepted, or Expired* |
| **Title & Destination** | Custom trip title and destination |
| **Cover Image & Gallery** | Custom photos from Media Library shown on the proposal page |
| **Travellers & Dates** | Group size and travel dates |
| **Quoted Price** | Final custom price offered to the customer |
| **Valid Until** | Quote expiry date |
| **Personal Note** | Personal message from the Travel Planner to the customer |
| **Journey Preferences** | All 5-step wizard answers (must-see spots, pace, hotel type, food preference, visa/passport/insurance needs, best call time) |
| **Package Data** | Full customized itinerary, route, highlights (with photos), travel mode, and inclusions |
| **Created / Updated At** | Timestamps |

---

## 10. Bookings (`bookings`)
Created when a customer confirms a **Public Package** or **Custom Package**. Keeps **discounts, customer details, and offline payments completely separate** so public package prices never change.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Booking Reference** | Customer-facing booking ID (e.g., `TY-2026-0042`) |
| **Lead** | Links back to the customer's **Lead** record |
| **Package / Custom Package** | Which package or custom trip they booked |
| **Customer Name, Phone, Email** | Primary traveller contact info |
| **Travel Mode** | Selected mode (*Flight, Train, Bus, Cab*) |
| **Travel Start & End Dates** | Trip departure and return dates |
| **Adults & Children Count** | Number of travellers |
| **Traveller Details** | Names, ages, and ID details of all travellers |
| **Base Amount** | Standard price before any discount |
| **Discount Type & Value** | None, Percentage, or Flat discount given |
| **Discount Amount** | Exact amount deducted |
| **Discount Code & Reason** | Promo code or reason for the discount (e.g., *Early Bird*, *Admin Special*) |
| **Final Amount** | Net payable amount (`Base Amount - Discount Amount`) |
| **Collected Amount** | Total offline money received so far |
| **Remaining Amount** | Balance still to be collected (`Final Amount - Collected Amount`) |
| **Payment Status** | *Unpaid, Partial, or Paid* |
| **Payment Entries** | Detailed log of every offline payment (*Stage: Advance / Before Trip / After Trip*, amount, method like UPI/Cash/Bank Transfer, date, who recorded it, note) |
| **Booking Status** | *Pending, Confirmed, In Progress, Completed, or Cancelled* |
| **Package Snapshot** | Frozen copy of the trip details at the time of booking |
| **Special Requests** | Dietary, room, or accessibility notes |
| **Assigned To** | Travel Planner managing this booking |
| **Created / Updated At** | Timestamps |

---

## 11. Follow-Ups (`follow_ups`)
Logs every call, WhatsApp message, or callback reminder for both **Leads** and **Bookings**, powering the team's daily call queue.

| Field | What It Means |
|---|---|
| **ID** | Unique system number |
| **Lead** | Linked inquiry (if pre-booking) |
| **Booking** | Linked booking (if post-booking, e.g., balance payment reminder) |
| **Assigned To** | Which Travel Planner needs to make the call |
| **Channel** | *Call, WhatsApp, Email, or Meeting* |
| **Status** | *Pending, Completed, Missed, or Cancelled* |
| **Scheduled At** | Exact date and time to follow up |
| **Completed At** | When the follow-up actually happened |
| **Outcome** | Result (*Connected, No Answer, Callback Requested, Quote Sent, Payment Promised, Not Interested*) |
| **Note** | Summary of what the customer said |
| **Created At** | Timestamp |

---

## 12. Site Configurations (`site_configs`)
Stores global website settings and layout configurations in 4 clean records:

| Config Key | What It Stores |
|---|---|
| `settings` | Company phone, WhatsApp number, email, footer tagline, and social media links |
| `homepage_national` | Section order, headings, featured destinations, feelings cards, testimonials, journal stories, and offers for the **Domestic** homepage |
| `homepage_international` | Same layout and content controls for the **International** homepage |
| `wizard` | All options shown in the 5-step trip customizer (destinations, departure cities, travel styles, activities, stay types, hotel categories, food preferences, and budget ranges) |
