# Publishing the portfolio with GitHub Pages

The portfolio in `site/` is configured for the free project-site URL `https://mntgxo.github.io/MNTGXO/`, using the existing public `MNTGXO/MNTGXO` repository. It is static HTML and CSS; there is no build step or paid domain requirement.

## Publish from the existing repository

1. Copy the contents of `site/` and `.github/workflows/pages.yml` into the root of the public `MNTGXO/MNTGXO` repository, keeping the `site/` folder and workflow path unchanged.
2. In **Settings → Pages**, set the build/deployment source to **GitHub Actions**. The repository is already configured for Actions-based Pages deployment.
3. Push the files to the repository's `main` branch. The custom workflow uploads `site/` and deploys it to `https://mntgxo.github.io/MNTGXO/`.

The workflow's repository guard must match the actual owner/repository identifier: `MNTGXO/MNTGXO`. This checkout is the private `MNTGXO/Mntgxo-private` test repository, so the deployment job intentionally skips here.

## Search metadata

The visible page stays focused on Musammil and his work. The page title, description, canonical URL, sitemap, and Person JSON-LD provide machine-readable context; the JSON-LD stores the supplied alternate names without displaying an alias list in the design. These signals help crawlers understand the page but do not guarantee a particular search ranking.

If the site is later moved to a different Pages URL, update the canonical URL, Open Graph URL, JSON-LD URLs, and sitemap location in `site/index.html`, `site/sitemap.xml`, and `site/robots.txt` together.
