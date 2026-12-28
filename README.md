# Malicdem LMS
## 1. Database (Supabase)
1. Create a project at supabase.com.
2. SQL Editor: paste all of `setup.sql` and Run (once, on a new project).
3. Authentication settings: turn **off** "Confirm email" and keep sign-ups allowed.
4. Authentication > Users > Add user: create your admin account (tick auto-confirm), then run in SQL Editor:
   `update profiles set role='admin' where email='you@yourschool.edu';`
5. Put your project URL and publishable (anon) key in `config.js`. Never use the secret key.

## 2. GitHub Pages
Upload all files, then Settings > Pages > Deploy from branch (main, root).

## 3. Accounts
Sign in as admin, create a teacher and a student account, and set the teacher's role. There are no default passwords.
