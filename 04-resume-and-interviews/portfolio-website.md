# Portfolio Website

## Why You Need One
- Central hub for recruiters hiring from LinkedIn, Naukri, Hirist, or campus drives.
- Lets you control narrative with curated artifacts, not random GitHub browsing.

## Stack Options (Free)
- **GitHub Pages** (Jekyll, Hugo) – simple static hosting.
- **Netlify/Vercel** – drag-drop deploys, serverless forms.
- **Notion + Super** – quick if you’re allergic to code (remember to set custom domain later).

## Structure
1. **Hero**: role, tagline, CTA buttons (Resume, Email, GitHub).
2. **Proof Timeline**: chronological list linking to repos/talks.
3. **Projects**: cards with problem, solution, stack, metrics, call-out for open-source PR.
4. **Open Source**: highlight top 2–3 PRs with maintainers quoted (with permission).
5. **Talks/Content**: embed YouTube, blog posts, community workshops.
6. **Contact**: email (Gmail/Proton), LinkedIn, optionally Calendly (free tier) for chats.

## Content Checklist
- [ ] Short bio (<=80 words) explaining focus + location preference.
- [ ] Highlighted achievements using metrics (build time, latency, adoption).
- [ ] Downloadable resume (ATS-safe) + interactive version.
- [ ] Section for `Now` / `Building` to show current project.
- [ ] Light/dark mode optional – only if you can maintain both.

## Do’s
- Use real screenshots/gifs. Add device frames via Figma/Canva.
- Include `Last updated` date to show recency.
- Display stack icons as plain text badges to keep it ATS-friendly when exported.
- Add [workbook templates](../05-workbook/templates/project-writeup-template.md) for visitors to replicate.

## Don’ts
- Avoid autoplay music/videos.
- Don’t hide links behind generic “Click here.” Use descriptive CTA: “View Terraform repo.”
- Skip visitor counters—they don’t impress recruiters.

## Deployment Tips
- Buy `.dev` or `.in` domain when ready (Namecheap, Hostinger). Optional but signals seriousness.
- Setup HTTPS (Netlify/Vercel auto). If self-hosting, use Let’s Encrypt.
- Add sitemap + meta tags for SEO (OpenGraph, Twitter cards).

## Ethical Boundaries
- Only showcase work you have rights to share. Blur client data.
- Don’t install trackers without disclosure. Respect visitor privacy.
- Be honest about stack usage. If template used, credit author.
