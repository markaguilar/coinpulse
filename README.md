# Coinpulse

Coinpulse is a modern web application built with [Next.js](https://nextjs.org/).

## 🚀 Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router)
- **Library:** [React 19](https://react.dev/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS 4](https://tailwindcss.com/)
- **Linting:** [ESLint](https://eslint.org/)
- **Package Manager:** [npm](https://www.npmjs.com/)

## 📋 Requirements

- [Node.js](https://nodejs.org/) 20.x or later
- [npm](https://www.npmjs.com/) 10.x or later

## 🛠️ Setup & Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd coinpulse
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run the development server:**
    ```bash
    npm run dev
    ```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📜 Available Scripts

- `npm run dev`: Starts the development server with hot-reloading.
- `npm run build`: Compiles the application for production.
- `npm run start`: Starts the production server after building.
- `npm run lint`: Runs ESLint to check for code quality issues.

## 🔐 Environment Variables

Currently, no environment variables are explicitly required for the base setup. 

> [!IMPORTANT]
> TODO: Add any necessary API keys or configuration variables here as the project grows.

## 🏗️ Project Structure

```text
coinpulse/
├── app/                # Next.js App Router (pages, layouts, styles)
│   ├── globals.css     # Global CSS styles (Tailwind)
│   ├── layout.tsx      # Root layout
│   └── page.tsx        # Home page
├── public/             # Static assets (images, fonts, etc.)
├── next.config.ts      # Next.js configuration
├── tsconfig.json       # TypeScript configuration
├── package.json        # Project dependencies and scripts
└── eslint.config.mjs   # ESLint configuration
```

## 🧪 Tests

Currently, there are no automated tests configured in this project.

> [!TIP]
> TODO: Implement testing with [Jest](https://jestjs.io/) or [Vitest](https://vitest.dev/) and [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/).

## 📄 License

TODO: Add license information (e.g., MIT, Apache 2.0).
