# SurePlug — Owner Handover Guide

Welcome to **SurePlug**! This is a complete, live web marketplace featuring:
- **Check Before You Pay** directory (scam alerts, safe badges, voting, photo/video proof)
- **Verified Market** (buy & sell goods with real photos/videos)
- **Private 1-on-1 Chat** (text, photo/video attachments, and live voice notes)
- **Services & Gigs with SureCoins (§) Wallet** (`§1 = $1 USD`, Pending escrow hold, dual-confirmation release, silent 10% platform fee deduction)
- **Live Paystack Funding** & **Multi-Currency Bank Withdrawals** (NGN, USD, GBP, EUR, GHS, KES, ZAR)
- **Owner Admin Panel (`admin.html`)** (clickable stats, user suspend/delete, content moderation, withdrawal approvals, and company platform fee payouts)
- **Legal Pages** (`privacy.html`, `terms.html`, `contact.html`)

---

## 1. Accounts Included / To Transfer
1. **GitHub Repository** — Hosts all website files (`index.html`, `services.html`, `admin.html`, `login.html`, `register.html`, legal pages).
2. **Firebase Project (`sureplug-001`)** — Authentication & Firestore database.
3. **Cloudinary Account** — Stores uploaded photos, videos, and voice notes.
4. **Paystack Account** — Processes live wallet funding.

---

## 2. How to Change the Admin Email (Takes 2 Minutes)
1. Register your new email on the live site via `register.html`.
2. Open **`admin.html`** on GitHub and change:
   ```javascript
   const ADMIN_EMAIL = "hotwosh@gmail.com";
