# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-01-27

### Added
- Initial release of GDPR Video Consent Facade
- YouTube embed blocking with consent facades
- Vimeo embed blocking with consent facades
- Ghost CMS support via code injection
- Platform-specific gradient backgrounds (YouTube red, Vimeo blue)
- Responsive design for desktop, tablet, and mobile viewports
- SVG platform favicons (YouTube, Vimeo) in consent notices
- Automatic iframe src stripping to prevent cookie leakage
- Reframe.js neutralization to prevent interference
- oEmbed request blocking to prevent background tracking
- MutationObserver-based protection against dynamic iframe injection
- Console logging for debugging and verification
- Theme style inheritance (border-radius copying)
- Autoplay on user consent for seamless playback
- Mobile-optimized play button and consent text sizing

### Security
- Zero cookies set until explicit user interaction
- All external requests blocked until consent
- Thumbnail loading bypassed to prevent tracking via CDN
- Race condition prevention with `setTimeout(0)` for src setting
- `data-facade-player` attribute marking to prevent re-stripping

### Documentation
- Comprehensive README with installation instructions
- Technical rationale explaining all cookie leakage vectors
- GDPR/CCPA compliance guidance
- Customization examples
- Acknowledgments to prior art and inspirations

## [Unreleased]

### Planned for v1.1
- Server-side thumbnail proxy for Ghost
- Cloudflare Worker implementation for thumbnail fetching
- Configurable consent text via data attributes
- Multi-language support for consent notices

### Planned for v2.0
- WordPress plugin version
- Additional video platform support (Dailymotion, Wistia)
- Custom theme options panel
- Analytics tracking for consent rates
- Accessibility improvements (ARIA labels, keyboard navigation)
