# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Bug Fixes

- Add text to SECURITY.md file, that was missing

### Documentation

- Add security policy

### Commit Statistics

- 2 commit(s) contributed to the release.
- 0 day(s) passed between the first and last commit.
- 2 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.
- 20 day(s) passed between releases.

## 1.4.2 - 2026-11-21

### Bug Fixes

- Take care of people who prefer reduced motion
- Make sure currentLanguage matches in both HTML and JS

### Features

- Greatly improve accessibility and mobile responsiveness

### Commit Statistics

- 3 commit(s) contributed to the release.
- 0 day(s) passed between the first and last commit.
- 3 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.

## 1.4.1 - 2026-11-21

### Bug Fixes

- Improve mobile responsiveness

### Commit Statistics

- 1 commit(s) contributed to the release.
- 0 day(s) passed between the first and last commit.
- 1 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.

## 1.4.0 - 2026-11-21

### Bug Fixes

- Remove the file changes section from release body
- Display document.title at all times
- Forgot to add betterlytics.io script to 404.html
- Fix language-switcher labels to match rest of pages
- Make error messages more polite

### Documentation

- Work trough README to be up to date with V1.3.0
- Add CONTRIBUTING.md with instructions on project
- Change mistake in git branches and setup sections
- Add feature request template and config for issues
- Clean up and clear mistakes in README

### Features

- Add health.js for a JSON response at /health
- Add system status page adhere to it in script.js error handling
- Lots of updated and new plates!
- Remember chosen language in localStorage

### Miscellaneous Tasks

- Add forgotten readme update to cloudflare-hosting
- Add analytics with betterlytics.io
- Remove scripts only needed for development
- Forced deploy for cf after branch change
- Update status.html with meta and link tags as other HTML files
- Move convertToJson.py to main as dev will be deleted
- Update status page with redirect message
- Add CWV to analytics tool
- Change statuspage-hoster to betterlytics

### Other (unconventional)

- Delete .release-it.json as another alternative already exists in the codebase
- Migrate Node server to Cloudflare Pages functions

### Styling

- Use flags instead of language names in switcher

### Commit Statistics

- 26 commit(s) contributed to the release.
- 285 day(s) passed between the first and last commit.
- 25 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.
- 289 day(s) passed between releases.

## 1.3.0 - 2026-02-05

### Bug Fixes

- Make title always display 'CBP'

### Documentation

- Add .release-it.json to structure and complete release-it
- Use git-cliff instead of .chglog for changelog management for better flexibility and customization.
- Make README.md more readable and modern and update old info
- Move `index.html` into the public folder in file tree in README

### Features

- Add i18n on the 404 page and better project structure
- Run findCity on an `Enter` keydown for better UX
- Add favicons for all browsers

### Miscellaneous Tasks

- Add CLI script to convert license plate text file to JSON
- Make Cliff skip updating changelog
- Add colours for debugging in Node.js
- Make OpenSSL cert generation non-interactive
- Add a finishing echo for better UX
- Update commit_parsers in cliff.toml to make sure [SKIP CI] isn't getting in changelog

### Refactor

- Rename project to CityByPlate
- Add all needed data to site.webmanifest

### Styling

- Add shell script for SSL cert

### Commit Statistics

- 17 commit(s) contributed to the release.
- 62 day(s) passed between the first and last commit.
- 17 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.
- 62 day(s) passed between releases.

## 1.2.0 - 2025-12-05

### Bug Fixes

- Forgot to commit Script.js for name update for JSON file
- Fixed config.yml to display CHANGELOG.md title maps right [changelog update]
- Fix automatic release workflow to include changes from CHANGELOG.md [changelog update]
- Fixed badge's in release notes displaying weird [changelog update]
- Fixed CHANGELOG.md mistakes
- Change the way result messages are displayed

### Documentation

- Checkbox for future updates in README.md
- Fixed spacing mistake in README.md with <br/>
- Made details in the Author section in README.md bold and updated language
- Added german as language in the 'Author' section in README.md
- Made README.md up-to-date with the latest changes in the repo
- Made CHANGELOG.md with a CHANGELOG.tpl.md template
- Added that i made the CHANGELOG.md file [changelog update]
- Updated README.md to include changes

### Features

- Language switcher added; Danish, English, German
- Added HTTPS server setup and update documentation
- Added a dropdown  for language change and set english as standard language
- Add custom 404 page with styled back-home button and hover animation

### Miscellaneous Tasks

- Cleanup after "test: CHANGELOG.md automation test [changelog update]"

### Other (unconventional)

- Added automatic release workflow [changelog update]
- Added a shell script that generates the release-notes body and changed release.yml to match [changelog update]
- Refactor into folder - pull request #1 from Schousboe/folder-cleanup

### Refactor

- Changed nummerplader.json -> numberplates.json for clarity and updated references in codebase
- Deleted nummerplader.json for the numberplates.json
- Move static files to /public and improve 404 handling

### Testing

- CHANGELOG.md automation test [changelog update]
- Testing release automation [changelog update]

### Commit Statistics

- 27 commit(s) contributed to the release.
- 53 day(s) passed between the first and last commit.
- 26 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.
- 60 day(s) passed between releases.

## 1.0.1 - 2025-10-06

### Other (unconventional)

- Update README.md
- Create LICENSE
- Update README.md
- .replit removed
- Update README.md
- Update README.md
- Update README.md
- Update README.md
- Update README.md
- Update README.md

### Commit Statistics

- 10 commit(s) contributed to the release.
- 1 day(s) passed between the first and last commit.
- 0 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.
- 1 day(s) passed between releases.

## 1 - 2025-10-05

### Other (unconventional)

- Initial commit
- Add files

### Commit Statistics

- 2 commit(s) contributed to the release.
- 92 day(s) passed between the first and last commit.
- 0 commit(s) parsed as conventional.
- 0 linked issue(s) detected in commits.

<!-- generated by git-cliff -->
