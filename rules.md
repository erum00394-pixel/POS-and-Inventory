# StylePOS — Project Rules

Based on `design.md`, all development for the **StylePOS** Clothing Shop Inventory & POS platform must strictly adhere to the following rules:

---

### 1. Design Rules
* **Color Palette:** Strictly use `#F8F9FA` (warm off-white background), `#F1EFEA` (soft pastel cream accent), and `#4F46E5` (primary indigo). Secondary neutrals include `#111827` / `#1F2937` (charcoal text), `#4B5563` / `#6B7280` (muted gray body), and `#E5E7EB` (border dividers).
* **Typography & Layout:** Font family must strictly be `Arial, sans-serif`. The main page container width is capped at `1280px` with margin `0 auto`, maintaining a compact height of ~`2400px`.
* **Section Integrity:** Do not add unapproved or superfluous sections outside the 7 defined sections (Header, Hero, Stats, Features, Preview & Analytics, Pricing, Footer).

---

### 2. Coding Rules
* **Clean & Production-Ready:** Write fully functional, clean, and self-contained HTML/CSS/JS without external CDN dependencies that could break offline.
* **No Placeholders:** Avoid lorem ipsum or empty placeholder widgets. All copywriting, pricing tiers, and garment metrics must represent realistic clothing retail workflows.
* **Category Sales Chart:** The **Men, Women, and Kids** sales analytics chart must render dynamically and crisply with proper tooltips, legends, and smooth responsiveness.

---

### 3. Backend & Database Rules (Supabase)
* **Product Schema:** Store all clothing inventory items with essential apparel attributes: Barcode / SKU, Title, Category (Men/Women/Kids), Size Matrix (S, M, L, XL, XXL), Color Variant, Cost Price, Selling Price, and Real-time Stock Count.
* **Automated Stock Deduction:** When a cashier scans and generates a counter sales receipt, the database trigger must automatically decrement the exact size/color stock count in Supabase.
* **Role-Based Tables:** Separate access tiers into `cashier` and `owner` roles with Row-Level Security (RLS) enabled.

---

### 4. Anti-Fraud Security Rules
* **Cashier Limitations:** Staff accounts can only scan garment tags and generate customer receipts. They cannot alter retail prices, apply manual discounts, or delete existing bills.
* **Owner PIN Authorizations:** Any item return, bill cancellation, or price override requires strict Master Owner PIN or biometric authorization.
* **Immutable Audit Log:** Every single counter event (scan, sale, discount attempt, void, or stock adjustment) must be saved with an unalterable timestamp in the database audit log.
