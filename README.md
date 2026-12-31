# TTD Club

Website source for **ttd.dev**, using the [Minima](https://github.com/jekyll/minima/tree/v2.5.1) Jekyll theme (v2.5.1, MIT license). Minima page layouts and typography are retained; the footer is simplified to a short description and GitHub link. `assets/main.scss` sets a dark palette as the default; it does not follow the operating system light/dark setting.

## Local preview

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1 --port 4173
```

Open http://127.0.0.1:4173.

## Editing

- `index.md`: introduction and links
- `work.md`: Projects & Research
- `talks.md`: Talks & Publications
- `people.md`: people (member names, short bios, and profile links)
- `_config.yml`: title, navigation, theme, and domain

The source contains no tracking scripts or third-party fonts.

## Hosting

Repository: https://github.com/TTD-Club/ttd-club.github.io

Site: https://ttd-club.github.io/

Pushes to `main` build with Jekyll and deploy through GitHub Actions to GitHub Pages.

The intended future domain is `ttd.dev`. No custom domain or DNS configuration is applied yet. To move to that domain later, update `url` in `_config.yml`, configure the Pages custom domain, and set the required DNS records.
