# matthewhester.com

Source for [matthewhester.com](https://matthewhester.com) — the public
Quarto hub for Matt Hester's teaching and research, and the umbrella that
assembles the sibling course-material sites under the same domain.

The site is **live** at [matthewhester.com](https://matthewhester.com),
served from GitHub Pages over HTTPS with the custom domain set via `CNAME`.

## Stack

- [Quarto](https://quarto.org) for content and rendering
- Plain CSS in `styles.css` (no JS framework, no SCSS pipeline)
- GitHub Pages for hosting, with the custom domain set via `CNAME`
- GitHub Actions workflow at `.github/workflows/publish.yml`,
  `workflow_dispatch` (manual) only — see "Deployment" below

## Local development

Render the hub:

```bash
quarto render
```

Or run a live preview server:

```bash
quarto preview
```

The rendered hub is written to `_site/` (gitignored). A local hub render
covers only the hub pages; the course sites live in their own repos and are
combined at deploy time (see "Combined course-site deployment").

## Layout

```
.
├── _quarto.yml              # site config, navbar, favicon, OG defaults
├── index.qmd                # homepage: name, portrait, section links, featured courses
├── about.qmd
├── teaching.qmd             # teaching overview: current courses, approach, MAC
├── courses.qmd              # the Course Library (renders courses.yml)
├── courses.yml              # the course registry: every public course record
├── _listings/               # the Library's listing template
├── reference-courses/       # vendored Quarto sources for synthetic STEM reference sites
├── research.qmd             # research strands + preprint + governed courseware
├── cv.qmd
├── contact.qmd
├── 404.qmd                  # served for any missing address on the domain
├── projects.qmd             # redirect stub → research.html
├── teaching-graduate.qmd    # redirect stub → the Library's graduate records
├── styles.css               # the look: white page, stone greys, one iron accent
├── assets/                  # images (raw/ is gitignored)
├── tools/                   # registry validator and Pillow image helpers
├── CNAME                    # custom domain for GitHub Pages
├── _site_planning/          # local-only planning notes (not rendered)
└── .github/workflows/
    └── publish.yml          # workflow_dispatch only (manual deploy)
```

## Course sites

The hub links to and, at deploy time, assembles three full-semester public
course sites under this domain:

| Path | Source | Kind |
|---|---|---|
| `/intro-stats/`       | `matthewahester/intro-stats` (external repo) | Live Spring 2027 course (`MATH 21003`) |
| `/intro-physics/`     | `reference-courses/intro-physics/` (in this repo) | Full 15-week synthetic reference (`SYN-PHYS-1410`) |
| `/general-chemistry/` | `reference-courses/general-chemistry/` (in this repo) | Full 15-week synthetic reference (`SYN-CHEM-1402`) |

`courses.yml` records what each one is and what state its public materials
are in, and the Course Library renders it. The external `intro-stats` repo
has no Pages workflow of its own; the hub workflow checks it out, renders
the hub, `intro-stats`, and the two vendored reference courses under
`reference-courses/`, and assembles them into a single Pages artifact.

## Deployment

**Nothing in this repo deploys automatically.** The workflow is
`on: workflow_dispatch` only — it runs when manually triggered from the
GitHub Actions UI (or via
`gh workflow run publish.yml --repo matthewahester/matthewhester-site --ref main`).

A single workflow run:

1. checks out the hub and `matthewahester/intro-stats`;
2. sets up Quarto (and R/Python only if a rendered repo ships executable
   chunks);
3. validates the course registry with `tools/validate_courses.py` and stops
   if it fails;
4. renders the hub, checks that neither `course-*` nor `reference-courses`
   reached the hub's own output, then renders `intro-stats`,
   `reference-courses/intro-physics`, and `reference-courses/general-chemistry`;
5. copies each course `_site/.` into `_site/intro-stats/`,
   `_site/intro-physics/`, and `_site/general-chemistry/`;
6. ensures the root `CNAME` and drops any nested ones;
7. uploads one combined Pages artifact and deploys it.

### Combined course-site deployment

The hub and the course sites are combined into a **single** Pages
artifact by the steps above: the hub renders to `_site/`, and each course
site's `_site/` output is copied into a matching `_site/<course>/`
subdirectory before the artifact is uploaded. This is why a course site
appears at `matthewhester.com/<course>/` even though it has no workflow of
its own.

### Notes

- DNS for `matthewhester.com` points at GitHub Pages; the cutover from the
  earlier landing page is complete and the apex serves this site.
- Switching the workflow to deploy on push to `main` is a possible future
  change. Until the workflow itself says otherwise, deploys stay manual.
- The workflow installs the newest Quarto release with no version pin, so a
  deploy can change the generator version with no change in any repo.
- After any deploy, confirm the Pages run is green and spot-check the live
  hub and a course path before relying on it.
