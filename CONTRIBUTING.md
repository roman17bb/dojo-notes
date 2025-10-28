# Contributing to Bunkai Documentation

Thank you for your interest in contributing to this project! This guide will help you get started.

## Ways to Contribute

### 1. Content Contributions
- Add new kata bunkai
- Improve existing descriptions
- Add technique details
- Translate terminology
- Fix errors or typos

### 2. Technical Contributions
- Improve HTML templates
- Enhance mobile responsiveness
- Add accessibility features
- Optimize performance
- Fix bugs

### 3. Documentation
- Improve README
- Add examples
- Create tutorials
- Document best practices

## Getting Started

### Prerequisites
- Basic understanding of HTML, CSS, and JavaScript
- Familiarity with Goju-Ryu karate (for content contributions)
- GitHub account

### Setup
```bash
# Fork the repository
# Clone your fork
git clone https://github.com/YOUR-USERNAME/bunkai-guide.git
cd bunkai-guide

# Create a branch
git checkout -b feature/your-feature-name

# Make your changes
# (See sections below)

# Test your changes
open docs/your-file.html

# Commit and push
git add .
git commit -m "Description of changes"
git push origin feature/your-feature-name

# Create a pull request on GitHub
```

## Content Guidelines

### Writing Bunkai Descriptions

#### Be Clear and Specific
✅ **Good:** "Step forward with left foot into Zenkutsu Dachi while executing Age Uke"
❌ **Bad:** "Do the block"

#### Use Consistent Terminology
- Always use Japanese terms with English translation
- Follow existing patterns in other kata files
- Example: "Opadgående parade (Age Uke)"

#### Structure Steps Logically
1. Starting position
2. Movement/footwork
3. Technique execution
4. Ending position

### JSON Content Format

Follow this structure exactly:

```json
{
  "kata": {
    "name": "Kata Name",
    "kanji": "漢字",
    "translation": "English translation",
    "level": "Kihon" // or "Kaishu" or "Kobudo"
  },
  "commonInfo": {
    "attackerStart": "Starting stance",
    "defenderStart": "Starting stance",
    "defaultDirection": "Outside" // or "Inside"
  },
  "bunkai": [
    {
      "number": 1,
      "title": "Descriptive title",
      "attack": {
        "description": "What the attacker does",
        "japanese": "Japanese term"
      },
      "defense": {
        "steps": [
          "Step 1",
          "Step 2",
          "Step 3"
        ]
      },
      "details": {
        "timing": "Timing notes",
        "distance": "Distance management",
        "commonErrors": ["Error 1", "Error 2"],
        "variations": ["Variation 1"],
        "application": "What this teaches"
      }
    }
  ]
}
```

### Accuracy Requirements

All bunkai content must be:
- Based on IOGKF/DOGKA standards
- Verified by qualified instructors
- Consistent with other kata in the system

**If you're unsure about any technique detail, mark it for review:**
```json
"notes": "NEEDS VERIFICATION: Exact target point unclear"
```

## Technical Guidelines

### HTML/CSS Standards

#### Mobile-First Design
- Test on small screens first
- Minimum 16px font size
- Touch targets minimum 44px
- Thumb-friendly navigation

#### Accessibility
- Semantic HTML elements
- Proper heading hierarchy
- Alt text for images
- Sufficient color contrast (WCAG AA)
- Keyboard navigation support

#### Single-File Architecture
All HTML files must:
- Be completely standalone
- Include all CSS inline or from CDN
- Embed all JavaScript inline
- Work offline after first load
- **Not use localStorage/sessionStorage**

### React Component Guidelines

```jsx
// ✅ Good: Functional component with hooks
function BunkaiSequence({ bunkai }) {
  const [expanded, setExpanded] = useState(false);
  
  return (
    <div className="bunkai-item">
      {/* Component content */}
    </div>
  );
}

// ❌ Bad: Using localStorage
function BunkaiSequence({ bunkai }) {
  const saved = localStorage.getItem('progress'); // DON'T DO THIS
  // ...
}
```

