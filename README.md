# BearEvno — TVHS Research Archive

A Jekyll blog for TVHS students to publish research and explore community issues.

---

## 🚀 Setup (One-Time — Do This First)

### 1. Create a GitHub account
Go to [github.com](https://github.com) and sign up if you don't have an account.

### 2. Create a new repository
- Click the **+** button → **New repository**
- Name it exactly: `bearevno` (or `yourusername.github.io` for a root site)
- Set it to **Public**
- Do NOT initialize with a README

### 3. Upload these files
- Click **uploading an existing file**
- Drag the entire contents of this folder into GitHub
- Commit with message: `Initial site`

### 4. Enable GitHub Pages
- Go to your repo → **Settings** → **Pages**
- Source: **Deploy from a branch**
- Branch: `main` / `root`
- Click **Save**

Your site will be live at:
`https://yourusername.github.io/bearevno/`

### 5. Add your logo
- Go to **Assets → Images** in your repo
- Upload your logo PNG and name it `logo.png`
- It will automatically appear in the header

---

## ✍️ How Students Add Posts

1. Go to the `_posts/` folder in GitHub
2. Click **Add file → Create new file**
3. Name the file: `YYYY-MM-DD-your-title.md`
   - Example: `2026-09-15-climate-change-temecula.md`
4. Copy this template at the top of the file:

```
---
layout: post
title: "Your Post Title Here"
author: Your Name
date: 2026-09-15
category: Science
excerpt: "One sentence summary of your post."
---

Write your post content here using Markdown.

## Use headings like this

Regular paragraphs just need a blank line between them.

> Use this for quotes or pull quotes.
```

5. Scroll down and click **Commit new file**
6. The post appears on the site within ~60 seconds

---

## 📁 File Structure

```
bearevno/
├── _config.yml        ← Site settings (title, URL)
├── _layouts/
│   ├── default.html   ← Main page wrapper
│   └── post.html      ← Individual post wrapper
├── _includes/
│   ├── header.html    ← Navigation bar
│   └── footer.html    ← Footer
├── _posts/            ← All blog posts go here
├── assets/
│   ├── css/main.scss  ← All site styles
│   └── images/        ← Upload logo.png here
├── index.html         ← Home page
├── blog/index.html    ← All posts listing
├── search/index.html  ← Search page
└── Gemfile            ← Jekyll dependencies
```

---

## ✏️ Customization

**Change site title or URL** → edit `_config.yml`

**Change colors or fonts** → edit `assets/css/main.scss`

**Edit home page text** → edit `index.html`

---

## 📝 Markdown Quick Reference

| What you type | What it looks like |
|---|---|
| `# Heading 1` | Big heading |
| `## Heading 2` | Medium heading |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `> quote text` | Blockquote |
| `- item` | Bullet list |
| `[Link text](https://url.com)` | Hyperlink |
