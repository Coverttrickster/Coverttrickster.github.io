# Christian Short: Portfolio

Source for my personal portfolio site, which will be live at https://coverttrickster.github.io/.

I'm a software engineer and UC Merced CSE graduate with 8+ years building solar monitoring SaaS tools (APIs, monitoring, analytical reports, sales tools) using Python, JavaScript, HTML, CSS, PostgreSQL, AWS, etc.

## Site layout plan

The plan is a single page with anchored sections, mobile-first, and fast to load.

1. **Header**: name, one-line title (e.g. "Software Engineer, Solar and Energy Data"), nav links to the sections below.
2. **Hero / About**: two or three sentences on who I am and what I build, plus buttons for Resume (PDF), GitHub, LinkedIn, and Email.
3. **Featured projects**: three or four cards, each with:
   - Screenshot or short GIF
   - One-line problem statement
   - Tech stack tags
   - "Live demo" and "Source" buttons
   - A short "How I built it" note: key decisions and tradeoffs
4. **Experience**: short timeline of roles with one or two impact bullets each.
5. **Skills**: grouped tags (Languages, Cloud, Frontend, Data).
6. **Contact / Footer**: email, GitHub, LinkedIn, and a last-updated date.

### Projects to feature

- [solar-battery-sim](https://github.com/Coverttrickster/solar-battery-sim): solar plus battery savings simulator, with demo at https://coverttrickster.github.io/solar-battery-sim/
- [energy-usage-report](https://github.com/Coverttrickster/energy-usage-report): usage spike detection, solar detection, likely causes, and a habit simulator
- (one or two more)

## Build checklist

### Setup
- [ ] Pick the stack (plain HTML + Tailwind via CDN is enough; a static site generator is optional)
- [ ] Add `index.html` at the repo root (or a `docs/` folder or Actions build)
- [ ] Settings, then Pages: deploy from the `master` branch (or GitHub Actions)
- [ ] Confirm https://coverttrickster.github.io/ loads

### Content
- [ ] Write the about blurb
- [ ] Export the resume to PDF and link it
- [ ] Take a screenshot or GIF of each project demo
- [ ] Write a problem statement, tech tags, and a "How I built it" note for each project
- [ ] Add experience and skills sections

### Polish
- [ ] Check on a phone (about 390px wide)
- [ ] Lighthouse score check (performance, accessibility, SEO)
- [ ] Page title, meta description, and Open Graph image for nice link previews
- [ ] Favicon
- [ ] Make sure every link works

### Share it
- [ ] Add the URL to the resume header
- [ ] Add it to LinkedIn Featured and contact info
- [ ] Add it to the GitHub profile bio, and pin the featured repos
- [ ] Give each project repo a README with a demo link and screenshot
- [ ] Use it in the Website or Portfolio field on applications

## License

[MIT](LICENSE)
