# gameyard-calendar
Game Yard Calendar

Event calendar (Jan 2026 – Dec 2040) and 4-court schedule (6:00 AM – 2:00 AM) for Game Yard.

Publish on GitHub Pages

1. Create a repository and upload index.html and README.md.
2. Settings → Pages → Deploy from branch → main / root.
3. Your site will be at https://<username>.github.io/<repo>/.

Share data across devices (required for one shared schedule)

GitHub Pages is static, so without this step each device only sees its own entries.

1. Go to console.firebase.google.com → create a project → Build → Realtime Database → Create database.
2. Copy the database URL and paste it into DB_URL near the top of the script in index.html.
3. Rules tab (simple setup, anyone with the URL can read/write the data):
{ "rules": { "gy": { ".read": true, ".write": true } } }

Notes

• The login is a front-end gate: the password is stored only as a SHA-256 hash, but anyone determined can bypass it. Don't store sensitive customer data here.
• To change the login, hash username:password with SHA-256 and replace AUTH_HASH.
• Courts: tap a slot to cycle open → pickle party (blue) → intimate party (yellow) → open.
