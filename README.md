# NOI Optimization Workbook

A web version of the *NOI Optimization Workbook* questionnaire. Property teams sign in, answer the
sections for their role, and submit the workbook for review. Answers save automatically, and a
running "NOI opportunity identified" total updates as the calculation tables are filled in.

It is a static site (HTML, CSS and JavaScript, no build step) backed by [Supabase](https://supabase.com)
for sign-in, data and photo storage.

## Files

| File | Purpose |
|---|---|
| `index.html` | The page shell |
| `app.js` | Screens, navigation and autosave |
| `db.js` | Supabase data access, plus a browser-only demo backend |
| `questionnaire.js` | Every question, table, calculation and section-to-role mapping |
| `styles.css` | Visual design. Colours and type are set as variables at the top. |
| `config.js` | Supabase project URL and publishable key |
| `supabase/schema.sql` | Tables, access rules, workbook locking and photo storage. Safe to re-run. |
| `.vercelignore` | Keeps `README.md` and `supabase/` off the public website |

## Deploying changes

The repository is connected to Vercel. Every push to `main` deploys the site, usually within a minute:

```
git add -A
git commit -m "Describe the change"
git push
```

To roll back, open the project in Vercel → **Deployments** and promote an earlier deployment.

**Database changes are separate.** Pushing does not change Supabase. After editing
`supabase/schema.sql`, open Supabase → **SQL Editor**, paste the whole file and run it with the
**postgres** role.

## Running locally

Serve the folder with any static server (opening `index.html` directly will not load the scripts):

```
python -m http.server 8000
```

Then open http://localhost:8000.

> With the values in `config.js`, the local copy reads and writes the **live database**. To try
> things safely, temporarily blank `SUPABASE_URL` and `SUPABASE_ANON_KEY`. The site then runs in
> **demo mode** and keeps data in your browser only. Don't commit the blanked file.

## Setting up a new Supabase project

1. Create a project at https://supabase.com.
2. In **SQL Editor**, run all of `supabase/schema.sql`. It should finish with "Success".
3. In **Project Settings → API**, copy the project URL and the **publishable** (anon) key into
   `config.js`. The publishable key is designed to be public, because the database rules protect
   the data. Never put a secret or `service_role` key in the site.
4. In **Authentication → URL Configuration**, set the Site URL and Redirect URLs to the site's
   address. Add `http://localhost:8000` for local testing. Confirmation and password reset links
   depend on this.
5. In **Authentication → Emails → SMTP Settings**, set up your own email provider (for example
   Resend or SendGrid). Supabase's built-in sender only delivers to members of your Supabase
   organization and is heavily rate limited, so other users won't receive reset emails without it.
6. Sign up on the site, then make yourself an administrator in the SQL Editor:
   ```sql
   update public.profiles set is_admin = true where email = 'you@company.com' returning email, is_admin;
   ```
   It should return exactly one row.

### Email confirmation

Workbook access is granted by email address. With **Confirm email** turned on (Authentication →
Sign In / Providers → Email), people must prove they own the address they sign up with.

If you turn it off, anyone can register an address that has been invited but not yet used. In that
case, add people to a workbook only **after** they have created their account and you have
confirmed it is them, and create your own account before running the admin step above.

## Using the workbook

1. **Create a workbook** for a property. You become its owner.
2. In **Team & status**, click **Add person**. Enter their work email, choose their access
   (*Editor* answers their sections, *Viewer* reads only, *Owner* can do everything) and tick the
   role or roles they play on this property. Use **Edit** to change either later.
3. Each person signs up or signs in with that email, and the workbook appears with the sections for
   the role you assigned.
4. Answers save a moment after typing. Different people can work on different sections at the same
   time. If two people edit the same section at once, the last save wins.
5. When the workbook is complete, **Submit for review**. Answers and photo uploads lock until an
   owner or administrator reopens it.
6. Download answers at any time as CSV (opens in Excel) or JSON from **Team & status**.

### Who can change status

| Action | Who |
|---|---|
| Submit for review | Owners, editors and administrators, while in progress |
| Mark as reviewed | Administrators, once submitted |
| Reopen for editing | Owners and administrators |
| Delete the workbook | Owners and administrators |

These rules and the lock on submitted workbooks are enforced by the database, not only by the
screens.

### What roles control

Roles decide which sections a person **sees by default and can edit**.

- **The role an owner assigns on a workbook wins.** People can't change it themselves, and it only
  applies to that workbook.
- **Without an assigned role**, the role the person picked at sign-up (changeable under
  **Account**) is used. Assign roles to editors so this choice doesn't matter.
- **Owners and administrators** can edit every section and switch between *My sections* and
  *All sections*.
- **Roles are not a privacy boundary.** Every member of a workbook can read all of its sections,
  because calculations such as $/SF need figures from other sections.

The database enforces which sections each person can save, not only the screens.

## Sections by role

| Section | Answered by |
|---|---|
| How this works | Everyone |
| Site team & asset information | GM, PM, APM |
| Owner investment priorities | Account Lead / Director |
| Leasing & market conditions | Account Lead / Director, Leasing |
| Accounting | Accounting — Controller / Manager |
| SWOT & technical priorities | GM, PM, APM, Operations — Technical |
| Operating cost calibration & contracts | GM, PM, APM |
| Insurance & property tax | GM, PM, APM |
| Other revenue opportunities | GM, PM, APM |
| Prioritization & NOI register | GM, PM |
| Risk & capital projects | GM, PM, Operations — Technical, Operations — Security |
| Data, KPIs & NOI management | GM, PM, APM |
| Tenant engagement & building identity | GM, PM, APM |
| PM submission summary | GM, PM |
| Lease administration | Lease Administration |
| Sustainability | Sustainability Lead |
| Prop tech | Prop Tech Lead |
| Appendix B — Calibration worksheets | GM, PM, APM, Operations — Technical, Operations — Security |
| Appendix C — Other revenue calculations | GM, PM, APM |
| PM team certification | Everyone |

To change who answers a section, edit its `roles: [...]` list in `questionnaire.js` **and** the
matching rows in the `section_roles` insert in `supabase/schema.sql`, then push and re-run the
schema.

## Calculations

- $/SF figures use the GLA entered in *Site team & asset information*.
- Benchmark average, over/under benchmark, payback periods and table totals.
- Prioritization matrix: score out of 20 and a weighted score (40% NOI impact, 20% ease, 15% risk,
  15% tenant value, 10% strategic, out of 100) with P1–P4 bands.
- Appendix C: C = A − B, E = C − D, G = E ÷ SF, and payback for each revenue opportunity.
- Energy: potential NOI = current cost × achievable reduction %.
- The NOI register shows calculated values from other tables as grey hints to confirm.
- The PM submission summary totals the register and the matrix investments.

## Editing the questions

All questions live in `questionnaire.js`. Each field looks like:

```js
{ id: 'market', type: 'textarea', label: 'What are current conditions in the market for this site?' },
```

Field types: `text`, `textarea`, `number`, `currency`, `percent`, `date`, `select`, `radio`,
`yesno`, `checks`, `slider`, `rank`, `photos`, `table`. Changing a label is safe. Changing an `id`
disconnects any answers already saved under the old id.

## Data

| Table | Contents |
|---|---|
| `questionnaires` | One row per property workbook, with its status |
| `questionnaire_members` | Who has access to each workbook (by email), their access level and the roles assigned to them there |
| `responses` | Answers, one row per workbook section, stored as JSON with who saved it and when |
| `profiles` | Name, title, the roles each user picked for themselves, and administrator flag |
| `section_roles` | Which roles answer which section |

Photos are stored in the private `site-photos` storage bucket.

If you add a table, grant signed-in users access to it in `schema.sql` alongside the existing
`grant` lines, and give it row level security policies. New Supabase projects don't grant this
automatically.

## Known limits

- Unsaved edits live only in the open browser tab. The browser warns before closing a tab with
  edits still saving.
- There is no edit history: the latest save of a section replaces the previous one.
