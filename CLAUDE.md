# web

Public repository: everything here, including the Git history, can be read by anyone.

- Never commit secrets, email addresses or other private information.
- Static files only: HTML, CSS and JavaScript. There is no server code.
- One folder per page in kebab-case, with its own `index.html`. Link it from the start page.
- Use relative links (`my-page/`, not `/my-page/`), because the site is served under `/web/`.
- Pages must work on a phone and in light and dark mode.
- A push to `main` publishes the site. Look at a page in a browser before pushing.
- Write code that is easy to read and change. Keep logic in functions that do not touch the page, and write their tests first.
