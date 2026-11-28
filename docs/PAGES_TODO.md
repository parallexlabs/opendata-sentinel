# GitHub Pages

GitHub Pages serves the root of `gh-pages` at <https://parallexlabs.github.io/opendata-sentinel/>. The last publish was commit `6a2e610` on 2026-10-15.

Once the changes reach `main` on GitHub, run these commands from the repository. Set `pages` to an unused path. This stages the contents of `docs/` at the site root, including deletions, and keeps the published `.nojekyll` and `media/demo.mp4`.

```sh
git fetch origin
pages=../opendata-sentinel-pages
git worktree add --detach "$pages" origin/gh-pages
git -C "$pages" read-tree --reset -u origin/main:docs
git -C "$pages" restore --source=HEAD --staged --worktree -- .nojekyll media/demo.mp4
git -C "$pages" diff --cached
```

Review the staged changes. If there are changes to publish, commit and push them.

```sh
git -C "$pages" commit -m "Publish OpenData Sentinel docs"
git -C "$pages" push origin HEAD:refs/heads/gh-pages
```

After GitHub Pages finishes deploying, open the live demo and check the report and case study links.
