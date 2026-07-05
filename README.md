# Watchify — Dynamic Watch Collection Website

A fully dynamic PHP + MySQL + Bootstrap 5 website for a watch e‑commerce collection,
with a hand‑built 3D CSS watch as the hero centerpiece, glassmorphism product cards,
and a blue/white "midnight sky" theme.

## Stack
- **PHP 8** (PDO + MySQL) — all pages are server-rendered and pull data live from the database
- **MySQL** — brands, categories, and products live in real tables, not hardcoded arrays
- **Bootstrap 5** — grid, navbar, dropdowns
- **Vanilla CSS/JS** — 3D watch animation, tilt-on-hover product cards, scroll reveals

## Pages
| File | What it does |
|---|---|
| `index.php` | Home — 3D hero watch, category tiles, featured products, brand strip |
| `brand.php` | All brands grid, or `?slug=aurellia` for a single brand + its products (filterable by category) |
| `category.php` | All categories grid, or `?slug=men` (also `women`, `kids`, `couple`) — filterable by brand, sortable by price/newest |
| `about.php` | About Us — story, stats, values |

Menu structure (in `includes/header.php`, fully dynamic from the database):
```
Home
Brand  ▸ All Brands, Aurellia, Nordic Pulse, Kronos Forge, Velora, Chronia Kids ...
Category ▸ Men, Women, Kids, Couple
About Us
```
Add a new brand or category by inserting a row in the database — it appears in the
menu automatically, no code changes needed.

## Setup (XAMPP / WAMP / MAMP / any local PHP+MySQL stack)

1. Copy the whole `watchify` folder into your server root:
   - XAMPP: `C:\xampp\htdocs\watchify`
   - MAMP: `/Applications/MAMP/htdocs/watchify`
2. Start Apache and MySQL from your control panel.
3. Import the database:
   - Open **phpMyAdmin** → *Import* → choose `database.sql` → Go
   - or via terminal: `mysql -u root -p < database.sql`
4. Check `config/database.php` — defaults are `localhost` / `watchify` / user `root` / empty password.
   Update `DB_USER` / `DB_PASS` if your MySQL is configured differently.
5. Visit `http://localhost/watchify/` in your browser.

## Customizing
- **Add a product**: insert into the `products` table (brand_id, category_id, price, dial_color, strap_type, is_featured, is_new).
- **Add a brand**: insert into `brands` — a 2-letter `logo_text` is used for the round brand mark.
- **Colors/fonts**: everything lives in CSS variables at the top of `assets/css/style.css`.
- **The 3D watch**: pure CSS (no images/libraries) in the `.wf-watch*` classes — case, face, hands,
  and tick marks are all layered `div`s animated with `transform` and `@keyframes`.

## Notes
- No product images are used — the "watch" visuals are CSS/gradient-built so the whole
  site works instantly with zero image assets. Swap `.wf-mini-watch` / `.wf-watch-case`
  for `<img>` tags whenever you have real product photography.
- All user-facing output is escaped with `htmlspecialchars()`; all database queries use
  prepared statements (PDO) to prevent SQL injection.
