# Maintainer Guide

## How the listing works

`source.json` lists GitHub repos in `githubRepos`. The `build-listing.yml` workflow uses `vrchat-community/package-list-action` to scan each repo's GitHub releases for zip assets containing a `package.json`, then builds a VPM-compatible listing JSON and deploys it to GitHub Pages.

## Adding a new package

1. In the package's repo, add a `package.json` at the repo root with VPM fields (`name`, `displayName`, `version`, `author`, `vpmDependencies`, etc.)
2. Add a release workflow that zips the package contents (with `package.json` at the zip root) and creates a GitHub release with the zip attached
3. In this repo, add the GitHub repo to `source.json`:
   ```json
   "githubRepos": [
     "gummidot/VRCWorldDrop",
     "gummidot/NewPackageRepo"
   ]
   ```
4. Push to `main` (or trigger the workflow manually)

## Triggering a listing rebuild

The listing rebuilds when:
- `source.json` is pushed to `main`
- Manually via Actions > "Build Repo Listing" > Run workflow
- Via `repository_dispatch` event with type `build-listing`

After a source package publishes a new release, the listing needs to rebuild to pick it up. You can trigger manually, or add a step to the source package's release workflow:
```yaml
- name: Trigger listing rebuild
  uses: peter-evans/repository-dispatch@v3
  with:
    token: ${{ secrets.LISTING_PAT }}
    repository: gummidot/vpm-listing
    event-type: build-listing
```
(Requires a PAT with `repo` scope stored as `LISTING_PAT` secret in the source repo.)

## Initial setup (one-time)

1. Create the GitHub repo `gummidot/vpm-listing`
2. Go to Settings > Pages > Build and deployment > Source > select "GitHub Actions"
3. Push this repo to `main`
