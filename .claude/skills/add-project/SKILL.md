---
name: add-project
description: Add a new project to the site — landing page, privacy policy and terms of service. Use when publishing legal pages or a landing page for a new app.
argument-hint: "[app-name]"
disable-model-invocation: true
---

# Add a Project

Publish pages for **$ARGUMENTS** on this site. Each project lives in its own
folder, `<app-slug>/`, where the slug is the app name lowercased with spaces
replaced by hyphens.

## 1. Decide which pages are needed

Ask the user which of the three they want. A project does not need all of them.

| Page | File | Template |
| --- | --- | --- |
| Landing page | `<app-slug>/index.html` | `templates/landing.html` |
| Privacy policy | `<app-slug>/privacy.html` | `templates/privacy.html` |
| Terms of service | `<app-slug>/terms.html` | `templates/terms.html` |

## 2. Gather the values

Read `README.md` for the current placeholder table and defaults. Present the
defaults and ask the user only about the fields where the default cannot apply —
in practice `[APP_TAGLINE]`, `[APP_DESCRIPTION]`, the feature bullets, and
`[DATA_COLLECTION_METHODS]`.

## 3. Investigate the app before writing the privacy policy

**Do not publish the privacy template unmodified.** It describes general
obligations under the Australian Privacy Principles, not the app. Publishing it
as-is would describe an app that does not exist, which is the one thing a
privacy policy must not do.

Ask the user where the app's source lives, then read it and establish:

- **Every field of personal data stored.** Read the database schema, not the
  UI — ORM models, migrations, auth tables. Auth tables are the easy miss: they
  routinely hold IP addresses, user-agent strings and OAuth tokens that nobody
  thinks of as "collected".
- **Every third party the data reaches.** Check `.env.example` for credentials,
  and search the *lockfile* rather than `package.json` so transitive SDKs are
  not missed. Include hosting and database providers — they are subprocessors
  even though nobody chose them as "integrations". Check whether fonts, scripts
  or widgets load from a CDN, because those leak the visitor's IP on every page
  view, often before sign-in.
- **What is genuinely absent.** Being able to state that there is no analytics,
  no advertising and no tracking is worth more than vague reassurance — but
  verify it rather than assuming it.
- **Retention and deletion.** Is there an account-deletion path? A cron that
  purges anything? If not, say so plainly; do not describe a retention policy
  the app does not implement.

`okitrack/privacy.html` is the worked example. Every claim in it traces to a
column in the schema or a package in the lockfile.

Where the app's behaviour and the template disagree, the app wins. Add sections
the template lacks, and delete template clauses that are untrue for this app.

## 4. Write the pages

Copy each template to its destination, replace every `[PLACEHOLDER]`, and
**delete the instruction comment block** at the top of the copied file.

The privacy and terms templates navigate back to `index.html`, the project's
landing page. If the project has no landing page, point their nav at
`../index.html` and label it "All projects", as `divy/privacy.html` does.

## 5. Update `index.html`

Add a `<li>` inside `<ul class="app-list">`, linking only the pages that exist:

```html
<li>
  <a class="project-name" href="<app-slug>/index.html">APP_NAME</a>
  <p class="project-desc">Tagline.</p>
  <p class="doc-links">
    <a href="<app-slug>/privacy.html">Privacy Policy</a>
    <a href="<app-slug>/terms.html">Terms of Service</a>
  </p>
</li>
```

If there is no landing page, use `<span class="project-name">` instead of the
anchor, as the Divy entry does.

## 6. Verify before committing

Check that no link points at a file that does not exist:

```bash
grep -rhoP '(?<=href=")[^"#][^"]*' --include=*.html . --exclude-dir=templates \
  | grep -v '^\(https\?:\|mailto:\)' | sort -u
```

Then serve locally with `python3 -m http.server 8000` and walk the links.
Unstyled text means a broken `../style.css` path — project folders must be
exactly one level deep.

## 7. Commit and push

```
feature: add <page types> for <APP_NAME>
```

Stage only the new project folder and `index.html`.

## 8. Confirm the deployment

Check that each new page returns `200`:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://seanervinson.com/apps/<app-slug>/privacy.html
```

Report the live URLs under `https://seanervinson.com/apps/<app-slug>/`.
