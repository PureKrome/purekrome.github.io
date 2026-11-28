# Project rules

## npm package updates

- When updating npm packages, only use versions that were published at least 7 days ago. Do not adopt a version newer than that, even if it is the latest release.
- When checking or updating npm packages, also check every entry in `overrides` in `package.json`. For each one, confirm it is still needed, for example by removing it in a scratch copy and running `npm audit` and `npm ls`. Keep it if removing it brings back a vulnerability or changes the resolved version. Remove it only when the packages it targeted have been updated and it no longer changes anything.
