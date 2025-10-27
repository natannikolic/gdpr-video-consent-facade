# GDPR Video Consent Facade

**Zero-cookie video embedding for Ghost CMS** - A lightweight, privacy-first solution that blocks YouTube and Vimeo tracking until user consent.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Ghost CMS](https://img.shields.io/badge/Ghost-5.x-738a94.svg)](https://ghost.org)
[![GDPR Compliant](https://img.shields.io/badge/GDPR-Compliant-green.svg)](https://gdpr.eu)

---

## 🚨 The Problem: Video Players Leak User Data

Embedding YouTube and Vimeo videos directly on your website **automatically sets tracking cookies** before users interact with the content. This creates serious GDPR, CCPA, and privacy law compliance issues:

### What Happens When You Embed Videos Normally:

1. **Instant Cookie Tracking** - Third-party cookies are set the moment the iframe loads
2. **No User Consent** - Tracking begins before users can accept/reject cookies
3. **Legal Liability** - Violates GDPR Article 7 (consent requirements) and ePrivacy Directive
4. **Hidden Tracking** - Even YouTube's "privacy-enhanced mode" (`youtube-nocookie.com`) still sets cookies
5. **Thumbnail Leakage** - Loading video thumbnails from `i.ytimg.com` also triggers tracking cookies

**The result:** Your website needs intrusive cookie consent banners, risks regulatory fines (up to €20M or 4% of global revenue under GDPR), and compromises user privacy.

---

## ✅ The Solution: Consent Facades

This solution implements **consent facades** - privacy-preserving placeholders that:

- ✅ **Block all cookies** until user clicks to play
- ✅ **No consent banner needed** (if your site has no other non-essential cookies)
- ✅ **Zero tracking** - no external requests until user interaction
- ✅ **GDPR/CCPA compliant** by design
- ✅ **Proceeds to immediately play video** after obtaining user’s consent with tap/click

### How It Works:

1. **Intercepts iframes** before they load using early-stage DOM manipulation
2. **Strips video sources** to prevent browser from making requests to YouTube/Vimeo
3. **Creates facade placeholders** with platform logos and consent notices
4. **Loads real player** only after user clicks, with autoplay enabled for seamless experience

**No server-side changes required** - pure client-side JavaScript solution.

---

## 📦 Installation

### For Ghost CMS

1. **Go to Ghost Admin** → Settings → Code Injection
2. **Copy the Site Header code** into the "Site Header" field:
3. **Copy the Site Footer code** into the "Site Footer" field - [See full code in `/ghost-site-footer.html`](./ghost-site-footer.html)
4. **Save** and refresh your site
5. **Test** by opening browser DevTools → Network tab and confirming no YouTube/Vimeo requests until clicking play

---

## 🎯 Usage

Simply embed videos as normal in Ghost:

1. Paste a YouTube or Vimeo URL into the Ghost editor
2. Ghost automatically creates an embed card
3. The facade will **automatically replace** the video player
4. Users see a placeholder with consent notice
5. Clicking loads the real player with autoplay

**No code changes needed in your content** - works with existing Ghost embed cards.

---

## 🏗️ Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| **Ghost CMS** | ✅ Fully Supported | Ghost 5.x with code injection |
| WordPress | ⚠️ Untested | Should work with header/footer injection plugins |
| Custom Sites | ⚠️ Untested | Adapt the script tags to your CMS |

**Tested on:**
- Ghost 5.x (Ghost Pro)
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile and desktop viewports

---

## 🔍 Technical Rationale

### Why This Approach?

After extensive testing, we discovered that preventing video player cookie leakage requires multiple defensive layers:

#### Problem 1: Server-Side Rendering
**Issue:** Ghost CMS renders video iframes with complete `src` attributes on the server.  
**Impact:** Browsers begin loading iframes immediately, setting cookies before JavaScript can intervene.  
**Solution:** Strip `src` attributes in the earliest possible JavaScript execution, before DOM ready.

#### Problem 2: Reframe.js Interference
**Issue:** Ghost themes use Reframe.js to make videos responsive, which can re-process iframes.  
**Impact:** Reframe may interfere with facade replacements or restore iframe sources.  
**Solution:** Neutralize Reframe by overriding `window.reframe` before the library loads.

#### Problem 3: oEmbed Requests
**Issue:** Ghost makes background oEmbed API requests to YouTube for metadata.  
**Impact:** These requests can leak tracking data even without visible iframes.  
**Solution:** Intercept and block `fetch()` and `XMLHttpRequest` calls to YouTube oEmbed endpoints.

#### Problem 4: Thumbnail Loading
**Issue:** Video thumbnail images from `i.ytimg.com` and Vimeo CDNs set tracking cookies.  
**Impact:** Even without player embeds, thumbnails compromise privacy.  
**Solution:** Use platform-branded gradient backgrounds with SVG logos instead of fetching thumbnails.

#### Problem 5: MutationObserver Race Conditions
**Issue:** When creating new iframes on click, the header script's MutationObserver can strip the `src` before it loads.  
**Impact:** Clicking play shows an empty iframe instead of the video player.  
**Solution:** Mark facade-created iframes with `data-facade-player` attribute and set `src` with `setTimeout(0)` to allow observer to process the marker first.

### Architecture Decision: Why Client-Side?

We chose a pure client-side approach (no server modifications) because:

1. **Universal compatibility** - Works with Ghost Pro, self-hosted, and any Ghost theme
2. **Zero deployment friction** - Copy-paste installation, no build steps or npm packages
3. **No backend changes** - Doesn't require Ghost core modifications or custom integrations
4. **Transparent operation** - All logic visible in browser DevTools for debugging

### Performance Impact

- **Initial load:** ~2KB minified JavaScript (Site Header + Site Footer combined)
- **No additional requests** until user clicks play
- **No layout shift** - Facades maintain video aspect ratios
- **Minimal CPU** - Only runs when video iframes detected on page

---

## 🎨 Customization

### Styling Facades

The facades inherit your theme's border-radius and styling. To customize further, edit the CSS in the Site Footer:

```css
/* Change gradient backgrounds */
.video-facade-wrapper[data-platform="youtube"] {
    background: linear-gradient(135deg, #your-colors);
}

/* Adjust play button size */
.video-facade-wrapper .vf-play {
    width: 100px;
    height: 100px;
}

/* Modify consent text */
.video-facade-wrapper .vf-privacy {
    font-size: 16px;
    bottom: 30px;
}
```

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

This project builds upon research and prior art from the web performance and privacy community:

### Acknowledgements:

- **[Paul Irish's lite-youtube-embed](https://github.com/paulirish/lite-youtube-embed)** - Pioneering work on lightweight YouTube embeds for performance, which inspired the facade pattern approach
- **[Silvan Mühlemann's YouTube GDPR facade](https://github.com/onli/youtube-facade)** - Early privacy-focused implementation demonstrating consent-based loading

---

## Troubleshooting

### Videos don't appear at all
- **Check console** for `[Video Facade] Found X video iframes` messages
- Ensure both header and footer code are installed
- Clear browser cache and hard refresh (Ctrl+Shift+R / Cmd+Shift+R)

### Videos don't play when clicked
- **Check console** for `[Video Facade] Loading YouTube...` message
- Look for any JavaScript errors in console
- Verify the footer code is complete (common issue: incomplete copy-paste)

### Placeholders look wrong
- **Theme compatibility**: Some Ghost themes may have conflicting CSS
- Try adding `!important` flags to facade styles in the footer code
- Check browser compatibility (requires CSS `aspect-ratio` support)

### Need Help?

- **GitHub Issues**: [Open an issue](../../issues)
- **Ghost Forum**: Search for "GDPR video consent facade"
- **Console Logs**: Share console messages when reporting issues

---

## 📞 Support

- **Issues:** [GitHub Issues](../../issues)
- **Discussions:** [GitHub Discussions](../../discussions)
- **Ghost Forum:** [Share your implementation](https://forum.ghost.org)

---

## 🔮 Changelog

### v1.0 (Current)
- ✅ YouTube embed blocking
- ✅ Vimeo embed blocking
- ✅ Ghost CMS support
- ✅ Gradient placeholder facades
- ✅ Mobile responsive design

---

## 📊 Real-World Impact

Before implementing this solution:
```
Network Requests: 15+ to YouTube/Vimeo on page load
Cookies Set: 8+ tracking cookies
GDPR Compliance: ❌ Requires intrusive consent banner
```

After implementation:
```
Network Requests: 0 until user clicks play
Cookies Set: 0 until user consent via click
GDPR Compliance: ✅ No banner needed (if no other cookies)
```

**User privacy protected by default, compliant with data protection laws worldwide.**

---

Made with ❤️ for privacy-conscious publishers

*If this project helped your Ghost site achieve GDPR compliance, please ⭐ star the repo!*


