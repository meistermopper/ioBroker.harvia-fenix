# Older changes
## 1.1.0 (2026-09-17)
* (meistermopper) Add Events & Safety Hub with dedicated events channel and states
* (meistermopper) Add safety trip detection, alarm indicators, and sliding history
* (meistermopper) Fix activeProfile endpoint to use PATCH /devices/profile per API spec
* (meistermopper) Document profiles and activeProfile switching behavior in README

## 1.0.0 (2026-09-17)
* (meistermopper) Add AWS AppSync WebSocket real-time push client
* (meistermopper) Add token refresh via /auth/refresh using refreshToken

## 0.6.0 (2026-09-16)
* (meistermopper) Add readyAt, readyAtMessage, timeToTargetFormatted states
* (meistermopper) Implement Harvia native 13-interval heating curve calculation
* (meistermopper) Add profiles, activeProfile, and standby time prognosis
* (meistermopper) Increase adapter logo display size in README files to 200px
* (meistermopper) Add breaking change callouts and older tag support to release notes
* (meistermopper) Add automated release notes generator for GitHub releases
* (meistermopper) Add check:repo script and integrate repochecker into test:local
* (meistermopper) Restore email in license copyright lines (S4050, S4051)
* (meistermopper) Fix license section in README to satisfy repo-checker rule W6034

## 0.5.1 (2026-09-12)
* (meistermopper) Replace adapter logo with custom MyFenix homage logo
* (meistermopper) Update @iobroker/adapter-core to 3.4.3 and @iobroker/testing to 6.2.1
* (meistermopper) Fix Mocha 12 instantiation in unit test runner on Node 22

## 0.5.0 (2026-09-09)
* (meistermopper) Add bidirectional heating anomaly detection (too slow / fast)
* (meistermopper) Update @alcalzone/release-script-plugin-license to 5.2.2
* (meistermopper) Add Node.js 26 to test matrix

## 0.4.0 (2026-08-13)
* (meistermopper) Add adaptive heating duration prognosis and anomaly detection
* (meistermopper) Add dev script shortcut for dev-server watch in package.json
* (meistermopper) Clarify Partner ID and guest account setup instructions
* (meistermopper) Document adaptive heating prognosis and anomaly detection
* (meistermopper) Add strict privacy and anonymization rule to AGENTS.md
* (meistermopper) Clean up To-Do list and add fun future wishlist items

## 0.3.2 (2026-08-11)
* (meistermopper) Use absolute GitHub URLs for language switching links in README files
* (meistermopper) Remove latest repository and translation badges from README files
* (meistermopper) Mark stable repository addition as completed in To-Do list
* (meistermopper) Remove direct npm installation instructions from README files
* (dependabot) Bump axios from 1.18.1 to 1.19.0
* (meistermopper) Center adapter logo in README files
* (meistermopper) Add Weblate translation status badge to README files
* (meistermopper) Add npm run translate step to release-before-commit script
* (meistermopper) Replace static latest badge with dynamic iobroker.live badge

## 0.3.1 (2026-08-04)
* (meistermopper) Update GitHub Actions in auto-translate workflow to v7
* (meistermopper) Add Git commit and push authorization rule to AGENTS.md
* (meistermopper) Add auto-translate workflow for automatic i18n translations
* (meistermopper) Add missing CHANGELOG_OLD link to README files
* (meistermopper) Fix untranslated news entries for 0.2.8 in io-package.json
* (meistermopper) Add common.news translation rule to AGENTS.md
* (meistermopper) Remove redundant npm badge and move Test and Release badge after NPM banner

## 0.3.0 (2026-07-29)
* (meistermopper) Add configurable min/max temperature limits and maxDuration in Admin UI

## 0.2.8 (2026-07-26)
* (meistermopper) Note latest repository availability in README installation section
* (meistermopper) Fix doorSafety role to sensor.door for repochecker compliance
* (meistermopper) Add missing CHANGELOG_OLD link to README.md (repochecker S6022)
* (meistermopper) Fix changelog rotation in README_de.md to enforce 5 entries limit

