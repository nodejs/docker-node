# Contributing to docker-node

Thank you for your contribution. Here are guidelines for contributing to the docker-node project.

<!-- prettier-ignore-start -->
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Governance and decision making](#governance-and-decision-making)
- [Discussion Areas](#discussion-areas)
- [Prerequisites](#prerequisites)
- [Pull requests](#pull-requests)
- [Linting](#linting)
- [Link checks](#link-checks)
- [Version Updates](#version-updates)
  - [Image Creation Automation](#image-creation-automation)
  - [Image Creation Manually](#image-creation-manually)
- [Releaser key updates](#releaser-key-updates)
- [Adding dependencies to the base images](#adding-dependencies-to-the-base-images)
- [Developer's Certificate of Origin 1.1](#developers-certificate-of-origin-11)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
<!-- prettier-ignore-end -->

## Code of Conduct

The Node.js [Code of Conduct](https://github.com/nodejs/admin/blob/HEAD/CODE_OF_CONDUCT.md) applies to this project.

## Governance and decision making

Project governance uses consensus seeking. See [GOVERNANCE.md](./GOVERNANCE.md) for
roles and the decision process.

For governance-sensitive or potentially contentious changes, open a PR (or issue)
with rationale and allow time for async feedback.

If a final decision cannot be reached via consensus seeking, escalation goes to
the Node.js TSC as final arbiter.

## Discussion Areas

<!-- markdown-link-check-disable -->

You can use Node.js channels (prefixed by `#nodejs-`) in the [OpenJSF Slack](https://slack-invite.openjsf.org/) workspace for discussions.
<!-- markdown-link-check-enable -->

- [#nodejs-distributions](https://openjs-foundation.slack.com/archives/C0ALS3UDE8G) covers discussions for this repo (`docker-node`).

- [#nodejs-release](https://openjs-foundation.slack.com/archives/C019MGJQ8RH) is linked to the [Node.js Release Working Group](https://github.com/nodejs/release#readme) responsible for the upstream releases of Node.js used by this repo.

## Prerequisites

To contribute to this repo, install:

- [git](https://git-scm.com/)
- [Docker](https://docs.docker.com/get-started/get-docker/)
- [Node.js](https://nodejs.org/en/download) LTS version as specified in [.nvmrc](./.nvmrc)
- [jq](https://jqlang.org/download/)

[fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) and [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) this repo, then install npm dependencies.
Replace `<my-github-username>` with the username of your fork in the instructions below:

```shell
git clone https://github.com/<my-github-username>/docker-node
cd docker-node
git remote add upstream https://github.com/nodejs/docker-node
git remote update
npm ci # install npm dependencies
```

## Pull requests

Contributions are handled through GitHub pull requests. Branch from the default branch `main` and create a new branch, for example:

```shell
git checkout main
git checkout -b my-branch
```

Make changes in your branch and then submit your contribution as a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) (PR), targeting the branch `main`.

## Linting

After making changes, execute the following to check for correct formatting.
This runs the linting scripts `format:toc:check` and `format:prettier:check`.

```shell
npm run lint
```

To fix any linting issues that are automatically fixable, execute:

```shell
npm run lint:fix
```

Alternatively use any of the following commands to call one of the underlying linting utilities:

| Command                           | Purpose                                 |
| --------------------------------- | --------------------------------------- |
| `npm run format:toc`              | Reformats any Table of Contents         |
| `npm run format:toc:check`        | Read-only Table of Contents check       |
| `npm run format:prettier`         | Reformats multiple types of source code |
| `npm run format:prettier:check`   | Read-only prettier check                |
| `npm run format:javascript`       | Reformats JavaScript source code        |
| `npm run format:javascript:check` | Read-only ESLint check                  |

## Link checks

Execute the following to check links in Markdown files:

```shell
npm run check:markdown-links
```

If you are running on Microsoft Windows, run the above command in a Git Bash terminal window.
[Git for Windows](https://gitforwindows.org/) includes Git Bash.

## Version Updates

New **Node.js** releases are released as soon as possible.

New **npm** releases are not tracked. We simply use the npm version bundled in the corresponding Node.js release.

**[Yarn v1 Classic](https://classic.yarnpkg.com/)** is no longer maintained upstream, and it is removed when constructing Dockerfiles
from templates starting with the Node 26 images.

**[Alpine Linux](https://alpinelinux.org/releases/)** latest two releases are used.
When Alpine Linux makes a new branch available, which is planned for May and November each year,
this branch is adopted as a new base image and it becomes the default
for each supported Node.js release line.
The lowest previously used Alpine Linux release is dropped for future image builds,
so that only the two latest releases are maintained.

**[Debian](https://www.debian.org/releases/)** provides a new stable release every two years:

> The Debian release life cycle encompasses five years: the first three years of full support
> followed by two years of Long Term Support (LTS).

If a [Debian LTS](https://wiki.debian.org/LTS) transition causes any architectures used in Docker builds to be dropped,
they are also dropped from future builds after waiting for the next Node.js release
following the Debian release transition into LTS support.
The wait is advised to prevent an architecture being prematurely removed due to the automatic rebuild process
in [docker-library/official-images](https://github.com/docker-library/official-images).

After the end of Debian LTS support, the corresponding Debian release is dropped for future image builds.

### Image Creation Automation

- Every 15 minutes, the [workflow](https://github.com/nodejs/docker-node/blob/main/.github/workflows/automatic-updates.yml) within the [nodejs/docker-node](https://github.com/nodejs/docker-node) repo [checks](https://github.com/nodejs/docker-node/blob/main/build-automation.mjs) for new versions of Node.js [published to the website's `index.json` file](https://nodejs.org/download/release/index.json).
  - If found, the [update script](https://github.com/nodejs/docker-node/blob/main/build-automation.mjs) runs
  - The workflow opens a pull request either automatically via [nodejs-github-bot](https://github.com/nodejs-github-bot) or in some cases manually, such as when there is a new major release.
- Another [workflow](https://github.com/nodejs/docker-node/blob/main/.github/workflows/official-pr.yml) detects the merger of these pull requests and opens a pull request to [docker-library/official-images](https://github.com/docker-library/official-images).
- The official images are built and published according to [docker's process](https://github.com/docker-library/faq#an-images-source-changed-in-git-now-what), resulting in the new images being available on [Docker Hub](https://hub.docker.com/_/node).

### Image Creation Manually

Image updates for existing Node.js release lines are created automatically as described above.
If there is a problem with the automated process, it may be necessary to create an update PR manually.
If you believe there is a need for a manual PR, and you are not a member of the
[Docker Maintainers](./README.md#docker-maintainers) or
[Collaborators](./README.md#collaborators) team of this repo,
please first open an issue to describe the update problem
and your suggestion to resolve it.

To set up a version update pull request, see the [Pull Requests](#pull-requests) section above and follow these instructions:

1. Create a `version-update` branch
1. Run `npm run build`. This script will automatically update the appropriate files with the latest versions.
1. Commit the modified files to the `version-update` branch and push the branch to your fork.
1. Create a pull request.

When a new Node.js release line is expected, additional preparation is necessary, including updates to the
[versions.json](./versions.json) file and creation of a major version directory, populated with generated files.
This task is undertaken by members of the repo team above.

## Releaser key updates

Releaser keys are stored in [`keys/node.keys`](https://github.com/nodejs/docker-node/blob/main/keys/node.keys).
These are used to verify the Node.js binaries.

A check to ensure that the [`keys/node.keys`](https://github.com/nodejs/docker-node/blob/main/keys/node.keys) file
is in sync with its source of truth
[`gpg-only-active-keys/pubring.kbx`](https://github.com/nodejs/release-keys/blob/main/gpg-only-active-keys/pubring.kbx)
is done once a week on Mondays at 12:00 UTC through the workflow
[Automatically update Node.js team release keys](https://github.com/nodejs/docker-node/actions/workflows/automatic-release-keys.yml).
If differences are found, a PR is created to update the file.
A repo maintainer can also manually trigger the workflow outside of this schedule.

Avoid creating a PR manually to update
[`keys/node.keys`](https://github.com/nodejs/docker-node/blob/main/keys/node.keys)
unless there are exceptional reasons to bypass the automated process.
CI checks that any changes are in sync with the keyring on https://github.com/nodejs/release-keys.

## Adding dependencies to the base images

NodeJS is a big ecosystem with a variety of different use cases. The docker images for node are designed to provide the minimum for running core node. Additional dependencies (including dependencies for npm or yarn such as git) will not be included in these base images and will need to be included in descendent image.

## Developer's Certificate of Origin 1.1

```text
By making a contribution to this project, I certify that:

- (a) The contribution was created in whole or in part by me and I
  have the right to submit it under the open source license
  indicated in the file; or

- (b) The contribution is based upon previous work that, to the best
  of my knowledge, is covered under an appropriate open source
  license and I have the right under that license to submit that
  work with modifications, whether created wholly or in part
  by me, under the same open source license (unless I am
  permitted to submit under a different license), as indicated
  in the file; or

- (c) The contribution was provided directly to me by some other
  person who certified (a), (b), or (c) and I have not modified
  it.

- (d) I understand and agree that this project and the contribution
  are public and that a record of the contribution (including all
  personal information I submit with it, including my sign-off) is
  maintained indefinitely and may be redistributed consistent with
  this project or the open source license(s) involved.
```
