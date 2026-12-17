# pipehat.org

The website of [pipehat](https://github.com/pipehat-org/pipehat): healthcare interop in one Rust binary.

It is one static page with no build step and no JavaScript. GitHub Pages serves `main` at
https://pipehat.org.

## Files

| File | What it is |
|---|---|
| `index.html` | The site: a hero with a demo and the build steps, then nine numbered sections (Types, Bridges, Speed, Repairs, Parts, Twin, Proof, Boundary, Start) |
| `index.md` | The same page as Markdown, for agents and readers without a browser |
| `llms.txt` | An index of the site and the docs for language models |
| `404.html` | Not found |
| `assets/site.css` | The styles |
| `assets/fonts/` | Martian Mono, self-hosted (SIL Open Font License, `OFL.txt`) |
| `assets/favicon.svg` | The icon |
| `assets/og.png` | The social preview image, 1200 x 630 |

## Change it

Edit `index.html`, then look at it in a browser:

```sh
python3 -m http.server 8000    # http://localhost:8000
```

Links start with `/`, so open the site through a server, not as a file. `404.html` repeats the
header and the footer. If you change them in one file, change them in the other. If you change
what `index.html` says, change `index.md` to match.

## Rules

- The 0.x responsibilities stay on the page.
- All example messages are synthetic. Never put patient data here.
- No tracking scripts, and nothing loaded from another site: the font is served from `assets/`.
- No JavaScript. That is why the commands have no copy buttons.

## License

The site is MIT or Apache-2.0, at your option, like pipehat. The Martian Mono font in
`assets/fonts/` is under the SIL Open Font License 1.1.
