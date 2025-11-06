# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static website showcasing an academic project about water scarcity in Iztapalapa, Mexico City. The project is part of the Prepa en Línea SEP (online high school) program by María del Rocío García Alvarado.

## Architecture

The website is built with vanilla HTML, CSS, and JavaScript:

- **index.html**: Main HTML structure with semantic sections (hero, project, resources, author, footer)
- **styles.css**: Modern CSS with CSS Grid, Flexbox, animations, and responsive design
- **script.js**: Interactive features including smooth scrolling, intersection observers for animations, and responsive behavior

### Key Design Patterns

- **Responsive Grid Layout**: Using CSS Grid for resources cards and content sections
- **Intersection Observer API**: For scroll-triggered animations on cards and stats
- **CSS Custom Properties**: All colors and design tokens defined in `:root` for easy theming
- **Mobile-First Responsive**: Breakpoint at 768px for tablet/mobile layouts

## Running the Website

Since this is a static website, you can open it directly:

```bash
# Option 1: Open directly in browser
open index.html

# Option 2: Use Python's HTTP server
python3 -m http.server 8000

# Option 3: Use Node's http-server (if installed)
npx http-server -p 8000
```

Then navigate to `http://localhost:8000`

## Document Structure

The project includes academic documents in the root directory:
- PDF files: Research and planning documents
- DOCX files: Activity documents and course materials
- PPTX files: Project presentations

All documents are linked from the "Recursos" section of the website for easy download.

## Styling System

### Color Scheme
- Primary: `#2563eb` (blue)
- Secondary: `#7c3aed` (purple)
- Accent: `#06b6d4` (cyan)

### Key Components
- `.recurso-card`: Resource cards with hover effects and download buttons
- `.hero`: Full-width hero section with gradient overlay
- `.section-header`: Consistent section titles with decorative divider
- `.autora-info`: Author information card with avatar and details

## JavaScript Features

The `script.js` file implements several interactive features:

- **Smooth Scrolling**: Anchor links scroll smoothly with header offset compensation (70px)
- **Scroll-based Animations**: Intersection Observer triggers fade-in animations for `.recurso-card` and `.highlight-item` elements
- **Header Shadow Effect**: Dynamic box-shadow on header when scrolled past 100px
- **Button Press Animations**: Scale animation feedback on button clicks
- **Stats Counter**: Animated number counting for `.stat-item` elements (if numeric)
- **Mobile Menu**: Auto-generated hamburger menu for screens ≤768px

## Making Changes

### Adding New Resources
To add a new resource card, copy the `.recurso-card` structure in the "Recursos" section and update:
- Icon emoji in `.recurso-icon`
- Title in `h3`
- Description in `p`
- File type and size in `.recurso-meta`
- Download link href in `.btn-download`

Note: New `.recurso-card` elements will automatically get scroll-triggered fade-in animations via the Intersection Observer.

### Modifying Colors
Update CSS custom properties in `:root` at the top of `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    --accent-color: #06b6d4;
    --text-dark: #1e293b;
    --text-light: #64748b;
    --bg-light: #f8fafc;
    --bg-white: #ffffff;
}
```

### Adding Sections
Follow the existing section structure:
```html
<section id="section-name" class="section-class">
    <div class="container">
        <div class="section-header">
            <h2>Title</h2>
            <div class="divider"></div>
        </div>
        <!-- content -->
    </div>
</section>
```

## Important Notes

- **No Build Process**: This is a static site with no build step, bundler, or dependencies
- **Document Files**: PDF, DOCX, and PPTX files in the root are academic materials and should not be modified
- **Navigation Links**: All internal links use `#` anchors that correspond to section IDs (inicio, proyecto, recursos, autora)
