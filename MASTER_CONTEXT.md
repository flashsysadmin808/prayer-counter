# Prayer Counter — Master Build Context

## Project Goal
A lightweight, shareable website for community prayer accumulation. Multiple people contribute to a shared prayer count. Hosted as a static site with Supabase as the backend.

---

## Tech Stack
| Layer | Choice |
|---|---|
| Frontend | Vanilla HTML/CSS/JS (single `index.html`, no build step) |
| Fonts | Google Fonts: Cormorant Garamond (headings) + Inter (body) |
| Backend/DB | Supabase (DB + real-time + REST) |
| Hosting | Netlify Drop or GitHub Pages (free, static) |

---

## User Flow

### Landing Page
- Passphrase field (masked, with show/hide toggle)
- **Access Prayer Page** button — hashes passphrase, looks up in DB, enters prayer view
- **Create New Prayer Page** button — navigates to create view
- Shows error if passphrase not found

### Create View
- Prayer name input (e.g. "Hail Mary", "Morning Prayers")
- Passphrase input + dice button to generate (format: `adjective-noun-number`, e.g. `gentle-dove-417`)
- **Create Prayer Page** — validates, hashes passphrase, inserts to DB, enters prayer view
- Shows error if passphrase already taken

### Prayer View
- Large animated total count display + prayer name
- "Live" badge with real-time updates from Supabase
- **Add Prayers** section: number input + quick-add (+1, +10, +33, +54, +100) + Confirm button
- "+X added just now" feedback after submission
- Share section: displays current passphrase + Copy Passphrase button
- Leave button — unsubscribes from real-time, returns to landing

---

## Passphrase Design
- Only way to access a prayer page — no public URLs exposed
- Stored as SHA-256 hash in DB; plaintext never saved
- Hashed client-side via `crypto.subtle.digest` (native browser API, no library)
- Normalized before hashing: `passphrase.trim().toLowerCase()`
- Unique constraint on `passphrase_hash`: 1 passphrase = 1 prayer page

---

## Supabase Setup

### Step 1 — Create project
Go to https://supabase.com and create a new project.

### Step 2 — Run this SQL in the SQL Editor

```sql
CREATE TABLE prayers (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  passphrase_hash TEXT NOT NULL UNIQUE,
  total_count BIGINT DEFAULT 0 NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE prayers ENABLE ROW LEVEL SECURITY;

CREATE POLICY "public_read"   ON prayers FOR SELECT USING (true);
CREATE POLICY "public_insert" ON prayers FOR INSERT WITH CHECK (true);
CREATE POLICY "public_update" ON prayers FOR UPDATE USING (true);

CREATE OR REPLACE FUNCTION increment_prayer_count(prayer_id UUID, amount INTEGER)
RETURNS VOID LANGUAGE SQL SECURITY DEFINER AS $$
  UPDATE prayers SET total_count = total_count + amount WHERE id = prayer_id;
$$;

ALTER PUBLICATION supabase_realtime ADD TABLE prayers;
```

### Step 3 — Get credentials
- Go to **Project Settings → API**
- Copy `Project URL` — paste as `SUPABASE_URL` in index.html
- Copy `anon / public` key — paste as `SUPABASE_ANON_KEY` in index.html

---

## Key JavaScript Patterns

```js
// Hash passphrase (SHA-256, client-side, no library needed)
async function hashPassphrase(passphrase) {
  const data = new TextEncoder().encode(passphrase.trim().toLowerCase());
  const buf = await crypto.subtle.digest('SHA-256', data);
  return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2,'0')).join('');
}

// Real-time subscription
db.channel('prayer-' + id)
  .on('postgres_changes', {
    event: 'UPDATE', schema: 'public', table: 'prayers', filter: `id=eq.${id}`
  }, (payload) => updateCountDisplay(payload.new.total_count))
  .subscribe();

// Atomic increment (prevents race conditions with concurrent users)
await db.rpc('increment_prayer_count', { prayer_id: id, amount: count });
```

---

## CSS Design System

| Token | Value | Usage |
|---|---|---|
| `--bg-primary` | `#0f0e17` | Page background |
| `--bg-card` | `rgba(255,255,255,0.04)` | Glassmorphism cards |
| `--gold` | `#d4a017` | Primary accent, borders |
| `--gold-light` | `#f5c842` | Count number |
| `--amber` | `#f59e0b` | Button gradient end |
| `--text-primary` | `#f0ead6` | Warm cream text |
| `--error` | `#f87171` | Error messages |
| `--success` | `#86efac` | Live badge |

Animations: floating gold particles, count "bump" scale on update, live pulse dot, view fade-ins.

---

## Deployment

### Option A — Netlify Drop (recommended, ~30 seconds)
1. Go to https://app.netlify.com/drop
2. Drag `index.html` onto the page — get a live URL instantly

### Option B — GitHub Pages
1. Create a new GitHub repo, push `index.html` to `main`
2. Repo Settings → Pages → Source: `main` / `root`
3. Live at `https://<username>.github.io/<repo-name>`
