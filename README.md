# Christian Short: Portfolio

Source for my personal portfolio site, live at https://coverttrickster.github.io/.

I'm a software engineer and UC Merced CSE graduate with 8+ years building solar monitoring SaaS tools (APIs, monitoring, analytical reports, sales tools) using Python, JavaScript, HTML, CSS, PostgreSQL, AWS, etc.

## What's on the site

A single page with these sections:

- **About**: a short intro and links to my resume, GitHub, email, and itch.io
- **Featured projects**: project cards with a preview, a short description, tech tags, and demo and source links
- **Experience**: my work history, other experience, and education
- **Skills**: grouped by languages, frontend, backend and data, and cloud and DevOps
- **Contact**: email and links

### Featured projects

- [solar-battery-sim](https://github.com/Coverttrickster/solar-battery-sim) (Solar Sizing Lab): sizes a solar array and home battery against a year of utility use and compares the bill before and after. [Live demo](https://coverttrickster.github.io/solar-battery-sim/)
- [energy-usage-report](https://github.com/Coverttrickster/energy-usage-report): a utility analytics report that loads a year of hourly utility intervals and charts every hour, with a summary of the loaded file. [Live demo](https://coverttrickster.github.io/energy-usage-report/)

## How it's built

A single static `index.html` with inline CSS and an inline SVG favicon, no build step. GitHub Pages publishes it from the `master` branch.

## License

[MIT](LICENSE)
