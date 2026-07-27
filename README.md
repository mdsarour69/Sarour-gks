# Sarour Store Premium v3 — Cloudflare Workers + D1

এই version-এ frontend, admin panel, shared database, secure user session, atomic purchase এবং verified auto-payment flow একসাথে দেওয়া হয়েছে। এটি static Pages project নয়; **Cloudflare Worker + D1** হিসেবে deploy করতে হবে।

## কী কী ঠিক করা হয়েছে

- User order করলে সব browser/device থেকে admin panel-এ দেখা যাবে
- Admin থেকে product add, edit, feature, stock update ও hide করা যাবে
- Order status update, manual deposit approve/reject, user wallet adjustment
- Automatic payment-এর জন্য SSLCOMMERZ initiate + success/fail/cancel + IPN + Validation API
- Payment verified না হলে wallet credit হবে না
- একই payment/deposit দ্বিতীয়বার credit হবে না
- Order insert, balance deduction ও stock deduction atomic database trigger দিয়ে হয়
- User এবং admin session signed HttpOnly cookie-তে থাকে
- Admin login rate limiting, same-origin protection, CSP এবং security headers
- Wallet ledger, payment history, audit log ও CSV export
- English, বাংলা, Arabic ও Hindi UI
- Responsive premium CSS; mobile bottom navigation

## Fresh deployment

### 1. Node.js install করে project folder খুলুন

```bash
npm install
npx wrangler login
```

### 2. D1 database তৈরি করুন

```bash
npx wrangler d1 create sarour-store-db
```

Command যে `database_id` দেবে, সেটি `wrangler.toml`-এর এই জায়গায় বসান:

```toml
database_id = "REPLACE_WITH_YOUR_D1_DATABASE_ID"
```

### 3. Secret configure করুন

```bash
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put ADMIN_SECRET
npx wrangler secret put SESSION_SECRET
```

`ADMIN_SECRET` ও `SESSION_SECRET` দুইটি আলাদা, random, অন্তত 32-character value দিন। যেমন terminal-এ random secret বানাতে:

```bash
node -e "console.log(crypto.randomBytes(48).toString('hex'))"
```

### 4. Database migration apply করুন

```bash
npm run db:migrate:remote
```

এতে `0001_init.sql` এবং `0002_premium_upgrade.sql` apply হবে।

### 5. Deploy করুন

```bash
npm run deploy
```

Deploy শেষে `*.workers.dev` URL পাবেন।

## পুরোনো v2 database update

1. আগে D1 backup/export রাখুন।
2. নতুন project files upload/replace করুন।
3. একই পুরোনো D1 `database_id` ব্যবহার করুন।
4. চালান:

```bash
npm install
npm run db:migrate:remote
npm run deploy
```

Wrangler শুধু unapplied `0002_premium_upgrade.sql` migration apply করবে।

## Auto payment চালু করা

এই project-এ **SSLCOMMERZ** integration প্রস্তুত আছে। এটি bKashসহ merchant account-এ enabled payment channels দেখাতে পারে। Live payment-এর জন্য আপনার নিজের approved merchant credentials লাগবে।

### Sandbox test

1. SSLCOMMERZ sandbox merchant account খুলুন।
2. Store ID ও Store Password নিন।
3. Secret হিসেবে বসান:

```bash
npx wrangler secret put SSLCOMMERZ_STORE_ID
npx wrangler secret put SSLCOMMERZ_STORE_PASSWORD
```

4. `wrangler.toml`-এ রাখুন:

```toml
[vars]
PAYMENT_MODE = "sandbox"
```

5. Deploy করুন:

```bash
npm run deploy
```

6. Admin panel → Settings:
   - Store Currency ঠিক করুন; Bangladesh payment-এর জন্য সাধারণত `BDT`
   - **Enable auto payments** চালু করুন
   - Save করুন

7. Merchant panel-এর IPN setting-এ দিন:

```text
https://YOUR-DOMAIN/api/payments/sslcommerz/ipn
```

Project initiation request-এও একই IPN URL পাঠায়।

### Live payment

1. SSLCOMMERZ live merchant approval ও live Store ID/Password নিন।
2. Worker secrets-এ live credentials বসান।
3. `wrangler.toml`:

```toml
PAYMENT_MODE = "live"
```

4. পুনরায় deploy করুন এবং live merchant panel-এ IPN URL configure করুন।

**কখনো Store Password, API key বা admin secret source code / `wrangler.toml`-এ লিখবেন না।**

## Direct bKash API

Direct bKash Checkout API ব্যবহার করতে bKash merchant onboarding ও তাদের দেওয়া app key, app secret, username এবং password প্রয়োজন। Sandbox credential ছাড়া direct bKash live flow বানানো যায় না। বর্তমান project SSLCOMMERZ adapter ব্যবহার করে; direct bKash চাইলে একই `payment_sessions` table ও verified callback pattern রেখে আলাদা provider adapter যোগ করতে হবে। বিস্তারিত `AUTO_PAYMENT_API.md`-এ আছে।

## Custom domain

Cloudflare Dashboard → Workers & Pages → আপনার Worker → Settings → Domains & Routes → Add → Custom domain। Domainটি আপনার Cloudflare zone-এ active থাকতে হবে।

## Local test

`.dev.vars.example` কপি করে `.dev.vars` বানান এবং test secrets দিন:

```bash
cp .dev.vars.example .dev.vars
npm install
npm run db:migrate:local
npm run dev
```

`.dev.vars` কখনো GitHub-এ upload করবেন না।

## গুরুত্বপূর্ণ সীমাবদ্ধতা

- Real payment live test merchant credentials ছাড়া করা সম্ভব নয়।
- Currency পরিবর্তন করলে পুরোনো product-এর numeric price স্বয়ংক্রিয়ভাবে convert হয় না; admin থেকে price update করতে হবে।
- Digital product delivery credential source code-এ রাখবেন না। আলাদা encrypted delivery system বা manual fulfillment ব্যবহার করুন।
