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

Site: https://ttd.dev/

Pushes to `main` build with Jekyll and deploy through GitHub Actions to GitHub Pages.

The custom domain is `ttd.dev`. Namecheap uses an apex ALIAS record and a `www` CNAME, both targeting `ttd-club.github.io`. GitHub Pages manages the HTTPS certificate.