## 0.2.7 (2026-07-17)
* (meistermopper) Implement retry for "Device unavailable" and proactive token refresh
* (meistermopper) Restore clean datapoint table and safety warnings in README files
* (meistermopper) Mark latest repository item as completed in To-Do list
* (meistermopper) Clarify remoteControl description in README files
* (meistermopper) Remove redundant ==== underlines from header in README files
* (meistermopper) Remove duplicate changelog link and format it consistently in README files
* (meistermopper) Update Biome schema version to 2.5.3 to match CLI version

## 0.2.6 (2026-07-16)
* (meistermopper) Change doorSafety role to indicator.safety to prevent semantic role mismatch
* (meistermopper) Redesign README and README_de.md layout to match Denon adapter presentation
* (meistermopper) Update AI commit hook prompt to generate messages entirely in English

## 0.2.5 (2026-07-15)
* (meistermopper) Add docs folder structure and automatic README synchronization script

## 0.2.4 (2026-07-08)
* (meistermopper) Use npm install in workflow to prevent lockfile sync issues

## 0.2.3 (2026-07-08)
* (meistermopper) Update dependencies (eslint-config, commitlint) and regenerate package-lock.json

[Older changelog entries can be found here](CHANGELOG_OLD.md)

---

## 0.2.2 (2026-07-05)
* (meistermopper) Fix German log messages and states (translate to English)
* (meistermopper) Remove prepare script from package.json
* (meistermopper) Add boundary check validation for pollInterval in main.ts
* (meistermopper) Move inline jsonConfig translations to standard i18n files and fix missing translations

## 0.2.1 (2026-06-30)
* (meistermopper) Fix jsonConfig.json schema validation and add missing translations
* (meistermopper) Update axios and biome dependencies

## 0.2.0 (2026-06-25)
* (meistermopper) Add manual partnerId and shared/guest accounts support, improve unloading checks, update docs

## 0.1.2 (2026-06-24)
* (meistermopper) docs: update German translation of the changelog in README_de.md

## 0.1.1 (2026-06-24)
* (meistermopper) Fixed repochecker E254 error by removing unpublished version 0.0.28 from news in io-package.json
* (meistermopper) Updated @iobroker/adapter-core dependency to ^3.4.1
* (meistermopper) Added minimum Node.js requirement to Prerequisites section of READMEs

## 0.1.0 (2026-06-23)
* (meistermopper) Initial stable beta release
* (meistermopper) Re-introduced `remoteControl` state with dynamic multi-endpoint API polling logic
* (meistermopper) Optimized polling rate limits and connection state management
* (meistermopper) Configured automated changelog rotation to keep READMEs clean
* (meistermopper) Refactored codebase using the latest adapter creator standards

## 0.0.29 (2026-06-23)
* (meistermopper) Re-introduced `remoteControl` state with reliable combined multi-endpoint API logic (latest-data & devices/state)
* (meistermopper) Fix online status to use connectionState.connected from device state

## 0.0.28 (2026-06-21)
* (meistermopper) Re-introduced `remoteReady` state with self-correction logic

## 0.0.27 (2026-06-18)
* (meistermopper) Corrected adapter category to 'climate-control' for repository compliance

## 0.0.26 (2026-06-17)
* (meistermopper) Preparing 0.0.26 release

## 0.0.25 (2026-06-16)
* (meistermopper) Removed `remoteControl` state (Fenix API limitation)
* (meistermopper) Prevented ghost loops in polling process and improved adapter cleanup

## 0.0.24 (2026-06-16)
* (meistermopper) Added notification states for pre-heating and target temperature reached
* (meistermopper) Fixed `remoteControl` logic to correctly depend on `doorSafety`
* (meistermopper) Implemented a robust and stable local testing pipeline
* (meistermopper) Fixed release pipeline and code formatting issues

## 0.0.22 (2026-06-14)
* (meistermopper) Prepare clean 0.0.22 release

## 0.0.21 (2026-06-09)
* (meistermopper) Retry release due to deployment issues (v0.0.20 already exists).

## 0.0.20 (2026-06-09)
* (meistermopper) Retry release due to deployment issues.

## 0.0.19 (2026-06-09)
* (meistermopper) Final fixes for reviewer feedback, corrected i18n syntax and license format.
