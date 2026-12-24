# Voice Bill Calculator (PWA)

A mobile-first, installable Progressive Web App (PWA) designed for fast voice-based measurement and billing in **Hindi**, **Bengali**, and **English**. Built for Android Chrome with multi-page **A4 PDF/print** output, automatic invoice numbering, party ledgers, and UPI payment QR codes.

## Key Features
- **Multilingual Voice Input:** Speak continuously in Hindi (`hi-IN`), Bengali (`bn-IN`), or English (`en-IN`). Also includes **Auto-Add Mode** for Gboard/keyboard voice typing.
- **Smart Quarter-Fraction Rule:**
  - `Number + 1` → `.25` (e.g., `2 1` / `दो एक` / `কুড়ি এক` → `2.25` / `20.25`)
  - `Number + 2` → `.50` (e.g., `16 2` / `16 दो` → `16.50`)
  - `Number + 3` → `.75` (e.g., `13 3` / `13 तीन` → `13.75`)
  - `Number` only → `.00` (e.g., `13` → `13.00`)
  - Recognizes Bengali **`কুড়ি` (`कुड़ी`) = 20**, traditional Hindi terms (`सवा`, `साढ़े`, `पौने`, `डेढ़`, `ढाई`), and **`double` / `डबल` / `ডাবল`** & **`triple` / `ट्रिपल`** repeat commands.
- **Error Protection:** Merged-digit stream splitter (fixes fused speech-to-text outputs like `4540` → `45, 40` and `281332` → `28.25, 33.50`), configurable **Max Limit** (default `99`), **Voice Confirm**, **Outlier Highlight**, and **Loud Voice Recheck** (`#1 → End` with 10-item subtotals).
- **10-Item Grouped Subtotals & Multi-Page A4 Billing:** Automatically groups entries into columns of 10 with subtotals, displays **Total Items**, **Grand Total**, and **Average**, and paginates cleanly onto **A4 sheets** (`Page X of Y`).
- **Complete Business Suite:**
  - Permanent **Company Details**, **Stamp Upload**, and **Signature Pad / Upload**
  - **Rate, Discount, GST (0–28%), Paid & Balance Due** tracking (`Paid / Partial / Due`)
  - **UPI Payment QR Code** auto-printed on the last A4 page
  - **Auto-Increment Invoice Numbering** (custom prefix, starting number, digit padding)
  - **Daily / Monthly Sales Report** & **Party-wise Ledger** with quick search
  - **1-Tap WhatsApp & Email Share**, **CSV Export**, and **Full JSON Backup / Restore**
- **Full UI Language Switcher:** Switch the entire interface between **हिंदी**, **বাংলা**, and **English** anytime.

## How to Use
1. Open the hosted HTTPS link (GitHub Pages) in **Google Chrome** on Android.
2. Tap **⋮ → Install app / Add to Home screen** to install it as an icon.
3. Open **Settings** to save your Company Details, Invoice Prefix/Number, Stamp, Signature, and UPI ID.
4. On the **Calculator** tab, pick your voice language, tap the **Mic** (and allow microphone permission), and dictate your items continuously.
5. Open **A4 Bill / PDF** to preview pages, share via **WhatsApp / Email**, print/save as **PDF**, or export **CSV**.
6. Tap **+ New Bill** to archive the current invoice and start the next auto-numbered bill.

## Privacy & Storage
All bills, company details, stamp, and signature images are stored locally inside your browser (`localStorage`). Use **Download Backup (`.json`)** inside **Settings** anytime to keep a safe backup.
