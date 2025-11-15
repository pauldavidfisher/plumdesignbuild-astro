# Getting Started with Your Astro Template

This guide will help you get the Plum Design Build Astro template up and running on your local machine.

## 📋 Prerequisites

Before you begin, ensure you have:
- **Node.js** version 18.0 or higher installed
- **npm** (comes with Node.js) or **yarn**
- A code editor (VS Code recommended)
- Basic familiarity with HTML/CSS

### Check if Node.js is Installed

```bash
node --version
# Should show v18.0.0 or higher
```

### Install Node.js if Needed

- **Mac:** Download from [nodejs.org](https://nodejs.org/) or use Homebrew: `brew install node`
- **Windows:** Download from [nodejs.org](https://nodejs.org/)
- **Linux:** `sudo apt install nodejs npm` (Ubuntu/Debian)

## 🚀 Installation Steps

### 1. Navigate to the Project

```bash
cd plumdesignbuild-astro
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages (Astro, Tailwind CSS, TypeScript, etc.)

**Expected output:** You should see a progress bar and "added XXX packages" message

### 3. Start the Development Server

```bash
npm run dev
```

**Expected output:**
```
  🚀  astro  v4.15.11 started in XXms

  ┃ Local    http://localhost:4321/
  ┃ Network  use --host to expose
```

### 4. Open Your Browser

Visit: **http://localhost:4321**

You should see your new website! 🎉

## 🎨 First Customizations

### Update Company Information

**1. Edit Header (`src/components/Header.astro`):**
- Replace placeholder logo
- Update phone number links
- Customize navigation items

**2. Edit Footer (`src/components/Footer.astro`):**
- Update address, phone, email
- Modify service links
- Update business hours

**3. Edit Homepage (`src/pages/index.astro`):**
- Update hero text
- Customize service descriptions
- Add real testimonials

### Add Your Logo

1. Place your logo in `public/images/logo.png`
2. Edit `src/components/Header.astro`:

```astro
<!-- Replace this: -->
<div class="w-12 h-12 bg-primary-600 rounded-lg">
  <span class="text-white font-bold text-2xl">P</span>
</div>

<!-- With this: -->
<img src="/images/logo.png" alt="Plum Design Build" class="h-12" />
```

### Update Brand Colors

Edit `tailwind.config.mjs`:

```javascript
colors: {
  primary: {
    500: '#YOUR-COLOR',  // Your main brand color
    600: '#YOUR-DARKER-COLOR',
  }
}
```

## 📝 Development Workflow

### Making Changes

1. Edit files in `src/`
2. Save the file
3. Browser automatically refreshes (hot reload)

### Adding a New Page

Create a new file in `src/pages/`:

```astro
---
// src/pages/about.astro
import Layout from '../layouts/Layout.astro';
---

<Layout title="About Us">
  <section class="section">
    <div class="container-custom">
      <h1>About Plum Design Build</h1>
      <p>Your content here...</p>
    </div>
  </section>
</Layout>
```

This creates a page at `/about`

### Adding Images

**For static images:**
1. Place in `public/images/`
2. Reference as `/images/filename.jpg`

```html
<img src="/images/kitchen-remodel.jpg" alt="Kitchen Remodel" />
```

## 🔧 Common Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Check for TypeScript errors
npm run astro check
```

## 🐛 Troubleshooting

### Port Already in Use

If port 4321 is busy:
```bash
npm run dev -- --port 3000
```

### Clear Cache and Reinstall

```bash
rm -rf node_modules .astro dist
npm install
npm run dev
```

### Module Not Found Errors

```bash
npm install
```

## 📦 Building for Production

When ready to deploy:

```bash
# Build the site
npm run build

# Output will be in dist/ folder
```

## 🚀 Deployment Options

### Option 1: Vercel (Easiest)

1. Push code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "Import Project"
4. Select your repository
5. Click "Deploy"

Done! Vercel handles everything.

### Option 2: Netlify

1. Push code to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "Add new site" → "Import existing project"
4. Select your repository
5. Build command: `npm run build`
6. Publish directory: `dist`
7. Click "Deploy"

### Option 3: Cloudflare Pages

1. Run `npm run build`
2. Upload `dist/` folder to Cloudflare Pages

## 📋 Pre-Launch Checklist

### Content
- [ ] Replace all placeholder text
- [ ] Add real project photos
- [ ] Write actual service descriptions
- [ ] Add genuine testimonials
- [ ] Update contact information

### Technical
- [ ] Test contact form
- [ ] Add Google Analytics
- [ ] Configure custom domain
- [ ] Set up SSL certificate
- [ ] Test on mobile devices
- [ ] Run PageSpeed Insights

### SEO
- [ ] Update meta descriptions
- [ ] Add alt text to images
- [ ] Verify Schema.org markup
- [ ] Submit sitemap to Google
- [ ] Set up Google Search Console

## 🎯 Performance Goals

After launch, your site should achieve:
- **PageSpeed (Desktop):** 95+
- **PageSpeed (Mobile):** 85+
- **Load Time:** < 2 seconds
- **Accessibility Score:** 95+

## 📚 Learning Resources

### Astro
- [Astro Tutorial](https://docs.astro.build/en/tutorial/0-introduction/)
- [Astro Docs](https://docs.astro.build)

### Tailwind CSS
- [Tailwind Docs](https://tailwindcss.com/docs)
- [Tailwind UI Components](https://tailwindui.com/components)

### Web Development
- [MDN Web Docs](https://developer.mozilla.org/)
- [web.dev](https://web.dev/)

## 🆘 Getting Help

### Common Issues

**Q: Nothing shows up when I run npm run dev**
- Check that you're in the correct directory
- Ensure Node.js is installed (`node --version`)
- Try `rm -rf node_modules && npm install`

**Q: Images aren't loading**
- Check the file path (case-sensitive)
- Ensure images are in `public/images/`
- Check browser console for errors

**Q: Styles aren't applying**
- Check Tailwind class names are correct
- Ensure no typos in class names
- Check `tailwind.config.mjs` for custom classes

**Q: How do I change fonts?**
- Edit `tailwind.config.mjs` fontFamily section
- Add Google Fonts import in `src/styles/global.css`

## 🎨 Customization Tips

### Quick Wins
1. **Update colors** in `tailwind.config.mjs`
2. **Add your logo** in Header component
3. **Update homepage hero text** for your business
4. **Add real photos** to replace placeholders
5. **Configure contact form** to receive submissions

### Advanced Customization
- Create new components in `src/components/`
- Add custom Tailwind utilities in `src/styles/global.css`
- Integrate with a CMS (Sanity, Contentful, etc.)
- Add blog functionality
- Implement image galleries

## ✅ Next Steps

1. ✅ Install Node.js and npm
2. ✅ Run `npm install`
3. ✅ Run `npm run dev`
4. ✅ Open http://localhost:4321
5. ⏭️ Customize content and styling
6. ⏭️ Add real images and content
7. ⏭️ Test on mobile devices
8. ⏭️ Build and deploy!

---

**Need more help?** Refer to the [README.md](./README.md) or [Astro documentation](https://docs.astro.build).

**Ready to customize?** Start by editing `src/pages/index.astro` and see changes live!

