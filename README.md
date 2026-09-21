# apps

Landing pages, privacy policies and terms of service for my applications.

A plain static site — no build step, no dependencies. Push to `main` and GitHub
Pages publishes it at <https://seanervinson.github.io/apps/>.

## Structure

One folder per project, named after the app slug (lowercase, hyphenated):

```
/
├── index.html          directory of all projects
├── style.css           the only stylesheet, shared by every page
├── .nojekyll           stops Pages running Jekyll over the repo
├── templates/          placeholder copies to start a new project from
│   ├── landing.html
│   ├── privacy.html
│   └── terms.html
└── <app-slug>/
    ├── index.html      landing page
    ├── privacy.html
    └── terms.html
```

A project does not need all three pages. Divy currently has only a privacy
policy; `index.html` links whichever pages exist.

Every page is self-contained HTML that links `../style.css`. There is no layout
engine and no partials, so each page repeats the boilerplate. Keep project
folders exactly one level deep or the relative links break.

## Adding a project

Run the `add-project` skill, or do it by hand:

1. `mkdir <app-slug>` and copy in whichever templates you need.
2. Replace every `[PLACEHOLDER]`.
3. Remove the instruction comment at the top of each copied template.
4. Add an entry to the `<ul class="app-list">` in `index.html`.
5. Commit and push.

### Placeholders

| Placeholder | Default |
| --- | --- |
| `[APP_NAME]` | — |
| `[APP_TAGLINE]` | — |
| `[APP_DESCRIPTION]` | — |
| `[FEATURE_ONE]`, `[FEATURE_TWO]`, `[FEATURE_THREE]` | — |
| `[BUSINESS_NAME]` | Sean Ervinson |
| `[BUSINESS_EMAIL]` | iou.asean.dev@gmail.com |
| `[BUSINESS_ADDRESS]` | Melbourne, Victoria, Australia |
| `[GOVERNING_STATE]` | Victoria |
| `[MINIMUM_AGE]` | 16 |
| `[DATA_COLLECTION_METHODS]` | — |
| `[LAST_UPDATED]` | today's date, e.g. `21 September 2026` |

## Writing a privacy policy

The templates cover general obligations under the Australian Privacy
Principles. They do not describe any particular app, and publishing one
unmodified would describe an app that does not exist.

Before publishing, read the app's database schema and its dependency list, then
write down what it actually collects, who it is actually disclosed to, and how
long it is actually kept. `okitrack/privacy.html` is the worked example: every
claim in it is traceable to a column in the schema or a package in the lockfile.

The templates are Australia-only. If an app is likely to have EU or UK users,
they need a GDPR section — lawful bases, data subject rights, and international
transfers — which is not yet written.

## Checking changes locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/> and walk the links. Unstyled text means a
broken `../style.css` path.

To find links pointing at files that do not exist:

```bash
grep -rhoP '(?<=href=")[^"#][^"]*' --include=*.html . --exclude-dir=templates \
  | grep -v '^\(https\?:\|mailto:\)' | sort -u
```
