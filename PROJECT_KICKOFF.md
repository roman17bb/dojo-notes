# 🥋 Bunkai Guide - Project Kickoff Package

**Project Name:** Bunkai Documentation  
**Repository Name Suggestion:** `bunkai-guide` or `goju-bunkai`  
**Purpose:** Interactive, offline-ready documentation for Goju-Ryu karate bunkai

---

## 📦 What You Have

This package includes everything needed to start your bunkai documentation project:

### Core Documentation
1. **PROJECT_BRIEF.md** - Complete project overview and goals
2. **README.md** - User-facing project documentation  
3. **CLAUDE.md** - Instructions for Claude Code or AI assistants
4. **CONTRIBUTING.md** - Contribution guidelines
5. **FOLDER_STRUCTURE.md** - Complete repository organization
6. **gitignore** - Git ignore rules (rename to `.gitignore`)

---

## 🚀 Quick Start Guide

### Step 1: Create GitHub Repository
```bash
# On GitHub.com
1. Click "New repository"
2. Name: bunkai-guide (or your preferred name)
3. Description: "Interactive Goju-Ryu bunkai documentation"
4. Public repository
5. DO NOT initialize with README (we have our own)
6. Create repository
```

### Step 2: Set Up Local Repository
```bash
# On your computer
mkdir bunkai-guide
cd bunkai-guide

# Copy the files from this package into the folder

# Initialize git
git init
git add .
git commit -m "Initial project setup"

# Connect to GitHub
git remote add origin https://github.com/YOUR-USERNAME/bunkai-guide.git
git branch -M main
git push -u origin main
```

### Step 3: Create Folder Structure
```bash
# Create the directory structure
mkdir -p docs
mkdir -p src/templates
mkdir -p src/content
mkdir -p src/common
mkdir -p scripts
mkdir -p assets/images
mkdir -p tests
mkdir -p docs-dev

# Create placeholder READMEs
echo "# Source Content" > src/content/README.md
echo "# Build Scripts" > scripts/README.md
```

### Step 4: Enable GitHub Pages
```bash
# On GitHub.com
1. Go to repository Settings
2. Navigate to "Pages" (left sidebar)
3. Source: Deploy from a branch
4. Branch: main
5. Folder: /docs
6. Save

Your site will be available at:
https://YOUR-USERNAME.github.io/bunkai-guide/
```

### Step 5: Start with Claude Code
```bash
# In your project directory
# Start Claude Code and provide context:

# "I'm starting work on the bunkai-guide project. 
# Please read the CLAUDE.md file to understand the 
# project structure and technical requirements.
# 
# Let's start by creating the first kata HTML file
# for Gekisai Dai Ichi based on the content from
# https://www.iogkf.dk/bunkai/"
```

---

## 📋 Next Steps

### Immediate Tasks

1. **Create Initial Template** (Priority 1)
   - [ ] Design `src/templates/kata-template.html`
   - [ ] Include React 18 and Tailwind CSS from CDN
   - [ ] Add expandable sections structure
   - [ ] Test offline functionality

2. **Build First Kata** (Priority 1)
   - [ ] Extract Gekisai Dai Ichi content from IOGKF site
   - [ ] Structure as JSON in `src/content/gekisai-dai-ichi.json`
   - [ ] Generate first HTML file
   - [ ] Test on mobile device

3. **Create Common Definitions** (Priority 2)
   - [ ] `src/common/stances.json`
   - [ ] `src/common/techniques.json`
   - [ ] `src/common/nerve-points.json`

4. **Build System** (Priority 2)
   - [ ] Create `scripts/build.js` to generate HTML
   - [ ] Add validation script
   - [ ] Document build process

### Week 1 Goals
- ✅ Project setup complete
- 🎯 First kata (Gekisai Dai Ichi) fully documented
- 🎯 Template working and tested
- 🎯 Mobile-responsive and offline-ready

### Week 2-4 Goals
- 🎯 All basic kata documented (Gekisai Dai Ni, Saifa, etc.)
- 🎯 Common definitions complete
- 🎯 Landing page (index.html) created
- 🎯 Feedback from karate practitioners

---

## 🎨 Design Principles

### Remember These Core Values

**1. Offline First**
Every file must work without internet. Test by:
- Loading page online
- Disconnecting internet
- Refreshing page - should still work perfectly

**2. Mobile-Friendly**
Most users will access this on phones at the dojo:
- Large touch targets (44px minimum)
- Readable text (16px minimum)
- Works in portrait and landscape
- Fast loading

**3. No Storage APIs**
Never use localStorage or sessionStorage:
- Some browsers block it
- Privacy mode breaks it
- Not needed for this project
- Use React state instead

