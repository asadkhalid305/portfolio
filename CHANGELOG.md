# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.15.1] - 2026-12-28

### Changed

- Credited Code with Ahsan as the source for the AI concepts list in the 2027 learning guide

### Dependencies

- Updated parse5 to 8.1.1 and semver to 7.8.6


## [1.15.0] - 2026-12-24

### Added

- “Keeping Up With AI: A Guide to Learning and Exploring in 2027,” a personal
  reflection with a visual guide to AI concepts and links to related work
- An illustrated cover and responsive article visuals

### Dependencies

- Updated DOMPurify, Zod, nanoid, and source-map-js

## [1.14.0] - 2026-12-15

### Added

- React Day Berlin and AI Coding Summit recap covering a live panel in Berlin,
  a live online panel, and a prerecorded online talk

### Changed

- Updated the Chrome AI and WebMCP project with practical examples, focused API
  playgrounds, and the React Day Berlin slides
- Updated the portfolio chatbot's conference and Chrome AI project content

### Dependencies

- Updated Next.js to 16.5.1, with Sharp 0.35.6 and PostCSS 8.5.23 in the lockfile
- Updated locked versions of brace-expansion, cross-spawn, DOMPurify, js-yaml,
  and Undici

## [1.13.0] - 2026-09-04

### Added

- Professional hero portrait with orbiting expertise capsules
- Editorial Journey chapters with personal photography and a
  Pakistan-to-Berlin map
- Magic UI interactions for portfolio images, cards, and the contact form
- Shared UI conventions for cards, images, buttons, links, forms, animations,
  and responsive behavior

### Changed

- Restored and refined the original AUK header and personal-brand identity
- Replaced the Experience timeline with accessible, responsive role cards
- Standardized buttons, directional arrows, card actions, focus states, and
  hover motion
- Refined the chatbot's collapsed presentation and responsive positioning
- Established Node.js 24 as the supported runtime

### Fixed

- Prevented repeated About navigation from duplicating the URL hash
- Corrected tablet Experience ordering and hero portrait sizing
- Aligned contact-field focus rings and LinkedIn card interactions with the
  shared visual system

### Dependencies

- Added Motion, Canvas Confetti, Next Themes, and SVG Dotted Map

## [1.12.0] - 2026-08-11

### Added

- Chrome AI and WebMCP Playground project with its live app, repository,
  slides, dedicated poster, and responsive square-image presentation
- Code with Ahsan talk, *Building Local-First AI Experiences with Chrome
  Built-in AI*, with organizer artwork and supporting links

### Changed

- Synchronized chatbot knowledge with the Chrome AI Playground, recent talks,
  the GDG Berlin Antigravity workshop, and the OnStage project
- Updated the Berlin AI Builders entry from upcoming to delivered
- Added responsive image sizing and smooth-scroll metadata for Next.js

### Dependencies

- Updated DOMPurify, PostCSS, Undici, and brace-expansion through merged
  dependency updates

## [1.11.0] - 2026-07-29

### Changed

- Updated the homepage portrait with a new profile photo

## [1.10.0] - 2026-07-23

### Added

- Contact form test suite covering valid submissions, validation failures,
  honeypot spam, signed timestamps, oversized input, and rate limiting
- Vercel Firewall integration for contact form rate limiting

### Changed

- Updated the OpenRouter chatbot model to `openai/gpt-oss-20b:free`
- Migrated linting to ESLint flat configuration with a compatible Next.js
  toolchain
- Documented required contact form environment and firewall configuration
- Added repository guidance requiring ordinary work to reach `main` through
  the release workflow
- Updated direct dependencies:
  - Added `@vercel/firewall` ^1.2.1
  - `eslint`: 10.0.0 -> 9.39.5
  - `eslint-config-next`: 16.1.6 -> 16.2.11
  - `next`: 16.2.6 -> 16.2.11
  - `sharp`: ^0.34.3 -> ^0.35.3
- Regenerated the npm lockfile with patched dependency resolutions

### Fixed

- Restored saved chatbot history after hydration without synchronous effect
  state updates

### Security

- Hardened contact submissions with signed start tokens, honeypot and timing
  checks, schema and request-size limits, per-IP rate limiting, and escaped
  email content
- Overrode Next.js internal PostCSS and Sharp resolutions to patched versions,
  bringing the production dependency audit to zero known vulnerabilities

## [1.9.0] - 2026-07-19

### Added

- LangCompass project showcase with curriculum details, optional on-device
  Chrome AI learning tools, project links, and a dedicated image
- LangCompass project context in the portfolio chatbot knowledge base

### Changed

- Featured LangCompass on the homepage and removed KeyFinz from the pinned
  project position

### Fixed

- Updated the Berlin AI Builders workshop link to the current presentation URL

## [1.8.0] - 2026-07-15

### Added

- Homepage reveal animations with reduced-motion support
- Contribution statistics for events, blogs, and book reviews
- Clear homepage calls to action for exploring projects and booking a session

### Changed

- Modernized the homepage hero, section presentation, and card styling
- Refined homepage copy and featured-content labels
- Updated KeyFinz positioning across project content and chatbot context

### Fixed

- Standardized hover interactions across testimonial and content cards

### Removed

- Outdated KeyFinz "Coming Soon" badge and public-beta launch messaging

## [1.7.0] - 2026-07-13

### Added

- Google Antigravity CLI workshop event with GDG Berlin and
  WeAreDevelopers World Congress 2026 context, workshop resources, photography,
  and a developer-agent workflow visual
- Reusable portfolio agent skills for content management, link checking,
  release preparation, chatbot synchronization, SEO, and validation

### Changed

- Generalized portfolio agent guidance and content-management workflows
- Updated TypeScript settings for Next.js 16 generated types and the automatic
  React JSX runtime
