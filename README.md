# KD1 React Boilerplate

React + Express のフルスタックモノレポボイラープレート。

## Tech Stack

- **Client** — React 19, Vite, TypeScript, Tailwind CSS v4, React Router, Headless UI
- **Server** — Express 5, TypeScript
- **Shared** — `@kd1-labs/types` (共有型定義パッケージ)
- **Monorepo** — pnpm workspaces

## Project Structure

```
├── apps/
│   ├── client/          # React フロントエンド
│   └── server/          # Express バックエンド
├── packages/
│   └── types/           # 共有型定義 (@kd1-labs/types)
├── pnpm-workspace.yaml
└── package.json
```

## Getting Started

### Prerequisites

- Node.js
- pnpm

### Install

```bash
pnpm install
```

### Development

```bash
# client
pnpm --filter client dev

# server
pnpm --filter server dev
```

### Build

```bash
# client
pnpm --filter client build

# shared types
pnpm --filter @kd1-labs/types build
```
