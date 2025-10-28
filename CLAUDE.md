# Instructions for Claude Code

This document provides context and guidelines for AI assistants (particularly Claude Code) working on the Bunkai Documentation project.

## Project Context

This is a **Goju-Ryu karate bunkai documentation system** that transforms traditional text-based training materials into interactive, mobile-friendly HTML pages. The target audience is karate practitioners studying for belt gradings, particularly in the DOGKA (IOGKF Denmark) system.

### Key Terms
- **Bunkai**: Practical applications of kata movements
- **Kata**: Formal exercises/patterns in karate
- **Semete**: Attacker role in bunkai
- **Ukete**: Defender role in bunkai
- **Dachi**: Stance
- **Uke**: Block/parry
- **Zuki**: Punch
- **Geri**: Kick

### Source Material
Original content from: https://www.iogkf.dk/bunkai/

## Technical Architecture

### Core Principles
1. **Single HTML files** - Each kata is one complete, standalone HTML file
2. **Offline-first** - Must work without internet after initial load
3. **No localStorage/sessionStorage** - Works in restricted environments
4. **CDN-based React** - React 18 and Tailwind CSS loaded from CDN
5. **Mobile-responsive** - Optimized for phone/tablet use at the dojo

### Stack
```html
<!-- React 18 from CDN -->
<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>

<!-- Tailwind CSS from CDN -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Babel standalone for JSX (development only) -->
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
```

### File Structure
```
docs/
  ├── index.html              # Landing page listing all kata
  ├── gekisai-dai-ichi.html  # Individual kata pages
  └── ...

src/
  ├── templates/              # HTML templates
  ├── content/                # JSON content files
  └── common/                 # Shared definitions

scripts/
  └── build.js                # Content → HTML generator
```

## Development Guidelines

### When Creating HTML Files

1. **Complete Embedding**
   ```html
   <!DOCTYPE html>
   <html lang="da">
   <head>
     <!-- All CSS inline or from CDN -->
     <!-- No external file dependencies -->
   </head>
   <body>
     <!-- All content embedded -->
     <!-- All JavaScript inline -->
   </body>
   </html>
   ```

2. **Progressive Enhancement**
   - Content readable without JavaScript
   - Use `<details>` for expandable sections (works without JS)
   - React enhances the experience but isn't required

3. **Mobile-First Design**
   - Touch-friendly tap targets (min 44px)
   - Readable font sizes (16px base minimum)
   - Thumb-friendly navigation
   - Works in portrait and landscape

### Component Patterns

#### Expandable Section
```jsx
<details className="my-4 border-l-4 border-blue-500 pl-4">
  <summary className="cursor-pointer font-semibold text-lg mb-2">
    Technique Details
  </summary>
  <div className="mt-2 text-gray-700">
    {/* Content here */}
  </div>
</details>
```

#### Bunkai Sequence
```jsx
<div className="bunkai-item mb-8">
  <h3 className="text-xl font-bold mb-4">
    Bunkai 1: Defense Against Head Strike
  </h3>
  
  <div className="grid md:grid-cols-2 gap-4">
    {/* Attacker */}
    <div className="bg-red-50 p-4 rounded">
      <h4 className="font-semibold text-red-800 mb-2">Attacker (Semete)</h4>
      <p>Strike to head (Jodan Oi Zuki)</p>
    </div>
    
    {/* Defender */}
    <div className="bg-blue-50 p-4 rounded">
      <h4 className="font-semibold text-blue-800 mb-2">Defender (Ukete)</h4>
      <ol className="list-decimal list-inside space-y-1">
        <li>Start in Heiko Dachi</li>
        <li>Taisabaki to inside</li>
        <li>Rising block (Age Uke)</li>
        <li>Counter strike to head</li>
      </ol>
    </div>
  </div>
  
  <details className="mt-4">
    <summary>Details and Variations</summary>
    {/* Expanded content */}
  </details>
</div>
```

#### Footnote System
```jsx
<span className="technique">
  Age Uke
  <sup className="text-blue-600 cursor-help">[1]</sup>
</span>

{/* Later in the document */}
<details>
  <summary>Technique Explanations</summary>
  <div id="fn1">
    <strong>[1] Age Uke</strong> - Rising block where the forearm...
  </div>
</details>
```

### Content Structure Guidelines

#### JSON Format for Content
```json
{
  "kata": {
    "name": "Gekisai Dai Ichi",
    "kanji": "撃砕",
    "translation": "Attack and Destroy No. 1"
  },
  "commonInfo": {
    "attackerStart": "Zenkutsu dachi",
    "defenderStart": "Heiko dachi",
    "defaultAttack": "Chudan Oi Zuki"
  },
  "bunkai": [
    {
      "number": 1,
      "title": "Defense Against Head Strike",
      "attack": {
        "description": "Strike to head",
        "japanese": "Jodan Oi Zuki"
      },
      "defense": {
        "steps": [
          "Start in Heiko Dachi",
          "Taisabaki to inside",
          "Rising block (Age Uke)",
          "Counter strike to head"
        ]
      },
      "details": {
        "timing": "Block and counter flow as one motion",
        "distance": "Step creates proper spacing for counter",
        "commonErrors": [
          "Blocking without body movement",
          "Not maintaining balance"
        ]
      }
    }
  ]
}
```

