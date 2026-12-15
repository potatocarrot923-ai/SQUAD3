# SQUAD 3 — Infographic Exhibition

A static two-link exhibition website backed by Supabase.

- **Visitor page:** `index.html` (also available as `visitors.html`)
- **Reporter workspace:** `reporters.html` (reporter sign-in required)
- **Supabase Q&A setup:** `supabase/qa_setup.sql`

The visitor page is the site's default home page. It does not include the reporter inbox, reporter sign-in, or reporter-name editing controls. Visitors must provide their name when asking a question; that name is stored separately and is visible only to the assigned reporter and an authorized administrator under the supplied Row Level Security policies.

## 1. Publish it with GitHub Pages

1. Download and extract this ZIP file on your computer.
2. Create a new GitHub repository. A public repository is the simplest option for a public exhibition.
3. Upload **the extracted files and folders** into the repository's top level. Do not upload only the ZIP file. Keep the six presentation files next to `index.html` and `reporters.html`; keep `qa_setup.sql` inside the `supabase` folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then save.
7. Once GitHub Pages finishes publishing, open the published site URL.

### Your two links

Assuming GitHub Pages publishes the repository at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`:

- **Visitors:** `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`
- **Reporters:** `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/reporters.html`

Share only the visitor link with the audience. Give the reporter link to reporters and administrators. The reporter page still requires a valid Supabase sign-in and a matching `reporter_accounts` assignment; knowing the URL alone does not grant access.

## 2. Supabase setup

The two HTML pages already contain the Supabase project URL and browser-safe publishable key that were present in the supplied website. A Supabase publishable key is intended for browser use. **Never put a service-role key or secret key in this repository or either HTML file.**

1. Open the existing Supabase project.
2. Go to **SQL Editor → New query**.
3. Open `supabase/qa_setup.sql`, copy the entire file, paste it into the editor, and run the complete query. Do not select or run only a fragment of the SQL.
4. In **Authentication → Users**, create email/password accounts for the reporters. Disable public sign-up if it is not needed.
5. For each reporter, copy the user's UUID from Authentication → Users and assign the matching fixed reporter ID (1–11). Example for reporter 1:

   ```sql
   insert into public.reporter_accounts (user_id, reporter_id, is_admin)
   values ('PASTE-AUTH-USER-UUID-HERE', 1, false);
   ```

   Repeat with the correct reporter ID for each reporter. Do not assign the same reporter ID to two different users because the table enforces one account per reporter.

6. For an administrator account, create the Auth user and assign it separately:

   ```sql
   insert into public.reporter_accounts (user_id, reporter_id, is_admin)
   values ('PASTE-ADMIN-AUTH-USER-UUID-HERE', null, true);
   ```

7. In Supabase **Database → Publications → supabase_realtime**, enable `reporter_questions` and `reporter_answers` if you want live question/answer updates. The pages can still load Q&A using normal requests when Realtime is not enabled.

## 3. Existing exhibition storage

This Q&A SQL adds the Q&A tables, account assignments, RPC function, trigger, and RLS policies. It intentionally does **not** replace the existing `reporter_infographics` table or the `reporter-files` Storage bucket used by the original upload/gallery feature. Those existing objects and their write policies must remain configured in your Supabase project. Do not run unrelated older setup SQL files over a live project without reviewing them first.

The six original local presentation files are included at the repository root:

- `Trazona 3eq Portfolio.html`
- `BAUTISA_3-EQs (1).pdf`
- `ESCORRO_ Infographics 3 EQ's.pdf`
- `SON_INFO-1.pdf`
- `VELASCO-3-EQs.pdf`
- `YGONIA_3_EQ_ (1).pdf`

Keep these filenames unchanged because the pages refer to them. The current exhibition also contains placeholder cards for reporters 7–11; add their files through the existing reporter upload workflow when those projects are ready.

## 4. Quick checks after deployment

- Open the visitor link in a private/incognito browser window. Confirm the exhibition loads and that **Ask Reporter** asks for a visitor name before submitting.
- Submit a test question to one reporter. Confirm the question appears in that reporter's inbox after signing into the reporter link.
- Confirm the reporter can see the visitor name and reply.
- Open the visitor link again and confirm the public thread shows the question and answer but does not reveal the visitor's name.
- Confirm a visitor cannot access reporter controls from the visitor page.

## Troubleshooting

- **Q&A says the setup is missing:** confirm the entire `supabase/qa_setup.sql` file ran successfully in the correct Supabase project.
- **Reporter sign-in says access is not assigned:** confirm the signed-in Auth user's UUID has a row in `public.reporter_accounts` with the correct `reporter_id` or `is_admin = true`.
- **Presentations do not open:** check that all six presentation files are in the same repository folder as `index.html`, with exactly the filenames listed above.
- **Uploads fail:** check the existing `reporter_infographics` table, `reporter-files` bucket, and their existing RLS/Storage policies. These are separate from the Q&A setup SQL.
- **Realtime does not update instantly:** enable both Q&A tables in the `supabase_realtime` publication, or use the page's reload controls.

## Important limitation

GitHub Pages only hosts the static website. Supabase provides the database, authentication, file storage, and live Q&A services. Running the SQL and configuring reporter accounts in Supabase is still required before shared Q&A and reporter sign-in can work.
