# Bunkai Documentation

Modern, interactive documentation for Goju-Ryu karate bunkai (kata applications). Clean, mobile-friendly interface with expandable technical details for practitioners and instructors.

## 🥋 About

This project transforms traditional text-based bunkai documentation into an accessible, easy-to-navigate format. Based on IOGKF Denmark (DOGKA) standards, it provides:

- **Clear, scannable format** - Easy to reference during training
- **Progressive disclosure** - Expandable sections for technique details
- **Offline-ready** - Works without internet connection
- **Mobile-responsive** - Use on any device at the dojo

## 📋 Features

### Content Structure
- ✅ Attack and defense sequences clearly separated
- ✅ Numbered steps for easy following
- ✅ Japanese terminology with explanations
- ✅ Nerve point descriptions (Ganka, Jinchu, Denko)
- ✅ Common stances and techniques documented
- ✅ Details on timing, distance, and common errors

### Technical Features
- ✅ Single HTML files (no build process)
- ✅ Works completely offline
- ✅ No browser storage required
- ✅ Mobile-responsive design
- ✅ Print-friendly
- ✅ Fast loading

## 🚀 Quick Start

### For Users
1. Download any HTML file from the `docs/` folder
2. Open in your web browser
3. Use anywhere - no internet required!

### For Developers
```bash
# Clone the repository
git clone https://github.com/yourusername/bunkai-guide.git
cd bunkai-guide

# Open any HTML file directly in browser
open docs/gekisai-dai-ichi.html
```

No build process, no dependencies to install!

## 📁 Project Structure

```
bunkai-guide/
├── README.md                 # This file
├── PROJECT_BRIEF.md          # Detailed project overview
├── CLAUDE.md                 # Instructions for AI assistance
├── CONTRIBUTING.md           # Contribution guidelines
├── LICENSE                   # License information
│
├── docs/                     # Published HTML files (GitHub Pages)
│   ├── index.html           # Landing page with kata list
│   ├── gekisai-dai-ichi.html
│   ├── gekisai-dai-ni.html
│   ├── saifa.html
│   └── ...
│
├── src/                      # Source content and templates
│   ├── templates/
│   │   ├── kata-template.html    # Base template for kata pages
│   │   └── index-template.html   # Landing page template
│   │
│   ├── content/              # Structured bunkai content
│   │   ├── gekisai-dai-ichi.json
│   │   ├── gekisai-dai-ni.json
│   │   └── ...
│   │
│   └── common/               # Shared content
│       ├── stances.json      # Common stance descriptions
│       ├── techniques.json   # Common technique descriptions
│       └── nerve-points.json # Nerve point explanations
│
├── scripts/                  # Build and utility scripts
│   ├── build.js             # Generate HTML from templates + content
│   └── validate.js          # Validate content structure
│
└── assets/                   # Images, diagrams (if needed)
    └── images/
```

## 🎯 Usage Examples

### Quick Reference
Open a kata file and scan the numbered bunkai sequences. Perfect for:
- Pre-grading review
- Quick technique lookup
- Teaching preparation

### Deep Study
Expand the detail sections to see:
- Timing and rhythm notes
- Distance management
- Common mistakes
- Technique variations
- Historical context

### Print Reference
Print any page for offline study cards or dojo wall charts.

## 🛠️ Technical Details

### Stack
- **React 18** - For interactive expandable sections
- **Tailwind CSS** - For responsive, utility-first styling
- **CDN-based** - No build process, works offline after first load

### Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Architecture Decisions

#### Why Single HTML Files?
- **Portability**: Share a single file via email, USB, etc.
- **Offline-first**: No server or build process required
- **Simplicity**: Open and use immediately
- **Reliability**: No dependencies, no breakage

#### Why No localStorage?
- Works in restricted environments (some browsers, privacy modes)
- No data persistence issues
- No user tracking or privacy concerns
- Pure content delivery

#### Why React from CDN?
- Interactive components without build complexity
- Familiar component structure
- Easy to maintain
- Still works if JavaScript disabled (content visible)

## 📚 Kata Coverage

### Basic Kata (Kihon)
- [x] Gekisai Dai Ichi
- [ ] Gekisai Dai Ni
- [ ] Saifa
- [ ] Seiyunchin
- [ ] Shisochin
- [ ] Sanseru

### Advanced Kata (Kaishu)
- [ ] Sepai
- [ ] Kururunfa
- [ ] Seisan
- [ ] Suparinpei

### Weapon Kata (Kobudo)
- [ ] Bo kata (if included)

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Content guidelines
- HTML/React coding standards
- Pull request process
- Issue reporting

### Quick Contribution Guide
1. Fork the repository
2. Create a feature branch
3. Add/update content in `src/content/`
4. Run `npm run build` to generate HTML
5. Test in multiple browsers
6. Submit pull request

## 📖 Content Guidelines

### Terminology
- Japanese terms in romaji (e.g., "Zenkutsu Dachi")
- English translations provided
- Consistent naming across all kata

### Formatting
- Use numbered steps for sequences
- Mark attacker/defender clearly
- Include technique names in parentheses
- Expandable sections for detailed explanations

### Accuracy
- Based on IOGKF Denmark (DOGKA) standards
- Source: https://www.iogkf.dk/bunkai/
- When in doubt, consult senior instructors

## 📄 License

[Choose your license - MIT, GPL, etc.]

## 🙏 Acknowledgments

- **IOGKF**: International Okinawan Goju-Ryu Karate-Do Federation
- **DOGKA**: Danish IOGKF branch for source content
- All contributors and reviewers

## 📞 Contact

- **Issues**: [GitHub Issues](https://github.com/yourusername/bunkai-guide/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/bunkai-guide/discussions)

## 🗺️ Roadmap

### Version 1.0 (Current)
- ✅ Project structure
- ✅ Template design
- [ ] Gekisai Dai Ichi (prototype)
- [ ] Basic kata coverage

### Version 1.1
- [ ] All Kihon kata
- [ ] Search functionality
- [ ] Print optimization

### Version 2.0
- [ ] Advanced kata
- [ ] Video integration (links)
- [ ] Multiple languages

---

**Note**: This is a community documentation project. Always verify techniques with qualified instructors.
