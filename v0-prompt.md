# V0 Prompt: Tailwind Next.js Starter Blog

Create a modern, feature-rich blog template using Next.js 15 (App Router) and Tailwind CSS v4.

## Core Features

### Pages Required
1. **Home Page** - Hero section + blog post list with pagination
2. **Blog Post Page** - Full article with sidebar, TOC, author info, comments
3. **Tags Page** - All tags with post counts, filterable posts by tag
4. **Projects Page** - Grid of project cards
5. **About Page** - Author bio and social links

### Header Component
- Logo/site title on left
- Nav menu: Blog, Tags, Projects, About
- Search button (⌘K shortcut)
- Theme toggle (light/dark)
- Responsive hamburger menu for mobile

### Footer Component
- Social media icons (GitHub, Twitter, LinkedIn, Email)
- Newsletter signup form with email input
- Copyright text

### Blog Post Features
- MDX/Markdown content support
- Frontmatter metadata (title, date, tags, summary, authors)
- Syntax highlighted code blocks with copy button
- Reading time estimate
- Table of contents (auto-generated from headings)
- Author card with avatar and social links
- Tags display
- Publication and last modified dates
- Image optimization (for images within blog content only, NOT featured images)
- GitHub-style alerts/callouts
- Math equation support (KaTeX style)
- Comments section (Giscus/GitHub discussions style)
- Scroll to top button
- Related posts suggestions

### Blog Post List
Each post card should show (NO IMAGES):
- Date (left column on desktop)
- Title (large, bold, clickable)
- Tags as pills below title
- Summary/excerpt text
- "Read more →" link with arrow

**IMPORTANT: No featured images, no thumbnails, no hero images for blog posts - text only!**

### Search
- Command palette overlay (⌘K trigger)
- Fuzzy search through blog posts
- Search by title, tags, content
- Keyboard navigation
- Dark/light theme aware

### Theme System
- Light and dark mode
- System preference detection
- Manual toggle switch (sun/moon icon)
- Smooth transitions
- Persistent via localStorage
- Theme-aware components (code blocks, images, cards)

### Blog Post Layout
```
┌─────────────────────────────────────────────┐
│              Article Title                   │
│         Author • Date • Reading Time         │
├──────┬──────────────────────┬────────────────┤
│ TOC  │  Article Content     │  Author Info   │
│ -h1  │  Markdown content    │  [Avatar]      │
│ -h2  │  Code blocks         │  Name          │
│ -h3  │  Images              │  @handle       │
│      │  Typography          │                │
│      │                      │  Tags: [....]  │
│      │                      │  Date info     │
└──────┴──────────────────────┴────────────────┘
│              Comments Section                │
└─────────────────────────────────────────────┘
```

### Design Specifications

**Color Palette:**
- Light mode: White bg, dark gray text (#1f2937), blue/purple accents
- Dark mode: Dark bg (#0f172a), light gray text (#e2e8f0), lighter accents
- Code blocks: Light theme (GitHub), Dark theme (Night Owl/Dracula)

**Typography:**
- Headings: Bold, generous spacing
- Body: 16-18px, 1.7 line height
- Code: Monospace (Fira Code/JetBrains Mono)
- Meta info: 14px, muted color

**Spacing:**
- Generous whitespace
- Content max-width: 65ch for readability
- Card spacing: 2rem gap in grids

**Components:**
- Rounded corners (0.5rem)
- Subtle shadows on cards
- Hover effects on interactive elements
- Smooth transitions (200-300ms)

### Project Card Component
```
┌─────────────────────┐
│                     │
│   [Placeholder or   │
│    simple icon]     │
│                     │
├─────────────────────┤
│ Project Title       │
│                     │
│ Description text    │
│ about the project   │
│                     │
│ Link →              │
└─────────────────────┘
```
Note: Projects can have images/icons, but blog posts should NOT have featured images.

### Technical Requirements
- Next.js 15 App Router
- Tailwind CSS v4
- TypeScript
- Responsive design (mobile-first)
- Accessibility (ARIA, keyboard nav, semantic HTML)
- SEO optimized (meta tags, Open Graph)
- Performance optimized (image optimization, code splitting)

### Interactive Elements
- Smooth page transitions
- Hover states on cards and links
- Animated theme toggle
- Loading states for forms
- Copy button on code blocks
- Expandable mobile menu
- Sticky table of contents

### Newsletter Form
- Email input with validation
- Submit button
- Success/error states
- Integration-ready design
- Responsive layout

### Comments Section
- GitHub Discussions style
- Reaction emojis support
- Nested replies visualization
- Theme-aware styling
- Load on demand

### Search Overlay
```
┌─────────────────────────────────┐
│ ⌘K  Search posts...         ✕  │
├─────────────────────────────────┤
│ 🔍 Recent Posts                 │
│                                 │
│ → Post Title 1                  │
│   Brief description             │
│                                 │
│ → Post Title 2                  │
│   Brief description             │
│                                 │
│ → Post Title 3                  │
│   Brief description             │
└─────────────────────────────────┘
```

### Additional Features
- Pagination for blog list (Next/Previous)
- Tag pills (clickable, colored)
- Social share buttons
- RSS feed ready
- Sitemap structure
- 404 page design
- Loading skeletons
- Toast notifications for forms

Build this as a complete, production-ready blog template with clean, maintainable code and proper component organization.
