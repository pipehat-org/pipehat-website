# pipehat.org

The website of [pipehat](https://github.com/pipehat-org/pipehat): healthcare interop in one Rust binary.

It is one static page with no build step and no JavaScript. GitHub Pages serves `main` at
https://pipehat.org.

## Files

| File | What it is |
|---|---|
| `index.html` | The site: the standards pipehat types, the bridges, the parts, the hospital twin, questions, and what you are responsible for at 0.x |
| `404.html` | Not found |
| `assets/site.css` | The styles |
| `assets/favicon.svg` | The icon |

## Change it

Edit `index.html`, then look at it in a browser:

```sh
python3 -m http.server 8000    # http://localhost:8000
```

Links start with `/`, so open the site through a server, not as a file. `404.html` repeats the
navigation and the footer. If you change them in one file, change them in the other.

## Rules

- The 0.x responsibilities stay on the page.
- All example messages are synthetic. Never put patient data here.
- No tracking scripts.
