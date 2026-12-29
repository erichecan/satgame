# SAT Game

![SAT reading and vocabulary practice board](assets/readme/satgame-hero.svg)

> Practice SAT Reading and Writing through short lessons, game rounds, and progress feedback.

SAT Game is a browser learning app for SAT vocabulary and Reading & Writing skills. Its homepage links to vocabulary activities, reading games, daily assignments, and lesson content.

## Learning areas

- Vocabulary nuance, roots, and connotation
- Words in context and reading practice
- Daily assignments and gamified progress
- Strategy lessons with examples and practice

## Run locally

Requires Node.js and PostgreSQL with the application database configured.

```bash
npm install
npm run dev
```

Use `npm run build` for a production build. Database commands are listed in `package.json`.

## Stack

Next.js, React, TypeScript, Prisma, and PostgreSQL.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
