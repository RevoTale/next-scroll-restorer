# Releasing next-scroll-restorer

Add a changeset for a user-facing change. After the [Test workflow](../.github/workflows/test.yml) passes for a push to `main`, [Release](../.github/workflows/release.yml) checks that commit.

- Pending changesets create or update a version PR. If GitHub asks, approve the CI run on the version PR. Review the version and changelog, then merge once the checks pass.
- An unpublished version gets packed on a read-only runner. Only the job that publishes this archive requests approval.
- If there is nothing to release, the workflow stops without requesting approval.

Use `pnpm changeset:version` to run the version step locally. It calls the installed `biome` executable to format the generated changelog. Changesets 3.2.0 tries to run the package name `@biomejs/biome` with pnpm, so automatic formatter detection is disabled in [config.json](./config.json). CI still checks formatting.

## Approve a release

In [Actions → Release](https://github.com/RevoTale/next-scroll-restorer/actions/workflows/release.yml), open the run for the tested commit. Check the version in `publish-plan.json` and the archive in the `changeset-pack-*` artifact. Choose **Review deployments**, select **npm** and approve the deployment to publish. If `main` has advanced, use the run for the new commit.

After approval, Changesets publishes the packed archive with provenance and creates the Git tag and GitHub release. Verify the version on [npm](https://www.npmjs.com/package/next-scroll-restorer) and the [GitHub release](https://github.com/RevoTale/next-scroll-restorer/releases). If a run fails, check both before retrying. A version already published to npm cannot be overwritten.

## Publishing access

- The GitHub environment `npm` allows only the branch `main`, requires approval from `@l-you` and disables administrator bypass. The reviewer can approve a run they triggered.
- The npm trusted publisher matches `RevoTale/next-scroll-restorer`, workflow `release.yml`, environment `npm`. Allow direct publishing and leave separate dist-tag management disabled. Keep these values in sync if the workflow or environment is renamed.
- Only the publish job requests an OIDC token. No long-lived npm token is needed.
