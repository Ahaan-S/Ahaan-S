# Getting Started

Follow these steps to get up and running quickly.

## Prerequisites
- Supported OS: Linux, macOS, Windows (WSL)
- Runtime(s): Node.js LTS or relevant stack
- Package manager: npm, yarn, or pnpm
- Optional: Docker, docker-compose

## Quick Start
1. Clone the repository
2. Install dependencies
3. Start the development server

```bash
# Example (adapt to your stack)
git clone <REPO_URL>
cd <PROJECT_DIR>
npm install
npm run dev
```

Visit `http://localhost:3000` (or your configured port).

## Configuration
- Environment variables: copy `.env.example` to `.env` and set values
- Secrets: use your team's secret manager, do not commit secrets

## Project Structure
- `docs/` documentation
- `src/` application source
- `tests/` automated tests

Adjust for your actual layout.

## Next Steps
- Read `/product/overview.md`
- Set up your editor with recommended extensions
- Create a feature branch and make your first change