# vibe

**Throwaway vibe-coded projects and experiments**

This repository is a playground for quick experiments, prototypes, and vibe-coded projects. Perfect for trying out ideas, testing concepts, or building demos without the overhead of formal project structure.

## The One Rule

**Folder names MUST match the domain/subdomain where the project is deployed.**

This makes it trivial to:
- Find the code for any deployed project
- Know where a project will be deployed just by looking at the folder name
- Keep track of what's live and where

### Examples

```
vibe/
├── app.do/                    # Deployed at app.do
├── test.services.do/          # Deployed at test.services.do
├── prototype.glyph.do/        # Deployed at prototype.glyph.do
├── demo.入.io/                # Deployed at demo.入.io
└── experiment.example.com/    # Deployed at experiment.example.com
```

## What Goes Here

- Quick prototypes and MVPs
- Experimental features
- Demo applications
- Vibe-coded side projects
- Landing pages
- Proof of concepts
- Throwaway experiments

## What Doesn't Go Here

- Production applications (use dedicated repos)
- Shared libraries or packages
- Core infrastructure code
- Anything requiring long-term maintenance

## Deployment

Each project folder should be independently deployable. Common patterns:

- **Cloudflare Pages**: `wrangler pages deploy [folder]`
- **Cloudflare Workers**: `wrangler deploy` from within folder
- **Static sites**: Any static host, just point to the folder
- **Next.js/Vite/etc**: Standard deployment for that framework

Add a `README.md` in each folder documenting:
- What the project does
- How to run locally
- How to deploy
- Any special configuration needed

## Getting Started

Create a new project:

```bash
mkdir your-domain.com
cd your-domain.com

# Initialize your framework of choice
npm create vite@latest .
# or
npx create-next-app@latest .
# or
npm create hono@latest .

# Build and deploy
npm run build
wrangler pages deploy dist --project-name your-domain-com
```

## Philosophy

**Vibe-coded = move fast, break things, learn quickly.**

This repo embraces:
- Speed over perfection
- Experimentation over planning
- Iteration over documentation
- Learning over polish

If a project outgrows "throwaway" status and becomes important, graduate it to its own dedicated repository.

---

**Organization:** [dot-do](https://github.com/dot-do)
**License:** MIT (or whatever, it's throwaway code)
