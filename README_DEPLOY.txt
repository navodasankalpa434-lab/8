ShadowXcheatZz Giveaway Website
================================

This is a SEPARATE Flask website for the ShadowXcheatZz Free Likes Giveaway.
It does not include or modify your existing reseller dashboard features.

FILES
-----
- app.py: complete Flask website, page design, CSS, JavaScript, registration,
  participant wheel, admin login and random winner draw.
- requirements.txt: Python packages.
- Procfile: Heroku web start command.
- README_DEPLOY.txt: deployment instructions.

HEROKU DEPLOYMENT
-----------------
1. Create a separate Heroku app for this giveaway website.
2. Add the Heroku Postgres add-on. This app uses PostgreSQL for persistent
   registrations and winner records; it does not rely on temporary dyno files.
3. In Heroku > Settings > Config Vars, set:
   ADMIN_USER = your chosen admin username
   ADMIN_PASS = a strong private admin password
   SECRET_KEY = a long random secret string
   DATABASE_URL = supplied by Heroku Postgres (normally added automatically)
4. Upload these four files to a new GitHub repository, or deploy with Heroku CLI.
5. Deploy/redeploy the app. Database tables are created automatically.
6. Confirm DATABASE_URL exists in Config Vars (Heroku Postgres normally creates it automatically).
7. Open the app URL and test a participant registration before sharing it.

CRASH-RESISTANT STARTUP
-----------------------
The web process no longer connects to PostgreSQL while Gunicorn imports app.py.
It initializes the tables on the first request. If the database is missing or
unavailable, the web dyno stays booted and returns a clear HTTP 503 message.
You must still attach Heroku Postgres and ensure DATABASE_URL is present for
registration, participant lists, and winner draws to work.

HEROKU CLI EXAMPLE
------------------
heroku create your-shadowxcheatz-giveaway
heroku addons:create heroku-postgresql:essential-0 -a your-shadowxcheatz-giveaway
heroku config:set ADMIN_USER="your-admin-name" ADMIN_PASS="use-a-strong-password" SECRET_KEY="replace-with-a-long-random-secret" -a your-shadowxcheatz-giveaway
git init
git add .
git commit -m "ShadowXcheatZz giveaway website"
heroku git:remote -a your-shadowxcheatz-giveaway
git push heroku main

If your local branch is named master, use: git push heroku master

HOW IT WORKS
------------
- Public registration asks for name, phone number and Free Fire Player ID.
- Each Player ID can register once.
- The public wheel and participant list show names and Player IDs.
- Phone numbers are private and visible only in the admin participant list.
- Only the admin can log in and start a draw.
- The server randomly selects up to five participants who have not won before.
- The wheel animates to each server-selected winner; the public winners list updates.
- Each participant can win only once.

IMPORTANT
---------
- This is a standalone giveaway app. Do not replace your existing dashboard app.py
  with this project unless you intentionally want a separate app deployment.
- Use a separate Heroku app and repository so the existing dashboard stays untouched.
- Never share ADMIN_PASS or SECRET_KEY.
- Heroku Postgres is required for persistent records. The app will show an error
  if DATABASE_URL is not configured.
- The website does not validate Free Fire IDs against Garena. Confirm IDs before
  delivering giveaway likes.
