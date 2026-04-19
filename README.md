# teachrepo-template

[![TeachRepo](https://img.shields.io/badge/powered%20by-TeachRepo-6d28d9?style=flat-square)](https://teachrepo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](./LICENSE)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/ErlisK/teachrepo-template)

**The official TeachRepo course template.** Clone this, write your lessons in Markdown, configure pricing in YAML, and deploy a Stripe-powered course site in minutes.

```bash
# Quick start
git clone https://github.com/ErlisK/teachrepo-template my-course
cd my-course
cp .env.example .env.local  # add your Stripe + Supabase keys
```

---

## 📁 Structure

```
teachrepo-template/
├── course.yml              ← course metadata, pricing, lesson order
├── lessons/
│   ├── 01-introduction.md  ← free preview lesson
│   ├── 02-core-concepts.md ← paid lesson with quiz
│   ├── 03-advanced.md      ← paid lesson with sandbox
│   └── 04-conclusion.md    ← paid lesson
├── .github/
│   └── workflows/
│       └── deploy.yml      ← GitHub Actions CI/CD
├── .env.example
└── README.md
```

## 📝 Lesson Format

Each lesson is a Markdown file with optional YAML frontmatter:

```yaml
---
title: "Your Lesson Title"
access: free | paid         # access tier
quiz:                        # optional: auto-graded quiz
  - q: "Question text?"
    options: ["A", "B", "C", "D"]
    answer: "B"
    explanation: "Because..."
sandbox:                     # optional: live code environment
  provider: stackblitz | codesandbox
  repo: "yourname/your-repo"
  branch: "lesson-02-starter"
  file: "src/index.ts"
  height: 600
---

# Lesson Title

Lesson content here. Full Markdown is supported: code blocks,
images, tables, callouts, links.
```

## ⚙️ course.yml Reference

```yaml
title: "Your Course Title"
slug: "your-course-slug"          # URL slug — must be unique
price_cents: 2900                  # price in cents (0 = free)
currency: usd                      # ISO currency code
version: "1.0.0"                   # semver version string
description: |
  Multi-line course description.
  Markdown supported.
repo_url: "https://github.com/you/your-course"
tags: [tag1, tag2, tag3]           # marketplace tags

lessons:
  - filename: lessons/01-introduction.md
    title: "Introduction"
    access: free

  - filename: lessons/02-core-concepts.md
    title: "Core Concepts"
    access: paid

  - filename: lessons/03-advanced.md
    title: "Advanced Patterns"
    access: paid

  - filename: lessons/04-conclusion.md
    title: "Conclusion"
    access: paid
```

## 🚀 Deploy Options

### Option 1: TeachRepo Hosted (recommended for most creators)

1. Sign up at [teachrepo.com](https://teachrepo.com/auth/signup)
2. Import your repo: **Dashboard → Import Course → GitHub URL**
3. Your course is live immediately at `teachrepo.com/courses/your-slug`

### Option 2: Self-hosted on Vercel (keep 100% revenue)

1. Fork this repo
2. Add environment variables (see `.env.example`)
3. Click the Deploy button above, or run:
   ```bash
   vercel --prod
   ```
4. Your course is live at your custom domain

### Option 3: Import via CLI

```bash
npm install -g @teachrepo/cli
teachrepo import --repo=https://github.com/you/your-course
```

## 🔑 Environment Variables

See [`.env.example`](./.env.example) for the full list. Required:

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key |
| `STRIPE_SECRET_KEY` | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |

## ✅ CI/CD

The included `.github/workflows/deploy.yml` runs on every push:

1. **Validates** `course.yml` structure and quiz answer keys
2. **Imports** updated content to TeachRepo via API
3. **Deploys** to Vercel production

Set these GitHub Actions secrets in your repo settings:
- `TEACHREPO_TOKEN` — your TeachRepo API token
- `VERCEL_TOKEN` — your Vercel token
- `VERCEL_ORG_ID` — your Vercel org ID
- `VERCEL_PROJECT_ID` — your Vercel project ID

## 📚 Documentation

- [Quick Start Guide](https://teachrepo.com/docs/quickstart)
- [course.yml Reference](https://teachrepo.com/docs/course-yaml)
- [Quiz Configuration](https://teachrepo.com/docs/quizzes)
- [Sandbox Embedding](https://teachrepo.com/docs/sandboxes)
- [Self-Hosting Guide](https://teachrepo.com/docs/self-hosting)
- [CLI Reference](https://teachrepo.com/docs/cli)

## 🤝 Contributing

Issues and PRs welcome. Please open an issue before large changes.

## 📜 License

MIT — see [LICENSE](./LICENSE)

---

**[teachrepo.com](https://teachrepo.com)** · [hello@teachrepo.com](mailto:hello@teachrepo.com) · [Docs](https://teachrepo.com/docs) · [Marketplace](https://teachrepo.com/marketplace)
