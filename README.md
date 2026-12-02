# hedidatastrategy.fr - Hedi Souki's portfolio

Personal portfolio, published with GitHub Pages at https://hedidatastrategy.fr
(the domain is set in `CNAME`). It is a plain static site: HTML, one CSS file
and one small JavaScript file. There is no build step and nothing to install.

## How to change something

1. Edit the HTML file for the page (see the map below).
2. Open `index.html` in a browser to check it, or use the Live Server
   extension in VS Code.
3. Commit on a branch and open a pull request. When it is merged into `main`,
   GitHub Pages republishes the site within a minute or two.

## Where things are

| Path | What it is |
| --- | --- |
| `index.html` | Home page. It repeats short versions of Experience, Projects, Activities, Academics, Testimonials and Contact. |
| `about/` | Personal profile and languages. |
| `experience/` | Full work history and skills. |
| `projects/` | Case studies. |
| `activities/`, `academics/` | Activities, and education. |
| `blog/` | Three articles, one folder each. |
| `testimonial/` | The testimonials page that the navigation links to. |
| `testimonials/` | One page per testimonial (`testimonials/<name>/`). |
| `contact/` | Email, LinkedIn and GitHub links. |
| `404.html` | Page shown for unknown addresses. |
| `assets/css/style.css` | All styles. Colours and fonts are variables at the top of the file. |
| `assets/js/main.js` | Footer year, "See more" sections and the testimonial carousel. |
| `assets/images/` | All images and logos. |
| `CNAME` | The custom domain. Do not delete it, or the domain stops working. |

## Things to know

- **Content is repeated.** Experience, education, the travel count and the
  contact line appear on `index.html` and on their own page. When a fact
  changes (a job, a date, a number), search the whole repo for the old text
  and update every copy.
- **The CV is the source of truth** for roles, dates, languages and skills.
- **Page layout is copied between pages.** The navigation and footer are
  pasted into every HTML file, so a menu change means editing each file.
- **Unused images.** Nine logo files with long names (for example
  `Redesign group - Square logo - ...jpg`) are not used by any page. The site
  uses the shorter names such as `redesign-group-logo.jpg`.

## Licence and AI disclosure

The code is under the MIT licence (see `LICENCE`).

AI helped rebuild this site's structure and code from the original WordPress
theme and the live site's content. All text, project descriptions and personal
details come from Hedi Souki's own site and were not invented.