### Styling Conventions

```jsx
// Use Tailwind utility classes
<div className="bg-blue-50 p-4 rounded-lg shadow-sm">
  <h3 className="text-lg font-semibold text-blue-800 mb-2">
    Title
  </h3>
</div>

// Color coding
// Attacker: red tones (bg-red-50, text-red-800)
// Defender: blue tones (bg-blue-50, text-blue-800)
// Notes: gray tones (bg-gray-50, text-gray-700)
```

## Testing Your Changes

### Before Submitting

- [ ] HTML validates (use W3C validator)
- [ ] Works in Chrome, Firefox, Safari
- [ ] Works on mobile (iOS and Android)
- [ ] Works offline (disconnect and test)
- [ ] No console errors
- [ ] Touch interactions work properly
- [ ] Print preview looks reasonable
- [ ] File size under 500KB

### Testing Tools

```bash
# Local server for testing
python -m http.server 8000
# Visit: http://localhost:8000/docs/

# Validate JSON
node scripts/validate.js

# Check links
node scripts/check-links.js
```

### Manual Testing Checklist

1. **Offline Test**
   - Load page online first
   - Disconnect from internet
   - Refresh page - should still work

2. **Mobile Test**
   - Test on actual device (not just browser DevTools)
   - Try both portrait and landscape
   - Verify touch targets are easy to tap

3. **Content Test**
   - Verify all Japanese terms are correct
   - Check that techniques match source material
   - Ensure descriptions are clear

## Pull Request Process

### Before Creating PR

1. **Update documentation** if you changed anything significant
2. **Test thoroughly** (see Testing section)
3. **Follow commit message format:**
   ```
   type: Brief description

   Longer explanation if needed

   Fixes #issue-number
   ```

   Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### PR Title Format
```
[Type] Brief description

Examples:
[Content] Add Gekisai Dai Ni bunkai
[Fix] Correct Age Uke description in Saifa
[Docs] Update contributing guidelines
```

### PR Description Template
```markdown
## Changes
- List your changes

## Type of Change
- [ ] New kata content
- [ ] Bug fix
- [ ] Documentation update
- [ ] Technical improvement

## Testing
- [ ] Tested in Chrome/Firefox/Safari
- [ ] Tested on mobile device
- [ ] Tested offline
- [ ] No console errors

## Screenshots (if applicable)
[Add screenshots of visual changes]

## Notes
Any additional context or notes
```

### Review Process

1. Maintainer reviews your PR
2. May request changes
3. You make requested changes
4. Once approved, PR is merged

## Code of Conduct

### Be Respectful
- Treat all contributors with respect
- Welcome newcomers
- Be open to feedback
- Assume good intentions

### Focus on Quality
- Accuracy matters (this is training material)
- Simple is better than complex
- User experience comes first
- Test before submitting

### Communication
- Use clear, descriptive commit messages
- Explain your reasoning in PRs
- Ask questions if unclear
- Provide constructive feedback

## Questions or Problems?

### Getting Help
- **Bug reports:** [Open an issue](../../issues)
- **Feature ideas:** [Start a discussion](../../discussions)
- **Questions:** Check existing issues or start a discussion
- **Security issues:** Email maintainer directly (don't open public issue)

### Useful Resources
- [PROJECT_BRIEF.md](PROJECT_BRIEF.md) - Comprehensive project overview
- [CLAUDE.md](CLAUDE.md) - Technical details and patterns
- [FOLDER_STRUCTURE.md](FOLDER_STRUCTURE.md) - Repository organization
- [IOGKF Bunkai Source](https://www.iogkf.dk/bunkai/) - Original content

## Recognition

Contributors will be:
- Listed in project README
- Credited in commit history
- Appreciated for their time and effort!

---

**Thank you for contributing to making karate training materials more accessible!** 🥋
