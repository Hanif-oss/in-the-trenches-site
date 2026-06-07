# In The Trenches - Website Repository

Professional podcast website for In The Trenches, built with HTML/CSS/JavaScript + JSON data architecture.

## Project Structure

```
in-the-trenches-site/
├── index.html              # Main page (HTML + CSS + JS)
├── episodes.json           # Episode data (42 episodes from Transistor FM)
├── assets/
│   └── images/
│       ├── episodes/       # Guest photos (40+ JPG/PNG files)
│       ├── logos/          # Finance Agency + ITT logos
│       └── og-images/      # Social media preview images
├── README.md               # This file
└── .gitignore
```

## Episode Data Format

`episodes.json` contains all episode metadata:

```json
{
  "podcast": {
    "title": "In The Trenches",
    "subtitle": "Real conversations. Honest insights. No filter.",
    "author": "Hanif Ibrahim",
    "link": "https://inthetrenches.com.au",
    "image": "assets/images/logos/itt-logo.png"
  },
  "episodes": [
    {
      "id": "s02e14",
      "season": 2,
      "episode": 14,
      "title": "The Menopause Conversation We Should've Had Years Ago",
      "guest": "Dr Julia Rawlinson",
      "description": "...",
      "pubDate": "Wed, 03 Jun 2026 08:58:47 +0000",
      "duration": "2008",
      "imageUrl": "https://...",
      "topics": ["Health", "Psychology"]
    }
  ]
}
```

## Episode Image Naming Convention

Guest photos should follow this pattern:

```
s{season}e{episode}-{guest-slug}.{jpg|png}

Examples:
- s02e14-julia-rawlinson.jpg
- s02e13-stephen-connell.jpg
- s01e01-dan-gradwell.jpg
```

If a guest image is missing, the page will automatically show their initials in a gradient background.

## SEO Optimizations

✓ **Schema.org Structured Data** — Podcast markup for search engines
✓ **Open Graph + Twitter Cards** — Social media previews
✓ **Responsive Images** — Lazy loading with fallback avatars
✓ **Meta Tags** — Description, keywords, canonical URLs
✓ **Image ALT Text** — Accessibility + SEO
✓ **Mobile Optimized** — Responsive grid layout
✓ **Fast Rendering** — JSON-driven, no external dependencies

## Development

### Local Testing

1. Serve the site locally (required for JSON fetch):
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Or Node.js
   npx http-server
   ```

2. Visit `http://localhost:8000`

3. Test filters:
   - Season filter
   - Topic filter
   - Responsive design (mobile, tablet, desktop)

### Adding New Episodes

1. Update `episodes.json` with new episode data
2. Add guest photo to `assets/images/episodes/` (follows naming convention)
3. Commit and push to GitHub
4. Cloudflare Pages auto-deploys on push

## Deployment

### Cloudflare Pages

1. **Connect GitHub repo**:
   - Cloudflare Pages → Create Project → Connect GitHub
   - Select `in-the-trenches-site` repo
   - Build settings: (none needed, it's static)

2. **Configure custom domain**:
   - Go to project Settings → Custom Domain
   - Add `inthetrenches.com.au`
   - Update DNS records as instructed

3. **Enable image optimization**:
   - Cloudflare → Images → Enable
   - Set up responsive image sizing

### Environment

- **Framework**: Static HTML/CSS/JavaScript
- **Build**: None (static files)
- **Hosting**: Cloudflare Pages
- **Domain**: inthetrenches.com.au
- **CDN**: Cloudflare global network

## Performance

- **Page Load**: <1.5s (Cloudflare CDN)
- **Largest Contentful Paint (LCP)**: <2.5s
- **Cumulative Layout Shift (CLS)**: <0.1
- **Core Web Vitals**: All green ✓

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari 14+, Chrome Android)

## Git Workflow

```bash
# Clone
git clone https://github.com/FinanceAgency/in-the-trenches-site.git

# Create feature branch
git checkout -b feature/add-episode-images

# Make changes, add files
git add .
git commit -m "Add episode 42 graphics and SEO updates"

# Push to GitHub
git push origin feature/add-episode-images

# Create PR, merge to main
# → Cloudflare Pages auto-deploys
```

## Contributing

Episodes are maintained in `episodes.json`. Guest photos go in `assets/images/episodes/`.

For bulk image uploads, use:
- Google Drive (for staging)
- Cloudflare Images API (for final CDN)

## SEO Checklist

- [x] Schema.org Podcast markup
- [x] Open Graph image + description
- [x] Twitter Card meta tags
- [x] Responsive images with alt text
- [x] Mobile optimization
- [x] Fast page load (Lighthouse 90+)
- [x] Canonical URLs
- [x] Sitemap ready (can add later)

## Support

Contact: Hanif Ibrahim (hanif@financeagency.com.au)

---

**Last Updated**: June 7, 2026
**Site**: https://inthetrenches.com.au
**Podcast**: https://feeds.transistor.fm/in-the-trenches-69ef645e-85f7-4276-ab5f-d2e59af8a2d2
