# Contributing

Thanks for your interest! Fixes, improvements and new pages are welcome.

## Suggest a change

1. For anything bigger than a small fix, open an issue first, so we can agree on the idea before you put work into it.
2. Fork the repository and make your change on a new branch.
3. Open `index.html` in a browser and check the result on a narrow and a wide window, in light and dark mode.
4. Open a pull request. Say what changes and why, and add a screenshot if the look changes.

Keep each pull request to one topic. A merged change goes live on the website within a few minutes.

## Guidelines

- Use only static files: HTML, CSS and JavaScript, with no build step.
- Give each page its own folder in kebab-case with an `index.html`, and link it from the start page.
- Use relative links (`my-page/`, not `/my-page/`), because the site is served under `/web/`.
- Write code that is easy to read: clear names, small functions, and comments that say why, not what.
- Keep calculations separate from the code that changes the page, and add tests for them.
- Do not add trackers, ads or scripts loaded from other sites.
- Do not include secrets or personal information. The repository and its history are public.

## License

By contributing, you agree that your work is published under the [MIT License](LICENSE). Only submit work that you have the right to share, including images and fonts.
