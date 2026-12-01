# The Friends Awards: setup

## 1. Google Sheet + backend
1. Create a new Google Sheet (keep it private; do not share it).
2. Extensions > Apps Script. Delete the default code, paste all of `Code.gs`, save.
3. Select function `setup` > Run. Approve permissions. This creates Voters, Votes, Results, Settings and Media sheets.
4. Project Settings (gear) > Script Properties > add `ADMIN_PASSWORD` = your chosen password. It lives only on Google's server.
5. Deploy > New deployment > type Web app. Execute as: **Me**. Who has access: **Anyone**. Deploy and copy the `/exec` URL.
   (Voters only reach the script, never the spreadsheet itself.)

## 2. Connect the site
Open `config.js` and paste the `/exec` URL into `API_URL`.

## 3. GitHub Pages
1. Create a GitHub repo, upload `index.html` and `config.js` (and an `images/` folder when you have photos). Do not upload `Code.gs` or this file unless you want to.
2. Settings > Pages > Deploy from a branch > `main` / root > Save. Your URL: `https://<user>.github.io/<repo>/`.

## 4. Images
- Sign in via the footer "Admin" link on the homepage. Each moment and Best Picture nominee has Title, Description and Image URL fields. Paste `images/pic1.jpg` (uploaded to your repo) or any public image link. Add and remove pictures there.
- Votes store each item's unique ID, so renaming or swapping photos never affects existing votes.

## 5. Settings and event date
Settings sheet: change `eventDate` (YYYY-MM-DDTHH:MM:SS) for the countdown. Voting open, results visible and ceremony mode are toggled in the admin panel.

## 6. Updating
- Site changes: edit files on GitHub; Pages redeploys in about a minute.
- Backend changes: Deploy > Manage deployments > edit > New version. The URL stays the same.

## Limits
Name-based voting cannot verify identity; a friend could pick someone else's name. Duplicate prevention is server-side (script lock + Voters sheet), not cookies.
