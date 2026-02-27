# Echo Hackathon

A modern full-stack monorepo built with Next.js, Convex, Clerk, and shadcn/ui.

## 🚀 Tech Stack

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router)
- **Backend & Database:** [Convex](https://convex.dev/)
- **Authentication:** [Clerk](https://clerk.com/)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Monorepo Tooling:** [Turborepo](https://turbo.build/) & [pnpm](https://pnpm.io/) workspaces

## 📁 Project Structure

This monorepo uses pnpm workspaces and Turborepo to manage multiple applications and shared packages.

### Apps
- `apps/web`: The main Next.js web application.
- `apps/widget`: A secondary Next.js application (e.g., an embeddable widget).

### Packages
- `packages/backend`: Convex backend schema, functions, and auth configuration.
- `packages/ui`: Shared React components built with shadcn/ui and Tailwind CSS.
- `packages/math`: Shared utility functions.
- `packages/eslint-config`: Shared ESLint configurations.
- `packages/typescript-config`: Shared TypeScript configurations.

## 🛠️ Getting Started

### Prerequisites

- Node.js (>= 20)
- pnpm (>= 10)

### Installation

1. Clone the repository and install dependencies:

```bash
pnpm install
```

2. Set up environment variables:
   - You will need Convex and Clerk API keys. Ensure you have the appropriate `.env.local` files set up in `apps/web` and `packages/backend`.

### Development

To start the development servers for all apps and packages, run:

```bash
pnpm dev
```

This will start:
- The Next.js web app on `http://localhost:3000`
- The Convex development server

### Building

To build all apps and packages for production:

```bash
pnpm build
```

## 🧩 Adding UI Components

This project uses a shared `ui` package for shadcn/ui components. To add a new component, run the following command from the root of the workspace:

```bash
pnpm dlx shadcn@latest add [component-name] -c apps/web
```

This will place the UI components in the `packages/ui/src/components` directory, making them available to all apps in the monorepo.

To use a component in your app:

```tsx
import { Button } from "@workspace/ui/components/button"
```

## 📜 Scripts

- `pnpm dev`: Starts the development server for all apps.
- `pnpm build`: Builds all apps and packages.
- `pnpm lint`: Runs ESLint across the workspace.
- `pnpm format`: Formats code using Prettier.
