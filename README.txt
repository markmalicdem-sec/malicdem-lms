NEW SETUP
1. Supabase SQL Editor: run the files in 1-database in number order (01 to 14). 01 is for a new project only.
2. Authentication: turn off "Confirm email". Add your user with Auto Confirm, then run:
   update profiles set role='admin' where email='you@example.com';
3. Put your project URL and publishable key in 2-website/config.js. Never use the secret key.
4. Upload ONLY the files inside 2-website to GitHub. Settings > Pages > main, / (root).

ALREADY SET UP
Run only the database files you have not run yet (02 is safe to repeat). Keep your filled-in config.js.
Running a content file again overwrites your edits to those lessons.

NEVER upload 1-database or this zip to GitHub: they contain the quiz answers.
