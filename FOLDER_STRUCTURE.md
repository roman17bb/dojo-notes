# Folder Structure

Complete repository organization for the Bunkai Documentation project.

## Overview Tree

```
bunkai-guide/
│
├── README.md                    # Main documentation
├── PROJECT_BRIEF.md             # Detailed project overview
├── CLAUDE.md                    # AI assistant instructions
├── CONTRIBUTING.md              # Contribution guidelines
├── LICENSE                      # Project license
├── .gitignore                   # Git ignore rules
│
├── docs/                        # 📄 Published HTML files (GitHub Pages)
│   ├── index.html              # Landing page with kata listing
│   ├── gekisai-dai-ichi.html   # Individual kata pages
│   ├── gekisai-dai-ni.html
│   ├── saifa.html
│   ├── seiyunchin.html
│   ├── shisochin.html
│   ├── sanseru.html
│   ├── sepai.html
│   ├── kururunfa.html
│   ├── seisan.html
│   └── suparinpei.html
│
├── src/                         # 🔧 Source files and templates
│   │
│   ├── templates/               # HTML templates
│   │   ├── kata-template.html  # Base template for kata pages
│   │   └── index-template.html # Landing page template
│   │
│   ├── content/                 # Structured bunkai content (JSON)
│   │   ├── README.md           # Content format documentation
│   │   ├── gekisai-dai-ichi.json
│   │   ├── gekisai-dai-ni.json
│   │   ├── saifa.json
│   │   ├── seiyunchin.json
│   │   ├── shisochin.json
│   │   ├── sanseru.json
│   │   ├── sepai.json
│   │   ├── kururunfa.json
│   │   ├── seisan.json
│   │   └── suparinpei.json
│   │
│   └── common/                  # Shared definitions
│       ├── stances.json        # Common stance descriptions
│       ├── techniques.json     # Common technique descriptions
│       ├── nerve-points.json   # Nerve point explanations
│       └── terminology.json    # General Japanese terms
│
├── scripts/                     # 🛠️ Build and utility scripts
│   ├── build.js                # Generate HTML from templates + content
│   ├── validate.js             # Validate content structure
│   ├── check-links.js          # Verify internal links
│   └── README.md               # Scripts documentation
│
├── assets/                      # 📁 Static resources (optional)
│   ├── images/                 # Diagrams, photos
│   │   ├── stances/
│   │   ├── techniques/
│   │   └── kata-diagrams/
│   │
│   └── styles/                  # Additional CSS (if needed)
│       └── print.css           # Print-specific styles
│
├── tests/                       # 🧪 Testing files
│   ├── content-validation.test.js
│   ├── html-validation.test.js
│   └── accessibility.test.js
│
└── docs-dev/                    # 📚 Development documentation
    ├── design-decisions.md     # Architecture decisions
    ├── content-guidelines.md   # How to write bunkai content
    └── style-guide.md          # HTML/CSS conventions
```

## Directory Details

### `/` (Root)
Core documentation and configuration files that every contributor should read.

**Files:**
- `README.md` - User-facing project documentation
- `PROJECT_BRIEF.md` - Comprehensive project overview
- `CLAUDE.md` - Instructions for AI assistants
- `CONTRIBUTING.md` - How to contribute
- `LICENSE` - Legal terms
- `.gitignore` - Files to exclude from git

### `/docs/` - Published Site
**Purpose:** Contains the final, deployable HTML files for GitHub Pages

**Characteristics:**
- Each file is completely standalone
- No external dependencies (except CDN)
- Ready to use offline after first load
- This folder is the GitHub Pages source

**Files:**
```
docs/
├── index.html              # Main landing page
│                          # - Lists all kata
│                          # - Brief project intro
│                          # - Navigation to kata pages
│
└── [kata-name].html       # Individual kata pages
                           # - Complete bunkai for one kata
                           # - All content embedded
                           # - Interactive components
```

**Naming Convention:** 
- Use lowercase
- Separate words with hyphens
- Match kata romanji names
- Examples: `gekisai-dai-ichi.html`, `saifa.html`

