# EventLens

<a href="https://deepwiki.com/angelospk/eventlens"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>

Φωτογραφίες εκδήλωσης, από τον φακό στην οθόνη του χώρου. Ένας φωτογράφος ανεβάζει,
ένας διαχειριστής εγκρίνει, και η βραδιά παίζει σε προτζέκτορα ή στα κινητά του κόσμου.

SvelteKit static app (prerendered, GitHub Pages, installable PWA) + ένας Cloudflare
Worker με D1 + R2.

## Routes & endpoints

| URL | Ποιος | Τι κάνει |
|-----|-------|----------|
| `/` | Φωτογράφος (passcode) | Επιλογή φωτό (με δυνατότητα καταχώρισης σε προηγούμενη βραδιά) -> επεξεργασία στον browser (downscale + logo + χρωματισμός + AVIF, σε Web Worker) -> upload σε R2 -> confirm. Offline ουρά σε IndexedDB, χειροκίνητο retry. |
| `/manager` | Διαχειριστής (passcode) | Έγκριση / απόκρυψη / οριστική διαγραφή ανά φωτογραφία, τίτλος βραδιάς, διακόπτης αυτόματης δημοσίευσης, λήψη. |
| `/live` | Κανείς (δημόσιο) | Γκαλερί για τα κινητά των καλεσμένων με μία καρτέλα ανά βραδιά· ανανεώνεται μόνη της. |
| `/wall` | Κανείς (δημόσιο) | Full-screen slideshow για προτζέκτορα + χορηγικά. |

Worker (`worker/src/index.ts`):

| Endpoint | Auth | Τι κάνει |
|---|---|---|
| `GET /auth` | φωτογράφος ή διαχειριστής | Ανταλλάσσει το passcode με token 16 ωρών. |
| `GET /img/<key>` | δημόσιο | Σερβίρει τη φωτογραφία από το R2, edge-cached για έναν χρόνο. |
| `POST /sign` | φωτογράφος | Κρατάει pending γραμμή, γυρίζει signed PUT URL. |
| `POST /meta` | φωτογράφος | Επιβεβαίωση upload· εφαρμόζει το auto-approve της βραδιάς. |
| `GET /list` | διαχειριστής | Όλες οι φωτό μιας ημερομηνίας + οι ρυθμίσεις της. |
| `POST /moderate` | διαχειριστής | approve / hide / pending, ανά φωτό ή μαζικά. |
| `POST /delete` | διαχειριστής | Οριστική διαγραφή από R2 και D1. |
| `POST /event` | διαχειριστής | Τίτλος + διακόπτης αυτόματης δημοσίευσης. |
| `GET /wall` | δημόσιο | **Μόνο** οι εγκεκριμένες φωτό, edge-cached. |

## Κατάσταση

| # | Sub-project | Κατάσταση |
|---|-------------|-----------|
| 1 | Capture + Process + Upload | Deployed |
| 2 | Manager UI | Deployed |
| 3 | Moderation (approve / hide / delete) | Υλοποιημένο |
| 4 | Photo Wall | Deployed |
| 5 | PWA + offline | Υλοποιημένο |
| 6 | Tokens + rate limiting + σερβίρισμα εικόνων | Υλοποιημένο |
| 7 | AI curation (vision scoring, captions) | Δεν ξεκίνησε |

Specs: `docs/superpowers/specs/`.

## Πώς δουλεύει μια βραδιά

1. Ο **διαχειριστής** ανοίγει το `/manager`, βάζει τίτλο και αποφασίζει αν η δημοσίευση
   είναι **αυτόματη** ή **με έγκριση**. Το default είναι με έγκριση: τίποτα δεν γίνεται
   δημόσιο χωρίς να το δει άνθρωπος.
2. Ο **φωτογράφος** ανοίγει το `/`, βάζει το passcode μία φορά και διαλέγει φωτογραφίες.
   Κάθε μία σμικρύνεται στα 2560px, παίρνει λογότυπο και χρωματισμό, γίνεται AVIF μέσα σε
   Web Worker (δεν παγώνει η οθόνη) και ανεβαίνει. Χωρίς δίκτυο μπαίνουν στην ουρά.
3. Ο **διαχειριστής** εγκρίνει ό,τι θέλει, μαζικά ή μία-μία, και σβήνει οριστικά ό,τι δεν
   πρέπει να υπάρχει πουθενά.
4. Το **κοινό** βλέπει το `/live` στο κινητό, και ο **προτζέκτορας** το `/wall`.

Οι δύο δημόσιες σελίδες δείχνουν **μόνο** εγκεκριμένες φωτογραφίες.

### Wall, live και ενσωμάτωση

- Προτζέκτορας: `https://<origin>/wall`. Κουμπί πλήρους οθόνης, κρύβεται μετά από 3s.
- Η ημερομηνία είναι η σημερινή (τοπική) και **γυρίζει μόνη της** μετά τα μεσάνυχτα.
  Κλείδωμα σε συγκεκριμένη μέρα: `?date=YYYY-MM-DD`.
