# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[SemVer](https://semver.org) and match `metadata.version` in the skill.

## [Unreleased]

## [0.2.0] - 2026-12-23

### Added
- The skill covers the size and spacing tokens that replace common CSS hacks:
  `headingFontSizes`, `metricValueFontSize`, `paddingTop` and `paddingBottom`.
- Where the shared setup belongs in an app that uses `st.navigation`.
- How to find out which theme options the installed Streamlit knows.

### Changed
- App and skill were checked with Streamlit 1.69 (was 1.56). Every theme token is still valid.
- CSS is loaded with `st.html(Path(...))`, which adds the `<style>` tags itself.
- README rewritten.

### Fixed
- The template failed WCAG AA (4.5:1): white labels on primary buttons and links on the page
  had a contrast of 2.4:1, primary buttons in dark mode 1.9:1, the green button 4.3:1. If you
  copied the template, change `primaryColor` in both modes, `linkColor`, `greenColor` and
  `.st-key-success`.
- The tip to lighten `primaryColor` for dark mode was wrong: the button label stays white.
- The smoke tests run on current Streamlit, which resolves relative `AppTest` paths against
  the test file.
- `npx skills add` offered a second, third-party skill that was only used for development.
  That skill and 40 browser log files are no longer part of the repository.

## [0.1.0] - 2026-05-17

- First version of the skill and the sample app.
