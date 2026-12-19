# roni-saiba.github.io

Personal research website of Roni Saiba, served by GitHub Pages at https://roni-saiba.github.io.

Plain HTML and CSS. No build step.

- Pages: `index.html` (home, about, news), `research.html` (interests, projects, software),
  `experience.html` (experience, education), `publications.html` (papers, posters), `404.html`.
- The header and footer are copied in each page. Change them in every file.
- After a change to `style.css` or `theme.js`, increase the `?v=` number in their links
  in every page, so that browsers load the new file.
- Fonts: Source Serif 4, SIL Open Font License (`fonts/OFL-LICENSE.txt`).
- To add a CV, put `cv.pdf` in the root and replace the CV comment in each header with
  `<a class="cv-button" href="cv.pdf">CV</a>`.
