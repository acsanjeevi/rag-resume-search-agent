# Contributing Guide

## Branching Strategy

This project follows a **3-tier Git branching model**:

```
rag-mongo-demo-v8  →  develop  →  main
   (feature)          (integration)  (production)
```

| Branch | Purpose | Who commits here |
|---|---|---|
| `main` | Stable production releases only | Merge from `develop` via PR when release is ready |
| `develop` | Integration branch — all tested features land here | Merge from feature branches via PR |
| `rag-mongo-demo-v8` | Feature branch — active development | Direct commits during feature work |

### Workflow

1. All new work is done on the **feature branch** (`rag-mongo-demo-v8` or a new `feature/xyz` branch)
2. When the feature is complete and tested, open a **PR from feature → develop**
3. After integration testing on `develop`, open a **PR from develop → main** for a production release

### Creating a New Feature Branch

```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
```

### Commit Message Format

```
<type>: <short description>

Types: feat | fix | refactor | docs | chore | test
```

Examples:
```
feat: add reranking with Groq AI
fix: handle empty query in BM25 search
docs: update README with MongoDB Atlas setup steps
```

## Running Locally

```bash
# Install dependencies
npm install

# Start dev server (API + React)
npm run dev
```

See [README.md](README.md) for full setup instructions.