### `/src/` - Source Files
**Purpose:** Editable source content and templates before build

#### `/src/templates/`
HTML templates with placeholders for dynamic content.

```html
<!-- kata-template.html structure -->
<!DOCTYPE html>
<html lang="da">
<head>
  <title>{{KATA_NAME}} - Bunkai</title>
  <!-- CDN links -->
</head>
<body>
  <!-- Navigation -->
  <header>{{NAVIGATION}}</header>
  
  <!-- Content area with placeholders -->
  <main>
    <h1>{{KATA_NAME}}</h1>
    {{BUNKAI_CONTENT}}
  </main>
  
  <!-- Footer -->
  <footer>{{FOOTER}}</footer>
  
  <!-- Inline JavaScript -->
  <script type="text/babel">
    // React components here
  </script>
</body>
</html>
```

#### `/src/content/`
JSON files containing structured bunkai data.

**Example structure:**
```json
{
  "kata": {
    "name": "Gekisai Dai Ichi",
    "kanji": "撃砕",
    "translation": "Attack and Destroy No. 1",
    "level": "Kihon"
  },
  "commonInfo": {
    "attackerStart": "Zenkutsu dachi",
    "defenderStart": "Heiko dachi",
    "defaultDirection": "Outside",
    "notes": [
      "Multiple techniques separated by hyphen",
      "Same-hand techniques separated by slash"
    ]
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
          "Counter strike in Han Zenkutsu Dachi (Jodan Oi Zuki)"
        ]
      },
      "details": {
        "timing": "Taisabaki and Age Uke execute simultaneously",
        "distance": "Step creates proper counter-strike range",
        "commonErrors": [
          "Moving too late",
          "Insufficient hip rotation in block",
          "Poor balance in final stance"
        ],
        "variations": [
          "Can use Gyaku Zuki instead of Oi Zuki",
          "Advanced: Add immediate combination"
        ],
        "application": "Teaches basic timing of evasion and block"
      }
    }
  ]
}
```

#### `/src/common/`
Reusable definitions referenced across multiple kata.

**Files:**

**`stances.json`**
```json
{
  "heiko-dachi": {
    "name": "Heiko Dachi",
    "translation": "Parallel Stance",
    "description": "Natural stance with feet hip-width apart, toes forward",
    "keyPoints": [
      "Weight 50/50",
      "Knees slightly bent",
      "Shoulders relaxed"
    ]
  }
}
```

**`techniques.json`**
```json
{
  "age-uke": {
    "name": "Age Uke",
    "type": "block",
    "target": "head",
    "translation": "Rising Block",
    "description": "Forearm rises in arc to deflect attacks from the head",
    "keyPoints": [
      "Elbow protects centerline",
      "Arm finishes at 45° above head",
      "Hip rotation generates power"
    ]
  }
}
```

**`nerve-points.json`**
```json
{
  "ganka": {
    "name": "Ganka",
    "location": "Front of ribs at solar plexus level, in nipple line",
    "description": "Vulnerable point on anterior rib cage",
    "effects": "Diaphragm spasm, difficulty breathing"
  }
}
```

**`terminology.json`**
```json
{
  "semete": {
    "term": "Semete",
    "kanji": "攻め手",
    "translation": "Attacker",
    "usage": "The person initiating the attack in bunkai practice"
  }
}
```

### `/scripts/` - Build Scripts
**Purpose:** Automate HTML generation and validation

**Files:**

**`build.js`** - Main build script
```javascript
// Reads JSON content + HTML templates
// Generates complete HTML files in /docs/
// Usage: node scripts/build.js
```

**`validate.js`** - Content validation
```javascript
// Checks JSON structure
// Verifies required fields
// Reports missing or malformed data
// Usage: node scripts/validate.js
```

**`check-links.js`** - Link checker
```javascript
// Verifies internal links work
// Checks footnote references
// Reports broken links
// Usage: node scripts/check-links.js
```

### `/assets/` - Optional Resources
**Purpose:** Images and additional styles (may not be needed initially)

