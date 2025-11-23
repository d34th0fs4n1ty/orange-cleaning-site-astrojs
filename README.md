# Virginia Cleaning Company Website

A modern, professional static website built with Astro.js featuring a dark theme with earthy tones and chalky orange highlights. Designed for a cleaning company serving Virginia.

## Features

- **Dark Theme Design**: Earthy dark tones with chalky orange (#E67E22) accent colors
- **Fully Responsive**: Mobile-first design that works on all devices
- **SEO Optimized**: Proper meta tags, semantic HTML, and structured content
- **Accessible**: WCAG compliant with proper ARIA labels and keyboard navigation
- **Fast Performance**: Static site generation for optimal loading speeds
- **Modular Components**: Reusable Astro components for easy maintenance

## Project Structure

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Header.astro        # Navigation header with mobile menu
│   │   ├── Hero.astro          # Landing hero section
│   │   ├── Services.astro      # Services showcase
│   │   ├── Pricing.astro       # Transparent pricing tables
│   │   ├── Guarantee.astro     # Quality guarantee section
│   │   ├── About.astro         # About the company
│   │   ├── Contact.astro       # Contact form and info
│   │   └── Footer.astro        # Site footer
│   ├── layouts/
│   │   └── Layout.astro        # Main layout with global styles
│   ├── pages/
│   │   └── index.astro         # Main landing page
│   └── CLAUDE.md               # Development instructions
├── package.json
└── README.md
```

## Commands

All commands are run from the root of the project:

| Command | Action |
| :------------------------ | :----------------------------------------------- |
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server at `localhost:4321` |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview production build locally |

## Setup Instructions

1. **Install Dependencies** (if not already installed):
   ```bash
   npm install
   ```

2. **Start Development Server**:
   ```bash
   npm run dev
   ```
   The site will be available at `http://localhost:4321`

3. **Build for Production**:
   ```bash
   npm run build
   ```
   The static files will be generated in the `dist/` directory.

## Customization Guide

### Replace Placeholder Content

The website uses generic placeholders that should be replaced with actual company information:

#### 1. Company Name
Replace `[Company Name]` throughout the site:
- `src/layouts/Layout.astro` (line 23, 8, 9)
- `src/components/Header.astro` (line 7)
- `src/components/About.astro` (line 12)
- `src/components/Footer.astro` (line 7, 42)
- `src/components/Guarantee.astro` (line 65)
- `src/pages/index.astro` (line 15)

#### 2. Contact Information
Update contact details in:
- `src/components/Contact.astro`:
  - Phone: Line 18 (replace `(555) 555-1234`)
  - Email: Line 28 (replace `info@cleaningcompany.com`)
- `src/components/Footer.astro`:
  - Phone: Line 14
  - Email: Line 15

#### 3. Service Areas
Update Virginia locations in:
- `src/components/About.astro` (lines 52-58): Replace `[City/County Name]` with actual service areas

#### 4. Pricing
Adjust pricing in `src/components/Pricing.astro`:
- Basic Clean: Line 8 (currently $0.15/sq ft)
- Deep Clean: Line 24 (currently $0.25/sq ft)
- Premium Clean: Line 40 (currently $0.35/sq ft)
- Add-on services: Lines 58-64

### Design Customization

#### Colors
Edit CSS variables in `src/layouts/Layout.astro` (lines 46-61):
- Primary dark tones: `--color-primary`, `--color-secondary`, `--color-tertiary`
- Orange accent: `--color-accent` (default: #E67E22)
- Text colors: `--color-text-primary`, `--color-text-secondary`, `--color-text-muted`

#### Typography
Update fonts in `src/layouts/Layout.astro` (lines 70-71):
- `--font-sans`: Body text font
- `--font-heading`: Heading font

#### Spacing
Adjust spacing scale in `src/layouts/Layout.astro` (lines 63-68)

## Key Sections

### Header
- Fixed navigation with smooth scroll
- Mobile-responsive hamburger menu
- Call-to-action button

### Hero
- Compelling headline and value proposition
- Dual call-to-action buttons
- Feature highlights

### Services
- Four main service categories
- Feature lists for each service
- Custom service CTA

### Pricing
- Three transparent pricing tiers
- Per square foot pricing (Virginia standard)
- Add-on services section
- Example pricing calculation

### Quality Guarantee
- 100% satisfaction guarantee
- Professional team credentials
- Eco-friendly commitment
- Punctual service promise

### About
- Company story and mission
- Service area information
- Statistics showcase
- Virginia location focus

### Contact
- Contact information with icons
- Quote request form
- Business hours
- Service area details

### Footer
- Quick links navigation
- Contact information
- Service links
- Copyright and legal

## Accessibility Features

- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Focus visible indicators
- Screen reader friendly
- Alt text for all images/icons

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Progressive enhancement approach

## Deployment

The site can be deployed to any static hosting service:
- Netlify
- Vercel
- GitHub Pages
- Cloudflare Pages
- AWS S3 + CloudFront

Simply build the site with `npm run build` and deploy the `dist/` directory.

## Development Notes

- Built with Astro 5.16.0
- No runtime JavaScript except for mobile menu toggle
- CSS scoped to components
- Global styles in Layout component
- No external dependencies required

## License

This template is provided as-is for use in your cleaning company website.

## Support

For Astro documentation and support:
- [Astro Documentation](https://docs.astro.build)
- [Astro Discord](https://astro.build/chat)
