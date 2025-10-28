# Bunkai Documentation Project Brief

## Project Overview
A modern, interactive web-based documentation system for Goju-Ryu karate bunkai (kata applications). The project aims to transform traditional text-based bunkai descriptions into an accessible, easy-to-navigate digital format with expandable details and technical notes.

## Primary Goals

### 1. Improve Readability
- Transform dense tabular bunkai descriptions into clean, scannable format
- Use clear visual hierarchy with headers, numbered steps, and whitespace
- Make information easy to find and reference during training

### 2. Progressive Disclosure
- Implement expandable sections for technique details, stances, and nerve points
- Allow users to access basic information quickly while keeping detailed explanations available
- Support both quick reference and deep study needs

### 3. Accessibility & Portability
- Work offline without internet connection
- Function in restricted environments (no browser storage required)
- Mobile-responsive for use on phones/tablets at the dojo
- Single-file architecture for easy sharing and deployment

### 4. Educational Enhancement
- Provide contextual footnotes for Japanese terminology
- Include detailed technique descriptions
- Document common mistakes and variations
- Support multiple learning styles (quick reference vs. detailed study)

## Target Audience

### Primary Users
- Goju-Ryu practitioners studying for gradings (especially DOGKA system)
- Instructors preparing lesson plans
- Students reviewing bunkai between classes

### User Scenarios
1. **Pre-grading study**: Student needs to review all bunkai for their belt level
2. **Dojo reference**: Instructor pulls up bunkai details on phone during class
3. **Home practice**: Practitioner reviews technique details offline
4. **Learning Japanese terms**: Student expands technical terminology sections

## Content Structure

### Source Material
- IOGKF Denmark (DOGKA) bunkai standards from https://www.iogkf.dk/bunkai/
- Covers kata from Gekisai Dai Ichi through advanced kata
- Includes attacker (Semete) and defender (Ukete) roles
- References specific nerve points (Ganka, Jinchu, Denko)

### Information Hierarchy
1. **Kata level**: Each kata is a separate document
2. **Basic information**: Roles, starting positions, general rules
3. **Common elements**: Stances, techniques, nerve points (expandable)
4. **Individual bunkai**: Numbered sequences with attack/defense
5. **Detailed notes**: Expandable sections per bunkai with timing, distances, variations, common errors

## Technical Requirements

### Architecture
- **Single HTML files** that work completely offline
- **React 18** from CDN for interactive components
- **Tailwind CSS** from CDN for styling
- **No localStorage/sessionStorage** (restricted environment compatibility)
- All content embedded in the HTML file

### Functionality
- Expandable `<details>` sections for progressive disclosure
- Mobile-responsive design (works on phones/tablets)
- Print-friendly formatting option
- Fast load times (minimal dependencies)
- Works in all modern browsers

### Constraints
- Cannot use backend/database
- Cannot use browser storage APIs
- Must work without build process
- Should function without JavaScript (basic content visible)

## Success Criteria

### User Experience
- Users can find specific bunkai in under 10 seconds
- Technical terms are explained within one click
- Works smoothly on mobile devices
- Readable in both bright dojo lighting and dim home environments

### Technical
- Each HTML file under 500KB for fast loading
- Works offline 100% of the time
- No console errors or warnings
- Accessible (WCAG AA minimum)

### Content
- All kata bunkai from DOGKA standards documented
- Japanese terms consistently translated and explained
- Clear visual distinction between sections
- Easy to maintain and update

## Future Enhancements (Out of Scope for v1)
- Video demonstrations linked to bunkai
- Printable PDF generation
- Search across multiple kata
- Interactive diagrams showing movement
- Multiple language support (Danish/English toggle)

## Project Timeline
- **Phase 1**: Single kata prototype (Gekisai Dai Ichi)
- **Phase 2**: Template refinement based on feedback
- **Phase 3**: Complete all basic kata (Gekisai, Saifa, Seiyunchin)
- **Phase 4**: Advanced kata and polish

## Repository Structure
See folder structure documentation for complete organization of code, content, and documentation.

## References
- Source content: https://www.iogkf.dk/bunkai/
- Organization: IOGKF (International Okinawan Goju-Ryu Karate-Do Federation)
- Regional branch: DOGKA (Denmark)
