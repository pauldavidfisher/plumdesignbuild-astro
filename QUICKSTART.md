# Quick Start Guide - Plum Design Build Astro Template

## 🚀 Getting Started in 5 Minutes

### 1. Install Dependencies (1 minute)
```bash
npm install
```

### 2. Start Development Server (30 seconds)
```bash
npm run dev
```

Open http://localhost:4321 - you should see your site!

### 3. First Customizations (3 minutes)

#### Update Contact Information

**File:** `src/components/Header.astro`
- Line 53: Update phone number
- Link should point to your actual phone

**File:** `src/components/Footer.astro`
- Lines 89-101: Update address, phone, email

**File:** `src/layouts/BaseLayout.astro`
- Lines 56-84: Update Schema.org business information

#### Update Brand Colors (Optional)

**File:** `tailwind.config.mjs`
```javascript
primary: {
  DEFAULT: '#6B2D5C',  // Change this hex color
  // ...
}
```

#### Add Your Logo

1. Place logo file in `/public/images/logo.png`
2. Update `src/components/Header.astro` around line 18
3. Replace the "P" with: `<img src="/images/logo.png" alt="Plum Design Build" />`

### 4. Deploy (2 minutes)

**Option A: Vercel (Easiest)**
1. Push code to GitHub
2. Go to https://vercel.com/new
3. Import your repository
4. Click "Deploy"

**Option B: Netlify**
1. Push code to GitHub
2. Go to https://app.netlify.com/start
3. Import your repository
4. Click "Deploy"

That's it! Your site is live! 🎉

---

## 📝 What to Do Next

### Immediate (This Week)
1. ✅ Replace all placeholder text with real content
2. ✅ Add actual project photos to `/public/images/`
3. ✅ Update services list with your actual services
4. ✅ Test contact form works
5. ✅ Add Google Analytics ID

### Soon (This Month)
1. Create individual service pages
2. Build portfolio gallery
3. Add more testimonials
4. Create about page
5. Set up custom domain

### Eventually
1. Add blog section
2. Implement before/after sliders
3. Add client portal (if needed)
4. Create resources/guides section

---

## 🆘 Common Issues

**Problem:** Can't run `npm install`
**Solution:** Make sure Node.js 18+ is installed. Check with `node --version`

**Problem:** Port 4321 already in use
**Solution:** Stop other dev servers or use: `npm run dev -- --port 3000`

**Problem:** Styles not showing
**Solution:** Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)

**Problem:** Form not submitting
**Solution:** Make sure you're deploying to Netlify or configure alternative form handler

---

## 📚 Key Files to Know

| File | Purpose | Edit This? |
|------|---------|-----------|
| `src/pages/index.astro` | Homepage | ✅ Yes - customize content |
| `src/pages/contact.astro` | Contact page | ✅ Yes - update info |
| `src/components/Header.astro` | Navigation | ✅ Yes - update links/phone |
| `src/components/Footer.astro` | Footer | ✅ Yes - update all info |
| `src/layouts/BaseLayout.astro` | SEO/Structure | ✅ Yes - update business info |
| `tailwind.config.mjs` | Colors/Fonts | ✅ Maybe - if changing brand |
| `src/styles/global.css` | Global styles | ⚠️ Rarely - already configured |
| `astro.config.mjs` | Astro settings | ⚠️ Rarely - works out of box |

---

## 🎯 Performance Checklist

Before launch, ensure:
- [ ] All images are WebP format (use cloudconvert.com to convert)
- [ ] Images have proper width/height attributes
- [ ] Contact form is tested and working
- [ ] All pages load in under 3 seconds
- [ ] Site works on mobile devices
- [ ] Run Lighthouse audit: `npx lighthouse http://localhost:4321`
- [ ] Aim for 90+ score on all metrics

---

## 🔗 Helpful Commands

```bash
# Development
npm run dev              # Start dev server
npm run build            # Build for production
npm run preview          # Preview production build

# Checking
npm run astro check      # Check for errors
npx lighthouse URL       # Performance audit

# Cleaning
rm -rf node_modules      # Remove dependencies
npm install              # Reinstall everything
rm -rf .astro dist       # Clear build cache
```

---

## 📞 Need Help?

1. **Check the README.md** - Comprehensive guide with examples
2. **Astro Docs** - https://docs.astro.build
3. **Tailwind Docs** - https://tailwindcss.com/docs
4. **Stack Overflow** - Tag questions with [astro]

---

**You're ready to build!** 🚀

Start with the homepage (`src/pages/index.astro`) and work your way through each page, replacing placeholder content with your real information.

Remember: This is YOUR template now - customize it however you need!
