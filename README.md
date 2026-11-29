# Muhsineen Farms Website

| Folder / file | What it is |
|---|---|
| `content/` | All editable content (products, vacancies, leaders, settings, page texts). Edited through the website editor. |
| `images/` | Photos. Staff uploads go to `images/uploads/`. |
| `site-source.html` | The design: layout, styles and site behaviour. Changed by a developer only. |
| `build/` | Scripts that combine the design and content into the finished website. |
| `netlify.toml`, `requirements.txt` | Settings for automatic publishing on Netlify. |
| `docs/` | Guides: **SETUP-GUIDE.md** (one-time setup), **STAFF-GUIDE.md** (for editors), SEO and Supabase guides. |

**Staff:** see `docs/STAFF-GUIDE.md`. Edit content at `https://yoursite/admin/`.

**First-time setup:** see `docs/SETUP-GUIDE.md`.

**Developers:** `pip install -r requirements.txt`, then `python3 build/build.py --preview` builds into `website/`.
On Netlify the domain and preview mode are detected automatically. After changing the page design in
`site-source.html`, run `python3 build/extract_content.py` to refresh the editor's page-text fields
(needs Node.js; this resets `content/pages/` to the text currently in the design).