- Updated direct dependencies:
  - `next`: 16.1.5 -> 16.2.6
  - `postcss`: 8.5.6 -> 8.5.10
  - `resend`: ^6.6.0 -> ^6.12.3
- Refreshed lockfile dependencies including DOMPurify, `ws`, `uuid`,
  `brace-expansion`, YAML, `picomatch`, and `flatted`

### Fixed

- Replaced the invalid favicon with a Next.js application icon

### Security

- Updated vulnerable transitive Babel, `minimatch`, and `js-yaml` packages to
  patched versions using the non-breaking npm audit repair

### Removed

- Outdated release workflow documentation superseded by project skills

## [1.6.0] - 2026-03-03

### Added

- Realistic email validation for contact form submissions in both UI and API
- Email validation test suite with edge-case coverage

### Changed

- Berlin AI Builders Meetup event content updated with talk highlights
- Dependency updates across framework and tooling stack:
  - `next`: 15.5.9 -> 16.1.5
  - `eslint`: 9.32.0 -> 10.0.0
  - `eslint-config-next`: 15.4.8 -> 16.1.6
  - `next-mdx-remote`: ^5.0.0 -> ^6.0.0
  - lockfile updates for `minimatch`, `sucrase`, and `ajv`

## [1.5.0] - 2026-01-22

### Added

- OnStage project to portfolio
- Blog post: "Soft Skills in Tech: The Real Career Multiplier"
- Event: "Berlin AI Builders Meetup" with "Coming Soon" badge
- KeyFinz project details to chatbot knowledge base
- Release strategy workflow documentation

### Changed

- Standardised content links across all pages
- Improved image rendering (object-contain) to fix regressions

### Fixed

- Header visibility issues

## [1.4.0] - 2026-01-14

### Added

- KeyFinz project with "Coming Soon" badge and detailed content
- Rewrites for external Vercel app under `/apps/keyfinz`
- Redesigned Experience page with detailed card layout and section properties

### Changed

- Extracted `DetailPageLayout` for better component reuse
- Aligned image consistency between Card and DetailPageImage
- Refined KeyFinz copy for better flow and removed em dashes
- Fixed comma spacing in content files

### Fixed

- Updated KeyFinz rewrite and temporarily disabled live URL

## [1.3.0] - 2025-12-29

### Added

- Redesigned testimonials section with masonry layout and improved cards

### Changed

- Enhanced content management system
- Updated events and improved UI consistency

## [1.2.1] - 2025-12-28

### Changed

- Rebranded "Movie Picker" project to "StreamWise AI" and updated project
  description

## [1.2.0] - 2025-12-25

### Added

- Dynamic routing for blogs and events with MDX support
  (`/contribution/[type]/[slug]`)
- Project detail pages with dynamic routing (`/projects/[slug]`) for
  comprehensive project showcase
- External app integration via rewrite rules for `/apps/streamwise-ai`
- Comprehensive release preparation workflow with automated changelog generation
- Enhanced project documentation and setup instructions
- Chatbot API test script with various test scenarios

### Changed

- Major code restructuring for improved maintainability and scalability (#52)
- Enhanced responsive design for header links and navigation components
- Improved project structure with better file organization
- Updated chatbot dataset with current portfolio information

### Fixed

- LinkedIn profile aria-label for improved accessibility
- Enhanced focus styles for better keyboard navigation visibility

## [1.1.0] - 2024-12-24

### Added

- Dedicated section pages for About, Experience, Journey, Contributions,
  Testimonials, and Contact
- Contact form component with API integration for message handling
- Contact API endpoint for processing user inquiries
- OpenRouter integration for chatbot with feature flag support
- Chatbot testing suite with comprehensive test scenarios
- Release preparation workflow with automated changelog generation
- Enhanced project documentation in README

### Changed

- Migrated chatbot from OpenAI to OpenRouter (configurable via feature flags)
- Updated chatbot training dataset with current portfolio information
- Major code refactoring for improved maintainability and organization
- Upgraded Next.js from 14.1.1 to 15.5.9
- Upgraded React to version 19
- Enhanced UI/UX across all sections
- Improved component structure and organization
- Updated multiple dependencies for security and features

### Fixed

- LinkedIn profile aria-label for better accessibility
- Enhanced focus styles for keyboard navigation

### Security

- Updated brace-expansion from 1.1.11 to 1.1.12
- Updated js-yaml from 4.1.0 to 4.1.1
- Updated cross-spawn from 7.0.3 to 7.0.6
- Updated nanoid from 3.3.6 to 3.3.8
- Updated micromatch from 4.0.5 to 4.0.8
- Updated braces from 3.0.2 to 3.0.3
- Updated glob from 10.4.5 to 10.5.0

## [1.0.1] - 2024-06-10

### Changed

- Previous release (details not documented)

## [1.0.0] - 2024-06-10

### Added

- Initial stable release of portfolio website

## [0.1.0] - 2024-06-10

### Added

- Initial beta release

[unreleased]: https://github.com/asadkhalid305/portfolio/compare/v1.10.0...HEAD
[1.10.0]: https://github.com/asadkhalid305/portfolio/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/asadkhalid305/portfolio/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/asadkhalid305/portfolio/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/asadkhalid305/portfolio/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/asadkhalid305/portfolio/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/asadkhalid305/portfolio/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/asadkhalid305/portfolio/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/asadkhalid305/portfolio/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/asadkhalid305/portfolio/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/asadkhalid305/portfolio/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/asadkhalid305/portfolio/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/asadkhalid305/portfolio/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/asadkhalid305/portfolio/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/asadkhalid305/portfolio/releases/tag/v0.1.0
