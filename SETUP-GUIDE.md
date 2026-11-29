# One-Time Setup: Publishing and the Website Editor

This is done **once**, by whoever manages the website (about one hour). Afterwards, staff edit the website in
their browser using the [Staff Guide](STAFF-GUIDE.md), and nothing here needs repeating.

**How it fits together**

- **GitHub** stores the website files and keeps a full history of every change (free).
- **Netlify** builds the website and hosts it. It rebuilds automatically after every published change (free at your size).
- **The editor** at `yoursite/admin` lets staff change content with simple forms. Staff sign in with free GitHub accounts.

---

## Step 1: Create the GitHub repository

1. Create a GitHub account for the company at **github.com** (use a shared company email, for example `web@...`).
2. Optional but recommended: create an **organisation** (for example `muhsineen-farms`) so the website doesn't belong to one person.
3. Create a new repository named `website`. Choose **Private**. Do not add a README.
4. Install **GitHub Desktop** (desktop.github.com) and sign in with the company account.
5. In GitHub Desktop: **File → Clone repository**, choose `website`, and pick a folder on your computer.
6. Copy **everything inside this project folder** (`build`, `content`, `docs`, `images`, `site-source.html`, `netlify.toml`, `requirements.txt`, `.gitignore`, `README.md`) into that cloned folder.
   On Windows, make sure hidden files such as `.gitignore` are copied too.
7. In GitHub Desktop, type the summary "Initial website" and click **Commit to main**, then **Push origin**.

## Step 2: Publish with Netlify

1. Go to **app.netlify.com** and sign up **with GitHub** (same company account).
2. **Add new site → Import an existing project → GitHub**, then choose the `website` repository.
3. Netlify reads `netlify.toml` and fills in the settings automatically (build command and `website` publish folder). Click **Deploy**.
4. After 2–3 minutes the site is live at an address such as `https://muhsineen-farms.netlify.app`.
   Rename it under **Site configuration → Change site name** if you like.

## Step 3: Connect your own domain (e.g. muhsineenfarms.com)

1. In Netlify: **Domain management → Add a domain**, and follow the instructions to point your domain to Netlify at your domain registrar.
2. HTTPS is set up automatically.
3. Then go to **Deploys → Trigger deploy → Deploy site** once. The build uses the main domain automatically for
   search engines, sharing previews and the sitemap.

## Step 4: Turn on editor sign-in

1. In GitHub (company account): **Settings → Developer settings → OAuth Apps → New OAuth App**.
   - Application name: `Muhsineen Farms Website Editor`
   - Homepage URL: your website address, e.g. `https://www.muhsineenfarms.com`
   - Authorization callback URL: **`https://api.netlify.com/auth/done`**
2. Click **Register application**, then **Generate a new client secret**. Keep this page open.
3. In Netlify: **Site configuration → Access & security → OAuth → Install provider**, choose **GitHub**,
   and paste the **Client ID** and **Client Secret**.
4. Open `https://yoursite/admin/` and click **Login with GitHub**. You should see the editor.

## Step 5: Give staff access

1. Each staff editor creates a free account at **github.com** (personal or work email).
2. In the repository: **Settings → Collaborators → Add people**, enter their GitHub username, choose **Write** access.
3. They accept the email invitation, then sign in at `yoursite/admin/`.
4. Send them the **Staff Guide**.

To remove someone (for example when they leave), delete them from **Collaborators**. Access stops immediately.

## Step 6: Before launch

- In the editor, check **Contact & Delivery → Contact details** has the real WhatsApp number.
- Replace the draft **Vacancies**, crop **prices** and **Page Texts** items listed in the project notes.
- Complete the yellow [placeholders] in **Page Texts → Privacy Policy** and **Terms of Use**.
- Follow `SEO-AND-SHARING.md` to submit the site to Google.

---

## Good to know

- **Approvals.** Saving creates a draft; nothing goes live until someone sets it to *Ready* and clicks *Publish*.
  Agree internally who publishes (for example, staff set items to *Ready* and a manager publishes).
- **Undo.** Every published change is recorded in GitHub. To reverse one, open GitHub Desktop → **History**,
  right-click the change → **Revert changes in commit**, then **Push origin**. Netlify republishes in about two minutes.
  Netlify also keeps every previous version: **Deploys → choose an older deploy → Publish deploy**.
- **Failed builds.** If content would break the site (for example a required field missing), Netlify stops the build and
  the previous version stays online. The reason is shown under **Deploys** in Netlify.
- **Design changes** (layout, new sections) are made in `site-source.html` by a developer. After a design change,
  run `python3 build/extract_content.py` so the editor's page-text fields match the new design.
- **Candidate portal (Supabase).** The `SUPABASE_URL` and `SUPABASE_ANON_KEY` settings are in `site-source.html`
  (search for them). See `SUPABASE-SETUP.md`.
- **Cost.** GitHub and Netlify free plans are sufficient for this site. Netlify's free plan includes a monthly build
  allowance that is far more than normal editing needs.