- Χορηγικά: `static/sponsors.json` (μήνυμα ή εικόνα, προαιρετικό `durationMs`).
  Λάθος ή άδειο αρχείο -> το wall συνεχίζει μόνο με φωτό.
- Ενσωμάτωση σε εξωτερική σελίδα (π.χ. WordPress/Elementor) με ένα iframe και αυτόματο
  resize ύψους: δες [EMBED.md](EMBED.md).

### PWA

Το `/` εγκαθίσταται σαν εφαρμογή (Android: "Add to Home screen", iOS: Μοιραστείτε ->
Στην οθόνη Αφετηρίας, desktop: το εικονίδιο στη μπάρα διευθύνσεων). Ο service worker
κρατάει το app shell, οπότε ανοίγει και χωρίς δίκτυο.

Δύο όρια του iOS που αξίζει να ξέρεις: δεν υπάρχει Background Sync, άρα η ουρά αδειάζει
μόνο όσο η εφαρμογή είναι ανοιχτή· και το Safari καθαρίζει την IndexedDB μετά από ~7
μέρες αχρησίας, οπότε μην αφήνεις φωτογραφίες στην ουρά για την επόμενη βδομάδα.

## Ανάπτυξη

```sh
bun install
bun run dev          # frontend (Vite) στο :5173
bunx wrangler dev    # worker τοπικά στο :8787
bun test             # unit tests (bun:test)
bun run check        # svelte-check
bun run build        # static build -> build/
```

Ο frontend διαβάζει το Worker URL από το `VITE_WORKER_URL` (fallback `http://localhost:8787`).
Ο service worker είναι ενεργός μόνο στο production build.

Για τοπική δουλειά: `cp .dev.vars.example .dev.vars` και συμπλήρωσέ το. Το `ALLOWED_ORIGIN`
εκεί πρέπει να δείχνει στο localhost του Vite, αλλιώς ο browser κόβεται από CORS, γιατί η
τιμή του production είναι το origin του GitHub Pages. Επίσης
`bunx wrangler d1 migrations apply eventlens --local` για τη βάση.

## Deploy

- **Worker:** `bunx wrangler deploy`. Πριν το πρώτο deploy της moderation:
  `bunx wrangler d1 migrations apply eventlens --remote`. Secrets μέσω
  `wrangler secret put`: `PASSCODE`, `MANAGER_PASSCODE`, `TOKEN_SECRET`
  (`openssl rand -base64 32`), `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`.
  Λεπτομέρειες: `worker/DEPLOY.md`.
- **Frontend:** auto-deploy σε GitHub Pages με push στο `main`
  (`.github/workflows/deploy.yml`).

## Ασφάλεια

- **Το passcode δεν αποθηκεύεται ποτέ στον browser.** Το `/auth` το ανταλλάσσει με ένα
  υπογεγραμμένο token 16 ωρών και αποθηκεύεται μόνο αυτό. Σημασία έχει επειδή όλα τα
  project sites μοιράζονται το `*.github.io` origin, άρα το web storage δεν είναι δικό μας
  μόνο. Το token του φωτογράφου επιβιώνει reload, του διαχειριστή πεθαίνει με την καρτέλα.
- **Τα tokens υπογράφονται με ξεχωριστό τυχαίο secret** (`TOKEN_SECRET`), όχι με το
  passcode. Δελεαστικό να παραχθεί το κλειδί από το passcode, αλλά είναι παγίδα: το token
  είναι `ρόλος.λήξη.υπογραφή` με τα δύο πρώτα γνωστά, οπότε όποιος κλέψει ένα token θα
  μπορούσε να σπάσει offline ένα passcode που διάλεξε άνθρωπος. Και ακριβώς αυτό το
  σενάριο προσπαθούμε να καλύψουμε. Ανάκληση πρόσβασης = αλλαγή **και** των δύο.
- **Οι λάθος προσπάθειες περιορίζονται** σε 10 ανά λεπτό ανά IP. Μετρώνται μόνο οι
  αποτυχίες, οπότε μια γεμάτη βραδιά δεν αγγίζει ποτέ το όριο. Το όριο είναι ανά
  τοποθεσία Cloudflare, όχι παγκόσμιο: επιβραδύνει το brute force, δεν το κάνει αδύνατο,
  άρα διάλεξε passcode που δεν μαντεύεται.
- Οι συγκρίσεις passcode γίνονται σε σταθερό χρόνο.

## Γνωστά όρια

- Μια κρυφή φωτογραφία φεύγει αμέσως από τις δημόσιες σελίδες, αλλά το αρχείο παραμένει
  προσβάσιμο σε όποιον έχει ήδη το άμεσο URL του (το κλειδί περιέχει uuid, δεν μαντεύεται).
  Για να εξαφανιστεί εντελώς, θέλει διαγραφή, η οποία καθαρίζει και το edge cache της
  εικόνας, όχι μόνο το αρχείο.
- Το `/live` κάνει polling κάθε 20 δευτερόλεπτα. Είναι φθηνό επειδή η απάντηση είναι
  edge-cached, αλλά δεν είναι push: μια νέα φωτογραφία εμφανίζεται μέσα σε ~20s.
