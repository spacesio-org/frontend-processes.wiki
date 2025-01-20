# Katsu Platform Documentation

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development](#development)
- [Deployment](#deployment)
- [Contributing](#contributing)

## Overview
This is a Next.js frontend monorepo, housing the Katsu tenant and Katsu platform admin. The Katsu tenant integrates diverse services, and accelerate product development through easy whitelabeling while the Katsu platform admin is the admin governing the Katsu tenant.

## Getting Started

### Prerequisites
- Node.js (18.0.0 or later)
- npm or yarn package manager
- Git

### Installation
1. Clone the repository:

git clone [https://github.com/spacesio-org/sabi-platform-web]


2. Navigate to the project directory:

cd [sabi-platform-web]


3. Install dependencies:

npm install
# or
yarn install


4. Set up environment variables:

cp .env.example .env.local

Edit `.env.local` with your configuration values.

5. Start the development server:

npm run dev or yarn dev


## Development

### Code Style
- We use ESLint for code linting
- Prettier for code formatting
- TypeScript for type checking

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build production application
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run test` - Run tests

## Deployment

### Build
To build the application for production:

npm run build


### Production Deployment
1. Build the application
2. Set up environment variables
3. Deploy to your hosting platform of choice (Vercel, Netlify, etc.)

## Contributing

### Onboarding Process
1. Request access to the repository
2. Set up your local development environment
3. Review coding standards and guidelines
4. Create a new branch for your feature/fix
5. Submit pull requests for review

### Branch Naming Convention
- Feature: `feat:feature-name`
- Bug Fix: `fix:bug-name`
- Work in Progress: `wip/feature-name`

### Pull Request Process
1. Create a branch from `main`
2. Make your changes
3. Test thoroughly
4. Submit PR with detailed description
5. Wait for code review
6. Address feedback
7. Merge after approval

## Additional Resources
- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://reactjs.org/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)


##Project Structure
```
├── app/                  # App router directory
│   ├── api/             # API routes
│   ├── (auth)/          # Authentication related routes
│   ├── (dashboard)/     # Dashboard routes
│   └── layout.tsx       # Root layout
├── components/          # Reusable components
│   ├── ui/             # UI components
│   └── features/       # Feature-specific components
├── lib/                # Utility functions and configurations
├── hooks/              # Custom React hooks
├── styles/             # Global styles
├── types/              # TypeScript type definitions
└── public/             # Static assets
```