**Structure:**
```
assets/
├── images/
│   ├── stances/           # Stance demonstration photos
│   ├── techniques/        # Technique photos/diagrams
│   └── kata-diagrams/     # Embusen (kata patterns)
│
└── styles/
    └── print.css          # Print-optimized styles
```

**Note:** Keep minimal - single-file approach means images should be:
- Base64 encoded inline, OR
- Loaded from CDN, OR
- Linked but work is graceful without them

### `/tests/` - Testing
**Purpose:** Automated testing for content and HTML quality

**Files:**
- `content-validation.test.js` - Verify JSON structure
- `html-validation.test.js` - Check HTML validity
- `accessibility.test.js` - WCAG compliance checks

### `/docs-dev/` - Developer Documentation
**Purpose:** Additional documentation for developers

**Files:**
- `design-decisions.md` - Why we made certain choices
- `content-guidelines.md` - How to write good bunkai descriptions
- `style-guide.md` - HTML/CSS conventions

## File Naming Conventions

### HTML Files (in `/docs/`)
- **Pattern:** `[kata-name].html`
- **Style:** lowercase, hyphen-separated
- **Examples:**
  - `gekisai-dai-ichi.html` ✅
  - `Gekisai-Dai-Ichi.html` ❌
  - `gekisai_dai_ichi.html` ❌

### JSON Files (in `/src/content/`)
- **Pattern:** `[kata-name].json`
- **Style:** lowercase, hyphen-separated (same as HTML)
- **Examples:**
  - `saifa.json` ✅
  - `Saifa.json` ❌

### Common Definitions (in `/src/common/`)
- **Pattern:** `[category].json`
- **Style:** lowercase, hyphen-separated
- **Examples:**
  - `nerve-points.json` ✅
  - `nervePoints.json` ❌

## Build Process Flow

```
┌─────────────────┐
│ src/content/    │
│  kata.json      │──┐
└─────────────────┘  │
                     │
┌─────────────────┐  │    ┌──────────────┐
│ src/common/     │  ├───▶│ build.js     │
│  definitions    │──┘    └──────────────┘
└─────────────────┘            │
                               │
┌─────────────────┐            │
│ src/templates/  │            │
│  template.html  │────────────┘
└─────────────────┘            │
                               │
                               ▼
                    ┌──────────────────┐
                    │ docs/            │
                    │  kata.html       │
                    │  (Complete file) │
                    └──────────────────┘
```

## Git Workflow

### What to Commit
- ✅ All files in `/src/`
- ✅ Documentation files (README, etc.)
- ✅ Scripts in `/scripts/`
- ✅ Built files in `/docs/` (for GitHub Pages)

### What to Ignore
```gitignore
# Dependencies (if we add build tools later)
node_modules/
package-lock.json

# OS files
.DS_Store
Thumbs.db

# Editor files
.vscode/
.idea/
*.swp
*.swo

# Temporary files
*.tmp
*.bak
~*

# Testing output
coverage/
.nyc_output/
```

## Deployment

### GitHub Pages Setup
1. Enable GitHub Pages in repository settings
2. Set source to `main` branch, `/docs` folder
3. Pages automatically serve `docs/index.html`
4. Site available at: `https://username.github.io/bunkai-guide/`

### Manual Deployment
1. Copy any HTML file from `/docs/`
2. Share via email, USB, cloud storage, etc.
3. Recipient opens in browser - works immediately

---

## Quick Reference

### Starting Development
```bash
cd bunkai-guide
tree -L 2  # View structure
```

### Building HTML
```bash
node scripts/build.js
# or
npm run build  # If package.json added
```

### Validating Content
```bash
node scripts/validate.js
```

### Testing Locally
```bash
# Simple: Just open in browser
open docs/gekisai-dai-ichi.html

# Or use a local server
python -m http.server 8000
# Visit: http://localhost:8000/docs/
```

---

**Note:** This structure prioritizes simplicity and portability. Every file in `/docs/` is production-ready and works standalone.
