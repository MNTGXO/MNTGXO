# Publishing the portfolio with GitHub Pages

The portfolio in `site/` is configured for the free user-site URL `https://mntgxo.github.io/`. It is a static site; there is no build step or paid domain requirement.

## One-time setup

1. Create a **public** GitHub repository named `mntgxo.github.io` under the `MNTGXO` account. This exact repository name is what gives a GitHub Pages user site the root URL `https://mntgxo.github.io/`.
2. Copy the `site/` directory and `.github/workflows/pages.yml` into that repository, keeping their paths unchanged.
3. In the new repository, open **Settings → Pages** and set the build/deployment source to **GitHub Actions**.
4. Push the files to the repository's `main` branch. The workflow will publish the contents of `site/`.

This checkout is the private `MNTGXO/Mntgxo-private` test repository, so the Pages workflow is deliberately guarded: it will skip deployment here and only run in `MNTGXO/mntgxo.github.io`. That prevents a broken or unintended deployment from the test repo.

## Search metadata

The visible page stays focused on Musammil and his work. The page title, description, canonical URL, sitemap, and Person JSON-LD provide machine-readable context; the JSON-LD stores the supplied alternate names without displaying an alias list in the design. These signals help crawlers understand the page but do not guarantee a particular search ranking.

If the site is later published at a different URL, update the canonical URL and the URL in `site/sitemap.xml`, `site/robots.txt`, and the JSON-LD in `site/index.html` together.
