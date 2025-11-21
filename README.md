# CrossStack Website

A minimal, maintainable website for CrossStack PBC, serving as the public landing site and eventual home for living frameworks and resources.

## 🎯 Project Goals

- **Minimal & Maintainable**: Clean codebase with minimal dependencies
- **Accessible by Default**: WCAG AAA compliance
- **Future-Proof**: Built on modern, stable technologies with strong community support
- **Brand-Consistent**: Strictly follows the CrossStack brand guide
- **Documentation-Ready**: Prepared to host MDX-based documentation

## 📁 Project Structure

```
website_cs/
├── public/                # Static assets
│   └── favicon.svg        # CrossStack favicon
├── src/
│   ├── components/        # Reusable Astro components
│   │   ├── Layout.astro   # Base layout wrapper
│   │   ├── Header.astro   # Site header with navigation
│   │   ├── Footer.astro   # Site footer
│   │   ├── Button.astro   # Branded button component
│   │   └── Card.astro     # Content card component
│   ├── pages/             # File-based routing
│   │   ├── index.astro    # Landing page
│   │   └── field-guide/   # Documentation area
│   │       └── index.astro
│   └── styles/            # Global styles and design tokens
│       ├── tokens.css     # Design system tokens
│       └── global.css     # Global styles and resets
├── tests/                 # Playwright tests
│   └── basic.spec.ts
├── astro.config.mjs       # Astro configuration
├── tsconfig.json          # TypeScript configuration
├── playwright.config.ts   # Test configuration
└── package.json
```

### Why Astro?

Astro was chosen for this project because:

1. **Static-First**: Perfect for content-heavy sites with optional dynamic routes
2. **Zero JS by Default**: Ships no JavaScript unless explicitly needed
3. **MDX Support**: Built-in support for documentation with MDX
4. **Performance**: Excellent out-of-the-box performance for static sites
5. **Future-Ready**: Easy to add server routes or API endpoints later
6. **Simplicity**: Less complex than Next.js for a primarily static site

## 🎯 Future Enhancements

Planned additions to keep the site minimal but extensible:

- [ ] Search functionality for documentation
- [ ] Dark mode support (following brand guide dark mode specs)
- [ ] RSS feed for updates
- [ ] Automated accessibility testing in CI
- [ ] Content collections for better documentation management

## 📄 License

See [LICENSE](./LICENSE) file for details.

