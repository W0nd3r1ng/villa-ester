# Villa Ester – Repo Restructure Plan

Goal: clean, organized repo that **still works**.
Everything is done with `git mv` (keeps history) in **small phases**, testing after each one.

> ⚠️ I could only see the file tree, not the file contents. Every place where a path might break is listed in
> **"Paths that must be checked"**. Do the `Select-String` searches before and after each phase.

---

## 0. Before you start

```powershell
cd C:\Users\asus\Documents\Projects\villa-ester
git status                      # must be clean
git checkout -b cleanup         # work on a branch, main stays safe
```

Confirm it runs **before** touching anything (so you know what "working" means):

```powershell
cd backend
npm install
node app.js                     # or npm start – note which command works
```

Open the site, log in, make a test booking, upload a proof image. Write down what you tested; repeat after every phase.

---

## 1. Problems in the current structure

| Problem | Files |
|---|---|
| 20+ markdown notes dumped in the root | `BOOKING_*.md`, `DEPLOYMENT*.md`, `MONGODB_*.md`, `*_IMPLEMENTATION.md`, `REJECT_BOOKING_FIX.md`, … |
| Frontend mixed with config, scripts and tests | `index.html`, `login.html`, `clerk.html`, `style.css`, `script.js`, … |
| ~12 test HTML pages in root | `test-*.html`, `quick-api-test.html`, `check-reviews.html`, `add-test-reviews.html` |
| One-off Node scripts in root | `create-test-user(s).js`, `create-user-ray.js`, `delete-all-bookings.js`, `check-users.js`, `setup-env.js`, `get-network-info.js` |
| Test scripts scattered (root **and** backend) | `test-*.js` |
| Two `package.json` files (root + backend) | need to know which one Render/dev actually uses |
| Possible duplicates | `create-test-user.js` / `create-test-users.js` / `create-user-ray.js` / `backend/scripts/createUsers.js` |
| **Sensitive stuff committed** | `backend/.env.backup`, `uploads/proof/*` (customers' payment proofs) |
| Inconsistent model file names | `cottage.js`, `user.js` vs `Booking.js`, `Review.js` |
| `ims.py` unexplained in root | unknown purpose |

---

## 2. Target structure

```
villa-ester/
├── .gitignore
├── README.md                  # short: what it is, how to run, links to docs/
├── render.yaml                # MUST stay in root (Render reads it there)
├── package.json               # keep only if actually used (see §5)
├── package-lock.json
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── clerk.html
│   ├── css/
│   │   ├── style.css
│   │   ├── login-style.css
│   │   └── clerk-style.css
│   ├── js/
│   │   ├── script.js
│   │   ├── login.js
│   │   └── clerk.js
│   └── images/                # moved from /images
│
├── backend/
│   ├── app.js
│   ├── package.json
│   ├── controllers/  middleware/  models/  routes/     (unchanged)
│   ├── scripts/               # all one-off/admin/seed scripts
│   │   ├── seed/              # populateCottages, populate-reviews, createUsers…
│   │   ├── maintenance/       # delete-all-bookings, remove_duplicate_phones, check-users…
│   │   └── setup/             # setup-env, get-network-info, check-jwt-secret
│   └── uploads/proof/         # runtime data – gitignored (see Phase 4)
│
├── ai/                        # unchanged (recommender.py, simple_recommender.py, requirements.txt)
│
├── tests/
│   ├── manual/                # the test-*.html pages
│   └── scripts/               # the test-*.js files
│
└── docs/
    ├── README.md              # index of all docs
    ├── deployment/
    ├── database/
    ├── implementation/
    └── troubleshooting/
```

---

## 3. Phases (do in order, test after each)

### Phase 1 – Docs (zero risk, nothing imports markdown)

```powershell
mkdir docs\deployment, docs\database, docs\implementation, docs\troubleshooting

git mv DEPLOYMENT.md                                   docs/deployment/
git mv DEPLOYMENT_UPDATE_GUIDE.md                      docs/deployment/
git mv NETWORK_ACCESS_SETUP.md                         docs/deployment/
git mv start-backend.md                                docs/deployment/

git mv MONGODB_SETUP.md                                docs/database/
git mv MONGODB_CHECKLIST.md                            docs/database/

git mv BOOKING_DATA_RETENTION_IMPLEMENTATION.md        docs/implementation/
git mv BOOKING_SYSTEM_UPDATE.md                        docs/implementation/
git mv DATE_VALIDATION_IMPLEMENTATION.md               docs/implementation/
git mv DAY_TOUR_AUTO_CHECKOUT_IMPLEMENTATION.md        docs/implementation/
git mv PASSWORD_CHANGE_IMPLEMENTATION.md               docs/implementation/
git mv PASSWORD_RESET_IMPLEMENTATION.md                docs/implementation/
git mv PENDING_BOOKINGS_NOTIFICATION_IMPLEMENTATION.md docs/implementation/

git mv COTTAGE_AVAILABILITY_TROUBLESHOOTING.md         docs/troubleshooting/
git mv REJECT_BOOKING_FIX.md                           docs/troubleshooting/

git commit -m "docs: move markdown notes into docs/"
```

Then create `docs/README.md` with a simple index linking to each file.
**Keep** `README.md` in root, plus `ai/README.md` and `backend/controllers/README.md` where they are.

✅ Test: nothing to test – just confirm links in `README.md` still point to the right place.

---

### Phase 2 – Tests and scripts (low risk, run them once to check)

```powershell
mkdir tests\manual, tests\scripts
mkdir backend\scripts\seed, backend\scripts\maintenance, backend\scripts\setup

# manual HTML test pages
git mv add-test-reviews.html          tests/manual/
git mv check-reviews.html             tests/manual/
git mv quick-api-test.html            tests/manual/
git mv test-ai-recommendations.html   tests/manual/
git mv test-api-login.html            tests/manual/
git mv test-booking-data-retention.html tests/manual/
git mv test-booking-flow.html         tests/manual/
git mv test-login-form.html           tests/manual/
git mv test-login-registration.html   tests/manual/
git mv test-login-script.html         tests/manual/
git mv test-password-reset.html       tests/manual/
git mv test-review.html               tests/manual/

# test scripts (root)
git mv test-api-health.js             tests/scripts/
git mv test-cottage-availability.js   tests/scripts/
git mv test-login-api.js              tests/scripts/
git mv test-reject-fix.js             tests/scripts/
git mv test-user-creation.js          tests/scripts/

# test scripts (backend)
git mv backend/test-availability.js        tests/scripts/
git mv backend/test-available-numbers.js   tests/scripts/
git mv backend/test-booking-creation.js    tests/scripts/
git mv backend/test-email.js               tests/scripts/
git mv backend/scripts/test_booking_gcash.js tests/scripts/

# one-off / admin scripts
git mv create-test-user.js            backend/scripts/seed/
git mv create-test-users.js           backend/scripts/seed/
git mv create-user-ray.js             backend/scripts/seed/
git mv backend/scripts/createUsers.js backend/scripts/seed/
git mv backend/scripts/populateCottages.js backend/scripts/seed/
git mv backend/populate-reviews.js    backend/scripts/seed/

git mv delete-all-bookings.js         backend/scripts/maintenance/
git mv check-users.js                 backend/scripts/maintenance/
git mv backend/scripts/remove_duplicate_phones.js backend/scripts/maintenance/
git mv backend/debug-bookings.js      backend/scripts/maintenance/

git mv setup-env.js                   backend/scripts/setup/
git mv get-network-info.js            backend/scripts/setup/
git mv backend/check-jwt-secret.js    backend/scripts/setup/

git commit -m "chore: group tests and scripts into tests/ and backend/scripts/"
```

**What will break:** moved `.js` files that use relative `require('./models/...')`, `require('../backend/...')`, or `dotenv` with a relative `.env` path. Moved `.html` test pages that load `style.css`, `script.js`, or `images/...` with relative paths.

Fix by searching (see §4) and adjusting the relative paths (`../` count changes with depth).

✅ Test: run `node backend/scripts/setup/check-jwt-secret.js` and one test script (e.g. `node tests/scripts/test-api-health.js`) – if they run, path fixes worked. Then start the app and confirm it still boots.

> Optional cleanup: compare `create-test-user.js`, `create-test-users.js`, `create-user-ray.js` and `createUsers.js`. If they do the same thing, keep one and delete the rest.

---

### Phase 3 – Frontend (medium risk – this is where things can break)

```powershell
mkdir frontend\css, frontend\js

git mv index.html      frontend/
git mv login.html      frontend/
git mv register.html   frontend/
git mv clerk.html      frontend/

git mv style.css       frontend/css/
git mv login-style.css frontend/css/
git mv clerk-style.css frontend/css/

git mv script.js       frontend/js/
git mv login.js        frontend/js/
git mv clerk.js        frontend/js/

git mv images          frontend/images

git commit -m "refactor: move frontend into frontend/"
```

**Then fix these (they WILL break otherwise):**

1. **HTML links** in all 4 pages:
   - `href="style.css"` → `href="css/style.css"` (same for `login-style.css`, `clerk-style.css`)
   - `src="script.js"` → `src="js/script.js"` (same for `login.js`, `clerk.js`)
   - `src="images/..."` stays `images/...` (still relative to `frontend/`) ✅
   - Links between pages (`login.html`, `index.html`) stay the same ✅ (same folder)
2. **CSS `url(...)`** – paths like `url('images/x.jpg')` must become `url('../images/x.jpg')` (CSS is now in `frontend/css/`).
3. **Express static serving** in `backend/app.js` – look for `express.static(...)`, `res.sendFile(...)`, `path.join(__dirname, '..')`. Point them to `../frontend`.
4. **JS fetch URLs** – if the frontend calls `/api/...` on the same server, fine. If it hardcodes `http://localhost:xxxx`, leave as is.
5. **`render.yaml`** – check `rootDir`, `buildCommand`, `startCommand`, `staticPublishPath`. If it publishes the root as static site, change to `frontend`.
6. **Image paths stored in the database** (e.g. cottage image fields `images/room1.jpg`) – these are resolved relative to the page, so they keep working **as long as the server serves `frontend/` as web root**.

✅ Test: open every page (home, login, register, clerk), check the browser DevTools **Console** and **Network** tab for red 404s, test login + booking + review.

---

### Phase 4 – Uploads and secrets (do carefully)

`uploads/proof/*` is **runtime user data** (customers' payment proofs) and `backend/.env.backup` may contain secrets. Neither belongs in git.

```powershell
# 1. Find where uploads are written/served from
Select-String -Path backend\*.js,backend\**\*.js -Pattern "uploads|multer|proof" 

# 2. Move folder next to the backend
mkdir backend\uploads
git mv uploads/proof backend/uploads/proof
```

Update the multer destination and the `express.static('/uploads', ...)` path in `backend/app.js` / the booking route so the **URL stays `/uploads/proof/<file>`** – existing bookings in MongoDB store that URL, so don't change it.

Add to `.gitignore`:

```
# env / secrets
.env
.env.*
backend/.env
backend/.env.backup

# user uploads (keep the folder, not the files)
backend/uploads/proof/*
!backend/uploads/proof/.gitkeep

node_modules/
```

Then stop tracking them (files stay on your disk):

```powershell
New-Item backend\uploads\proof\.gitkeep -ItemType File
git rm --cached -r backend/uploads/proof
git rm --cached backend/.env.backup
git add backend/uploads/proof/.gitkeep .gitignore
git commit -m "chore: stop tracking uploads and env backup"
```

> 🔐 If `.env.backup` was ever pushed to GitHub, the secrets are in the git history. Rotate them (MongoDB password, JWT secret, email password, any API keys). If the repo is public, also consider that the payment proof images were exposed.

On Render, uploaded files on a normal web service disk are wiped on each deploy unless you use a persistent disk or cloud storage – worth checking separately.

✅ Test: upload a new proof image in a booking, confirm it saves and displays.

---

## 4. Paths that must be checked (search commands)

Run before and after each phase. Each result is a line that may need a path update.

```powershell
# static serving / file sends
Select-String -Path backend\*.js,backend\**\*.js -Pattern "express.static|sendFile|__dirname|path.join"

# relative requires in everything that moved
Select-String -Path (Get-ChildItem -Recurse -Include *.js -Exclude node_modules) -Pattern "require\(['""]\.{1,2}/"

# dotenv / env file locations
Select-String -Path (Get-ChildItem -Recurse -Include *.js -Exclude node_modules) -Pattern "dotenv|\.env"

# html/css references
Select-String -Path *.html,frontend\*.html,tests\manual\*.html -Pattern "href=|src="
Select-String -Path frontend\css\*.css -Pattern "url\("

# deploy config
Get-Content render.yaml
Get-Content package.json
Get-Content backend\package.json
```

(Use `-Exclude node_modules` or run only on your own folders so it doesn't scan thousands of dependency files.)

---

## 5. Decisions to make while doing it

1. **Two `package.json` files** – look at `render.yaml` and the `scripts` in each `package.json`. Keep the one that is actually used for `start`; if the root one is unused, delete it (and its lockfile) to avoid confusion. If root is used for dev helpers only, keep it small.
2. **`ims.py`** – check what it is. If it's part of the recommender, move to `ai/`; if it's an unrelated experiment, put it in `tools/` or remove it.
3. **Model file naming** – `cottage.js` / `user.js` vs `Booking.js` / `Review.js`. Optional. Windows is case-insensitive, **Render (Linux) is not**, so a wrong-case `require` works on your PC but crashes in production. Rename with a two-step `git mv user.js tmp.js; git mv tmp.js User.js` and update every `require`. Skip it if you're short on time.
4. **Route files** – `admin.js` vs `bookingRoutes.js` vs `cottages.js`: optional later cleanup to a consistent `xxxRoutes.js` pattern.

---

## 6. Final checklist

- [ ] `git status` clean, on `cleanup` branch
- [ ] Backend starts with no errors
- [ ] Home page loads with all images and styles
- [ ] Register → login → logout works
- [ ] Clerk/admin page loads and works
- [ ] Booking flow works, proof upload saves and displays
- [ ] Reviews load
- [ ] AI recommendations still respond (check the path to `ai/*.py` that the controller spawns/calls)
- [ ] No 404s in browser DevTools Network tab
- [ ] `render.yaml` start/build commands match the new layout
- [ ] Test deploy on Render from the `cleanup` branch (or a preview) before merging to `main`
- [ ] Merge: `git checkout main; git merge cleanup; git push`

If anything breaks badly: `git checkout main` takes you back to the working version.
