# Lumovy League 2.0 on Vercel

One page (index.html). Live scores are stored in Google Firebase (free plan).
Viewers need no login. Scorekeepers sign in with the link in the footer.

## 1. Firebase (about 10 minutes)
1. Go to console.firebase.google.com, create a project (Analytics not needed).
2. Build > Firestore Database > Create database (production mode, any nearby region).
3. Firestore > Rules: paste firestore.rules, put your scorekeepers' emails in the list, Publish.
4. Build > Authentication > Get started > Email/Password > Enable.
5. Authentication > Users > Add user: one account per scorekeeper (email + password).
6. Project settings (gear) > General > Your apps > Web (</>) > register app.
   Copy the firebaseConfig values.

## 2. Edit index.html
Near the bottom, inside "SETTINGS":
- paste the firebaseConfig values
- put the same scorekeeper emails in SCOREKEEPERS

## 3. Vercel
1. Create a GitHub repo, upload index.html (and these files).
2. vercel.com > Add New > Project > import the repo > Deploy (no build settings needed).
3. Firebase > Authentication > Settings > Authorized domains: add your
   your-project.vercel.app domain (and any custom domain).

## 4. Bring over earlier results
Sign in as a scorekeeper on the live site. While the database is still empty,
the gold bar shows "Import earlier results": click it once.
