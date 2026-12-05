# Agentic Development Guide for ReedWriteExec Blog

This repository hosts the **ReedWriteExec** blog, a static site built with [Hugo](https://gohugo.io/).
The blog focuses on DevOps, AI, Homelab, and Engineering content with a distinct "Terminal/Unix" branding identity.

## 1. Environment & Build Commands

### Prerequisites
- **Hugo**: Standard Hugo `v0.171.0+` (note: Hugo `v0.170.0` removed the separate Extended edition; the standard binary is used locally and in CI).
- **Git**: For version control and submodule management (`git submodule update --init --recursive` after cloning).
- **Node.js**: Not required for building or serving the site.

### Primary Commands

| Action | Command | Description |
|--------|---------|-------------|
| **Development Server** | `hugo server -D` | Starts local server with drafts and LiveReload enabled. Access at `http://localhost:1313/blog/`. |
| **Dev Server (LAN)** | `hugo server -D --bind 0.0.0.0` | Exposes LiveReload preview on the local network (useful when previewing from another device). |
| **Production Build** | `hugo --gc --minify --environment production` | Builds the static site to `./public` with minification and production SEO tags. |
| **New Post** | `hugo new posts/my-new-post.md` | Creates a new draft post using `archetypes/default.md`. |
| **New Post Bundle** | `hugo new posts/my-new-post/index.md` | Creates a page bundle so post-specific images can live right beside `index.md`. |
| **Update Theme** | `git submodule update --remote --merge` | Updates the `themes/ananke` submodule. |

### CI/CD (GitHub Actions)
- **Workflow**: `.github/workflows/gh-pages.yml`
- **Environment**: Ubuntu 24.04
- **Trigger**: Pushes to `main`, pull requests (build check only), and manual `workflow_dispatch`.
- **Process**: Checks out code with recursive submodules and full git history, installs pinned Hugo (`0.171.0`), builds with `--gc --minify --environment production`, and deploys `./public` to `gh-pages` on `main`.

### Testing
- **Unit Tests**: There are no formal unit tests (e.g., Jest/Pytest) as this is a content repository.
- **Validation**:
  - **Build Check**: Run `hugo --gc --minify --logLevel info` to verify zero template errors, deprecation warnings, or broken links.
  - **Visual Check**: Run `hugo server -D` and manually verify layout and rendering at `http://localhost:1313/blog/`.
  - **Link Checking**: Ensure all internal links and image paths resolve cleanly under the `/blog/` base path.

## 2. Directory Structure

- `archetypes/`: Templates for new content files (`default.md`).
- `content/`: The actual blog posts and pages.
  - `content/posts/`: Main blog articles (single `.md` files or page bundles `content/posts/<slug>/index.md`).
- `layouts/`: Custom Hugo template overrides:
  - `layouts/_markup/render-image.html`: Resolves page/global image resources and automatically prefixes static `/images/...` paths with the site base path (`/blog/`).
  - `layouts/robots.txt`: Generates `robots.txt` with the correct subpath `Sitemap:` URL in production and `Disallow: /` in development.
- `static/`: Raw assets (images, CSS, JS) copied directly to `public/`.
- `themes/`: Contains the `ananke` theme (Git submodule).
- `hugo.toml`: Main site configuration (TOML format).
- `public/`: Generated static site (ignored by Git, created by build).

## 3. Code & Content Style Guidelines

### Content (Markdown)
- **Format**: Standard CommonMark Markdown.
- **Filename Convention**: `kebab-case.md` (e.g., `enterprise-homelab.md`).
- **Frontmatter**:
  - Format: **YAML** (enclosed in `---`).
  - Required Fields: `title`, `date`, `draft`.
  - Recommended Fields: `slug`, `tags`, `description`, `author`.
  - Example:
    ```yaml
    ---
    title: "My Awesome DevOps Guide"
    date: 2024-02-05T10:00:00Z
    draft: true
    tags: ["DevOps", "Terraform"]
    ---
    ```

### Branding & Voice
*Strictly adhere to the brand identity defined in README.md.*

- **Name**: ReedWriteExec (rwx).
- **Tagline**: "Permitted to Scale" or "Analyze. Build. Deploy."
- **Tone**: Professional, authoritative, "Senior Engineer", Unix-native.
- **Visuals**:
  - **Colors**: Dark mode, Neon Green/Purple (Dracula/Terminal theme).
- **Prohibited**: Self-deprecating humor (e.g., "ReedTard"), excessive emojis, non-technical fluff.

### Code Snippets
- Always specify the language for syntax highlighting (e.g., \`\`\`bash, \`\`\`yaml).
- Use `bash` for terminal commands.
- Provide context for code blocks (file paths, purpose).

### Git Conventions
- **Commit Messages**: Clear and descriptive.
  - `add: new post about kubernetes`
  - `fix: typo in homelab setup guide`
  - `chore: update hugo theme`
- **Branching**: Use feature branches for new posts or major theme changes.

## 4. Linting & Formatting Rules

- **Markdown**: Ensure headers are properly nested (#, ##, ###).
- **Line Length**: Soft wrap is preferred for prose; do not hard wrap lines arbitrarily unless necessary for specific formatting.
- **Images**:
  - For standalone posts: save images in `static/images/` and reference them as `![Alt text](/images/filename.png)`. `layouts/_markup/render-image.html` automatically handles the `/blog/` subpath in both dev and production.
  - For image-heavy / live-blogged posts: use a page bundle (`content/posts/my-post/index.md`) and save images directly in `content/posts/my-post/photo.png`, referenced as `![Alt text](photo.png)`.
- **Hugo Shortcodes**: Use built-in shortcodes (e.g., `{{< figure >}}`, `{{< relref >}}`) where appropriate for richer layouts.

## 5. Development Workflow

1.  **Start**: `git checkout -b post/topic-name`
2.  **Create**: `hugo new posts/topic-name.md` (or `hugo new posts/topic-name/index.md` for a page bundle with local images)
3.  **Edit**: Write content in `content/posts/topic-name.md` (always include a concise `description` for SEO).
4.  **Preview**: Run `hugo server -D` and view live updates at `http://localhost:1313/blog/`.
5.  **Finalize**: Set `draft: false` in frontmatter and run `hugo --gc --minify --logLevel info` to confirm a clean build.
6.  **Commit**: `git add . && git commit -m "add: topic name post"`
7.  **Push**: `git push -u origin post/topic-name`

## 6. AI Agent Instructions (Hermes / OpenCode / Copilot)

**General Rules for Agents:**
- **Context Awareness**: Always check `hugo.toml` and existing posts for style consistency before generating new content.
- **Live-Blogging Mode (Hermes)**:
  1. Ensure `themes/ananke` is initialized (`git submodule update --init --recursive`).
  2. Start `hugo server -D` in the background so the user can watch the rendered draft update in real time at `http://localhost:1313/blog/`.
  3. Create a draft post (`draft: true`) via `hugo new posts/<kebab-case-slug>/index.md` (preferred when the user sends multiple photos/screenshots) or `hugo new posts/<kebab-case-slug>.md`.
  4. Save incoming images into the post's bundle folder (or `static/images/`), embed them with descriptive alt text, and update the Markdown incrementally as the user sends progress updates.
  5. Keep `description`, `tags`, and fenced code block languages populated so the post is SEO-ready when finalized (`draft: false`).
- **Asset Generation**: If asking to generate images/diagrams, ensure they fit the "Terminal/Dark Mode" aesthetic.
- **Safety**: Do not commit large binary files or secrets.
- **Fact Checking**: Verify technical claims (versions, commands) when writing technical guides.
