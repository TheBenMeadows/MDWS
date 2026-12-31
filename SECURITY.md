# Security policy

## Reporting a vulnerability

Report security problems privately through GitHub private vulnerability reporting: open the repository's Security tab and choose "Report a vulnerability". Please do not open a public issue for a security problem.

This repository is the static site served at mdws.me and at the GitHub Pages copy. Reports about either are in scope.

## Checks that run

- OpenSSF Scorecard (`.github/workflows/scorecard.yml`) runs weekly and on every push to `main`, and uploads its results to code scanning.
- CodeQL code scanning runs from the repository's default setup.
- Dependabot (`.github/dependabot.yml`) checks the pinned GitHub Actions weekly.
- GitHub secret scanning and push protection are on.

## Known, accepted risks

None at present. The site has no package dependencies.
