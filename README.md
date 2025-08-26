# 🌈 80s UUID Generator ⚡

*A totally radical UUID generator with authentic synthwave vibes*

## 🎯 Features

- **🎨 Authentic 80s Aesthetic**: Neon colors, glowing effects, and cyberpunk vibes
- **🔧 Multiple UUID Versions**: Support for v1, v3, v4, v5, and v7 UUIDs
- **⚡ Standards Compliant**: RFC 4122 compliant implementations
- **📋 One-Click Copy**: Copy generated UUIDs to clipboard instantly
- **🎮 Interactive UI**: Animated backgrounds and hover effects
- **📱 Responsive Design**: Works on desktop and mobile

## 🚀 UUID Versions Supported

| Version | Type | Description |
|---------|------|-------------|
| **v1** | Timestamp + MAC | Contains timestamp and MAC address info |
| **v3** | MD5 Hash | Deterministic based on namespace + name (MD5) |
| **v4** | Random | Randomly generated (most common) |
| **v5** | SHA-1 Hash | Deterministic based on namespace + name (SHA-1) |
| **v7** | Timestamp + Random | Time-ordered, sortable, modern standard |

## 🎪 Live Demo

**[Generate UUIDs with Style →](https://cjengdahl.github.io/uuid)**

## 🛠️ Usage

### For UUID v3 and v5:
1. Select the UUID version (v3 or v5)
2. Choose a namespace (DNS, URL, OID, X.500, or custom)
3. Enter a name/identifier
4. Click "Generate UUID"
5. Same inputs = same UUID (deterministic!)

### For UUID v1, v4, v7:
1. Select the version
2. Click "Generate UUID"
3. Get a fresh UUID every time

## 🔍 Validation Tips

### UUID v1
- Check version bit (position 13 = `1`)
- Contains timestamp in first 12 hex characters
- Use online UUID decoders to extract timestamp

### UUID v4
- Check version bit (position 13 = `4`)
- Should be completely random except version/variant bits
- Generate multiple - they should all be different

### UUID v7
- Check version bit (position 13 = `7`)
- First 12 hex chars contain Unix timestamp
- Generated UUIDs should be chronologically sortable

```javascript
// Extract v7 timestamp
function extractV7Timestamp(uuid) {
    const hex = uuid.replace(/-/g, '').substr(0, 12);
    const timestamp = parseInt(hex, 16);
    return new Date(timestamp);
}
```

## 🧪 Technical Implementation

- **Pure HTML/CSS/JavaScript** - No external dependencies
- **Proper MD5 & SHA-1** - Standards-compliant hash implementations
- **RFC 4122 Compliant** - Correct version and variant bit handling
- **Namespace Support** - Uses official predefined namespaces
- **Modern Browser APIs** - Clipboard API with fallback support

## 🎨 Design Features

- **Animated gradient backgrounds** that cycle through neon colors
- **Terminal-style grid overlay** for that retro computer feel
- **Glowing neon text effects** with pulsing animations
- **Synthwave color palette**: Hot pink, electric purple, cyber blue, neon green
- **Courier New font** for authentic terminal aesthetics
- **Responsive hover effects** and smooth transitions

## 📦 Deploy Your Own

### GitHub Pages
1. Fork this repository
2. Go to Settings → Pages
3. Select "Deploy from branch" → main branch
4. Your site will be live at `https://yourusername.github.io/repo-name`

### Local Development
1. Download `index.html`
2. Open in any web browser
3. No build process required!

## 🔧 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## 🤖 Disclaimer

> **made by AI without love**  
> *(code has not been peer reviewed by human, use at your own risk)*

This UUID generator was created by AI and includes proper implementations of MD5, SHA-1, and UUID formatting algorithms. While functional, it hasn't undergone human code review. Use in production at your own discretion.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🎵 Soundtrack Recommendation

While using this generator, we recommend listening to:
- Kavinsky - Nightcall
- The Midnight - Synthetic
- FM-84 - Running in the Night
- Power Trip - Lazerhawk

---

*Built with 80s spirit and modern web standards* 🕶️✨
