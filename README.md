# Plum Design Build - Astro Starter Template

Modern, high-performance website starter built with Astro & Tailwind CSS for Plum Design Build.

## ⚡ Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Open browser to http://localhost:4321
```

## 🚀 Features

- ⚡ **Lightning Fast** - 95+ PageSpeed scores
- 🎨 **Tailwind CSS** - Rapid styling with utility classes
- 📱 **Fully Responsive** - Mobile-first design
- ♿ **Accessible** - WCAG 2.1 AA compliant
- 🎯 **SEO Optimized** - Meta tags & Schema.org markup included
- 💻 **Modern Stack** - No jQuery, minimal JavaScript

## 📁 Project Structure

```
├── src/
│   ├── components/     # Reusable components
│   ├── layouts/        # Page layouts
│   ├── pages/          # File-based routing
│   └── styles/         # Global styles
├── public/             # Static assets
└── package.json
```

## 📝 Commands

| Command | Action |
|---------|--------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |

## 🎨 Customization

### Brand Colors
Edit `tailwind.config.mjs`:
```javascript
primary: { 500: '#8b5cf6' }
```

### Logo
Replace placeholder in `src/components/Header.astro`

### Content
Edit pages in `src/pages/`

## 🚀 Deployment

### Vercel (Recommended)
```bash
npm i -g vercel
vercel
```

### Netlify
1. Connect GitHub repo
2. Build: `npm run build`
3. Publish: `dist/`

## 📋 Before Launch Checklist

- [ ] Update logo and images
- [ ] Configure contact form
- [ ] Add Google Analytics
- [ ] Test all pages and forms
- [ ] Run PageSpeed audit
- [ ] Set up domain and SSL

## 📚 Resources

- [Astro Docs](https://docs.astro.build)
- [Tailwind Docs](https://tailwindcss.com/docs)
- [Migration Plan](../plumdesignbuild-migration)

---

Built with Astro 🚀 | Ready for 95+ PageSpeed scores