### Styling Conventions

#### Color Coding
- **Attacker (Semete)**: Red tones (`bg-red-50`, `text-red-800`)
- **Defender (Ukete)**: Blue tones (`bg-blue-50`, `text-blue-800`)
- **Technical notes**: Gray tones
- **Expandable sections**: Borders with `border-blue-500` or similar

#### Typography
- **Headers**: Clear hierarchy (h1 > h2 > h3)
- **Body text**: 16px minimum, 1.5 line height
- **Japanese terms**: Italic or distinct color
- **Code/technical**: Monospace font

#### Spacing
- Generous whitespace for readability
- Clear visual separation between bunkai
- Consistent padding in containers

## Common Tasks

### Adding a New Kata
1. Create content file in `src/content/kata-name.json`
2. Follow existing JSON structure
3. Run build script: `node scripts/build.js`
4. Test generated HTML in multiple browsers
5. Test offline functionality
6. Test on mobile device

### Updating Shared Definitions
1. Edit files in `src/common/`
2. Rebuild all affected kata files
3. Verify consistency across all pages

### Creating Interactive Features
1. Use React functional components
2. Manage state with `useState` if needed
3. **Never use localStorage/sessionStorage**
4. Ensure graceful degradation without JavaScript
5. Test touch interactions on mobile

### Debugging
```javascript
// Add to top of script section during development
console.log('Bunkai page loaded');
console.log('React version:', React.version);

// Check if running offline
console.log('Online:', navigator.onLine);
```

## Content Priorities

### Must Have (v1.0)
- [ ] All basic kata (Gekisai through Shisochin)
- [ ] Clear attacker/defender separation
- [ ] Japanese terms with translations
- [ ] Mobile-responsive layout
- [ ] Offline functionality

### Should Have (v1.1)
- [ ] Expandable technique details
- [ ] Footnote system for terminology
- [ ] Common errors documentation
- [ ] Timing and distance notes
- [ ] Print-friendly CSS

### Nice to Have (v2.0)
- [ ] Search across kata
- [ ] Video links
- [ ] Danish/English toggle
- [ ] Progressive web app features
- [ ] Bookmark specific bunkai

## Testing Checklist

Before considering any kata page complete:

- [ ] Opens correctly in Chrome, Firefox, Safari
- [ ] Works on iOS (Safari, Chrome)
- [ ] Works on Android (Chrome, Firefox)
- [ ] Functional without internet connection
- [ ] All expandable sections work
- [ ] Text is readable on small screens
- [ ] Touch targets are thumb-friendly
- [ ] Prints reasonably well
- [ ] No console errors
- [ ] File size under 500KB
- [ ] Works without JavaScript (basic content visible)

## Common Pitfalls to Avoid

### ❌ Don't Do This
```javascript
// Using localStorage - breaks in restricted environments
localStorage.setItem('lastKata', 'gekisai');

// External dependencies
<script src="./components/header.js"></script>

// Assuming online access
fetch('https://api.example.com/kata-data');

// Complex build requirements
// Using npm packages that require bundling
```

### ✅ Do This Instead
```javascript
// Use React state for runtime data
const [expanded, setExpanded] = useState(false);

// Embed everything inline
<script type="text/babel">
  // All code here
</script>

// All data embedded in HTML
const kataData = {
  // ... all content here
};

// Simple, no-build approach
// Pure HTML + CDN dependencies
```

## Questions to Ask

When working on this project, consider:

1. **Will this work offline?** (If no, reconsider approach)
2. **Does this require localStorage?** (If yes, find alternative)
3. **Is this mobile-friendly?** (Test on small screen)
4. **Can this be simpler?** (Prefer simple over clever)
5. **Is the content accurate?** (Verify against source)

## Resources

### Documentation
- React docs: https://react.dev/
- Tailwind docs: https://tailwindcss.com/docs
- HTML `<details>`: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details

### Source Material
- IOGKF Bunkai: https://www.iogkf.dk/bunkai/
- IOGKF International: https://iogkf.com/

### Related Standards
- WCAG Accessibility: https://www.w3.org/WAI/WCAG21/quickref/
- Mobile Touch Targets: https://web.dev/accessible-tap-targets/

## Getting Help

If you need clarification:
1. Check PROJECT_BRIEF.md for high-level context
2. Check README.md for user-facing documentation
3. Look at existing kata HTML files for examples
4. Test your changes thoroughly
5. Ask specific questions about karate terminology or technique details

## Notes on Karate Content

### Verify With User
If unsure about:
- Japanese terminology translations
- Technical details of techniques
- Nerve point locations
- Stance variations
- Common errors

**Always confirm with the user** - they practice Goju-Ryu and know the material.

### Content Accuracy Matters
This documentation is used for grading preparation. Incorrect technique descriptions could lead to:
- Failed gradings
- Injury from improper technique
- Confusion in training

When in doubt, mark content as "needs verification" and ask.

---

## Quick Start for Claude Code

```bash
# Start working on this project
cd bunkai-guide

# Review the structure
ls -la

# Read the brief
cat PROJECT_BRIEF.md

# Look at existing content
cat src/content/*.json  # If any exist

# Start development
# (No npm install needed - we use CDN!)
```

Remember: **Simplicity is key**. This project succeeds by being reliable, portable, and easy to use - not by being technically impressive.
