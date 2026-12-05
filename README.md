# Welcome to my blog
I will post guides of my projects, covering topics such as:
- Machine Learning & MLOps.
- Algorithmic Trading.
- Self hosting & FOSS alternatives to big-tech products.

- [GitHub Repo](https://github.com/Reed-Schimmel/blog/tree/main)

## Hugo
- [Hugo Homepage](https://gohugo.io/)

## Themes
- [Hugo Themes GitHub](https://github.com/gohugoio/hugoThemes)

---

## Roadmap / TODO

- [ ] **Total Brand Overhaul**: Implement the ReedWriteExec visual identity below (dark mode / Dracula palette, `ls -l` terminal header, `755` / `rwx` favicon, custom footer, About page, and custom domain `ReedWriteExec.com` — either by customizing Ananke or migrating to a terminal-native Hugo theme).
- [ ] **Hermes Live-Blogging Workflow**: Spin up Hugo in dev mode (`hugo server -D`) with the Hermes agent updating posts and images in real time while working on projects.
- [ ] **LLM-Friendly Rendering (`llms.txt`)**: Add native Hugo custom output formats for `llms.txt`, `llms-full.txt`, per-post Markdown (`.md`) outputs, and `<link rel="alternate" type="text/markdown">` auto-discovery.
  - Reference: https://evilmartians.com/chronicles/how-to-make-your-website-visible-to-llms
- [ ] **Homelab Series Part 3**: Continue the Proxmox + Talos + Terraform series (converting imported VM state into full cluster IaC).

---

# Branding

**ReedWriteExec** (rwx) is a powerful "shibboleth"—a term that acts as a secret handshake for the people you actually want to work with. It tells every Senior Engineer and Hiring Manager that you live in the terminal.

Here is a comprehensive branding package for **ReedWriteExec.com**.

---

### 1. The Core Brand Identity

Your brand is built on the Unix principle of **Permissions**. You aren't just a "dev"; you are the one who grants the system the ability to function.

* **The Translation:**
* **Reed (Read):** Analysis, AI Model Evaluation, Architecture.
* **Write:** Code, Automation, Infrastructure as Code (IaC).
* **Exec:** Deployment, Scaling, Production, Results.


* **The Tagline:** *Permitted to Scale.* or *Analyze. Build. Deploy.*

---

### 2. Visual "Header" Concept (For your Hugo Home Page)

Since you are using Hugo, you can put this directly into your `layouts/partials/header.html`. It mimics a `ls -l` command output in a terminal.

```html
<div style="font-family: 'Fira Code', monospace; background: #1a1a1a; color: #50fa7b; padding: 20px; border-radius: 5px; border-left: 5px solid #bd93f9;">
    <span style="color: #ff79c6;">-rwxr-xr-x</span> 
    <span style="color: #8be9fd;">reed</span> 
    <span style="color: #f1fa8c;">devops-ai</span> 
    <span style="font-weight: bold;">ReedWriteExec.com</span>
    <span style="color: #6272a4;"> // The system is ready.</span>
</div>

```

---

### 3. Logo Inspiration: The "755" Icon

You don't need a complex graphic. Your logo should be a **Favicon** that looks like a terminal permission string.

* **The Graphic:** A simple black square with the letters `rwx` in a bright neon green or "Dracula" purple.
* **The Variation:** The number `755` inside a stylized folder icon. In Linux, `755` is the numerical shorthand for `rwxr-xr-x`. It's the "DevOps secret code."

---

### 4. Professional "About Me" Bio

This is what you put on LinkedIn and your blog's sidebar to bridge the gap between "Funny Reed" and "Expert Reed."

> **Reed | DevOps & AI Infrastructure Engineer**
> I specialize in the full lifecycle of technical execution: **Reading** the complex data landscapes of AI, **Writing** the robust automation that powers them, and **Executing** at scale. My philosophy is rooted in the Unix tradition—keep it modular, keep it automated, and always ensure you have the right permissions to succeed.

---

### 5. Hugo Implementation Ideas

Since you are a DevOps guy, let's make the site *behave* like your brand:

* **The "Permission" Footer:**
Instead of "© 2026 Reed," use:
`chmod +x ./knowledge_share.sh && ./reedwriteexec --version 2026.1.0`
* **Category Names:**
* Instead of "Articles," use `/var/log/thought-dump`
* Instead of "Projects," use `/usr/bin/outputs`
* Instead of "Contact," use `ssh reed@reedwriteexec.com`


## License & Copyright

**Code:** The code and Hugo configuration in this repository are available under the [MIT License](LICENSE).

**Content:** The blog posts, articles, and personal photos are **Copyright © 2026 Reed Schimmel**. They may not be reproduced, distributed, or transmitted in any form without prior written permission.