**4. Single-File Architecture**
Each HTML file is complete and standalone:
- All CSS inline or from CDN
- All JavaScript inline
- All content embedded
- Can be shared via email/USB

**5. Progressive Disclosure**
Help users find what they need quickly:
- Basic info always visible
- Details in expandable sections
- Clear visual hierarchy
- Scannable format

---

## 🛠️ Technical Stack

```html
<!DOCTYPE html>
<html lang="da">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kata Name - Bunkai</title>
  
  <!-- Tailwind CSS from CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <!-- Content here -->
  
  <!-- React 18 from CDN -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  
  <!-- Babel for JSX (development only) -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  
  <!-- Your React components -->
  <script type="text/babel">
    // React code here
  </script>
</body>
</html>
```

---

## 📚 Key Resources

### Documentation in This Package
- `PROJECT_BRIEF.md` - Why and how this project works
- `CLAUDE.md` - Complete technical guide for development
- `FOLDER_STRUCTURE.md` - Every folder and file explained
- `README.md` - User-facing documentation
- `CONTRIBUTING.md` - How others can help

### External Resources
- **Source Content:** https://www.iogkf.dk/bunkai/
- **React Documentation:** https://react.dev/
- **Tailwind Documentation:** https://tailwindcss.com/docs
- **HTML Details Element:** https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details

---

## 🎯 Success Metrics

You'll know this project is successful when:

### User Experience
- ✅ Students can find any bunkai in under 10 seconds
- ✅ Works perfectly on mobile phones
- ✅ Accessible offline at the dojo
- ✅ Japanese terms clearly explained
- ✅ Easy to print for study

### Technical Quality
- ✅ All HTML validates
- ✅ No console errors
- ✅ Fast loading (< 1 second)
- ✅ Works in all modern browsers
- ✅ Truly offline (test with airplane mode)

### Content Quality
- ✅ All DOGKA standard bunkai documented
- ✅ Descriptions are clear and accurate
- ✅ Terminology consistent
- ✅ Details include timing, distance, common errors

---

## 💡 Tips for Success

### Content Development
1. Start with one kata completely before moving to next
2. Get feedback from instructors early
3. Test with actual students
4. Keep descriptions clear and concise
5. Include "why" not just "what"

### Technical Development
1. Test offline constantly
2. Test on real mobile devices (not just DevTools)
3. Keep it simple - resist over-engineering
4. Profile file sizes - keep under 500KB
5. Progressive enhancement - works without JavaScript

### Project Management
1. Use GitHub Issues for tracking
2. Small, frequent commits
3. Test before pushing
4. Document decisions (in docs-dev/)
5. Celebrate milestones!

---

## 🤝 Getting Help

### If You're Stuck

**Content Questions:**
- Check the original IOGKF source
- Consult your karate instructor
- Ask in the community

**Technical Questions:**
- Read CLAUDE.md for detailed guidance
- Check existing HTML files for examples
- Start a GitHub Discussion
- Use Claude Code for assistance

**Project Direction:**
- Review PROJECT_BRIEF.md
- Check if it serves users' needs
- Get feedback from practitioners

---

## 📝 Notes for Claude Code

When starting work with Claude Code:

```
"Hi! I'm working on the bunkai-guide project. Please:

1. Read CLAUDE.md for complete context
2. Read PROJECT_BRIEF.md for project goals
3. Check FOLDER_STRUCTURE.md for organization

I'd like to start by creating the first kata template
for Gekisai Dai Ichi. The source content is at
https://www.iogkf.dk/bunkai/ 

Remember:
- Single HTML file with everything embedded
- React 18 + Tailwind from CDN
- No localStorage/sessionStorage
- Mobile-first, offline-ready

Let's build the template first, then we can populate
it with the actual bunkai content."
```

---

## ✅ Pre-Launch Checklist

Before considering the project "launched":

- [ ] README.md reviewed and accurate
- [ ] First kata completely documented
- [ ] Template tested on 3+ devices
- [ ] Offline functionality verified
- [ ] GitHub Pages enabled and working
- [ ] Feedback from at least 2 karate practitioners
- [ ] All links working
- [ ] Print layout acceptable
- [ ] License chosen and added

---

## 🎉 You're Ready!

Everything you need is in this package. The project structure is clear, the technical approach is defined, and the goals are specific.

**Remember:** Start small, iterate quickly, and get feedback early. Your first kata doesn't have to be perfect - it just needs to work and help people train.

Good luck with the project! 🥋

---

**Questions?** All the answers are in the documentation files. Read through them in this order:
1. PROJECT_BRIEF.md (the "why")
2. FOLDER_STRUCTURE.md (the "where")  
3. CLAUDE.md (the "how")
4. README.md (the user perspective)
5. CONTRIBUTING.md (how others can help)
