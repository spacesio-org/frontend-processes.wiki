# Welcome to the Katsu Monorepo Documentation

This repository serves as the central hub for managing several frontend applications within the Katsu ecosystem.

## Table of Contents

- [Overview](#Overview)
- [Project Setup](#Project_Setup)
- [Environment Variables](#Environment_Variables)
- [Testing](#Testing)
- [Contributing](#Contribution_Guidelines)

##  Applications

The repository currently hosts the following Nextjs applications:

### Katsu Agency Banking
* [Link to Repo](https://github.com/spacesio-org/Katsu-web-mono/tree/dev/apps/agency-banking)
* [Dev Link](https://dev--katsu-agency-banking.netlify.app/)

### Katsu Admin Backoffice
* [Link to Repo](https://github.com/spacesio-org/Katsu-web-mono/tree/dev/apps/backoffice)
* [Dev Link](https://dev--katsu-admin-backoffice.netlify.app)


# Overview

This repository is a monorepo containing Next.js applications and shared packages. It is structured to facilitate scalability, maintainability, and code reuse across the applications.

## Built With

- [Next.js](https://nextjs.org/)
- [Material UI](https://mui.com/material-ui/getting-started/)
- [Tailwind CSS](https://tailwindcss.com/)


## Applications

### Katsu Agency Banking 

This Next.js dashboard is designed for Katsu agents, offering the following functionalities:

- Agent Registration
- Agent Login
- Account Overview
- Transaction Management
- Account Settings

### Katsu Admin Backoffice 

This multi-platform dashboard is specifically designed to support the admin operations of Katsu Agency Banking, Katsu Microfinance Bank, Trace, and Sabi, providing the following functionalities:

- Login
- Analytics
- Transaction Management
- Customer/Agent Management
- Kyc Management
- Terminal Management (Specifically for Katsu Agency Banking)
- Notification Management
- Audit Log Management


## Project Structure for each application.

This document outlines the project's directory structure and the purpose of each folder.

**Directories**

* **public/**: This directory stores static files that can be directly accessed by the web server. These files typically include images, fonts, and other assets that do not require processing by the server.

* **src/**: This directory houses the application's source code. It contains the following subdirectories:

    * **app/**: This directory contains React router pages that define the application's routes and components.

    * **components/**: This directory stores reusable React components that can be used throughout the application.

    * **hooks/**: This directory holds custom React hooks that encapsulate logic and side effects for components.

    * **lib/**: This directory contains utility functions and schemas that provide general-purpose functionality for the application.

    * **assets/**: This directory stores icons and other media files used within the application.

    * **utils/**: This directory houses miscellaneous utility functions that do not neatly fit into other categories.

    * **services/**: This directory contains API services that handle communication with external data sources.

    * **shared/**: This directory stores shared components and utilities that are used across multiple parts of the application.

    * **providers/**: This directory holds providers for state management solutions like React Query.

    * **store/**: This directory contains the Zustand store that manages the application's global state.

    * **types/**: This directory contains TypeScript type definitions that provide type safety and code completion for the project.

* **.env.example**: This file provides an example of the environment variables that the application might require. You should copy the content of this file to `.env` and populate it with your actual environment variable values.

* **next.config.js**: This file contains the Next.js configuration for the application. It allows you to customize various aspects of Next.js behavior, such as routing, build settings, and more.

* **middleware**: This directory houses middleware functions that are used to intercept and modify incoming requests and outgoing responses. You can leverage middleware for authentication, logging, or other purposes.

* **package.json**: This file specifies the project's dependencies and scripts. It lists the required libraries and tools that the application needs to run, as well as scripts that can be used to build, test, and deploy the application.

This project structure promotes code organization, maintainability, and reusability, making it easier to collaborate on development and keep the codebase clean.


## Shared Packages

- **ESLint Configuration**: Centralized and reusable ESLint configurations for consistent code quality across the application.
- **Tailwind Configuration**: Shared Tailwind CSS configurations for maintaining a uniform design system throughout the application.
- **TypeScript Configuration**: Reusable TypeScript configurations to standardize type definitions and project structure.
- **UI Components**: A library of reusable user interface components to streamline development and ensure design consistency.


# Project_Setup

This repo uses [Turborepo](https://turborepo.org/docs).

All of our apps are in this [Turborepo](https://turborepo.org/docs), which make it easy to share packages and config between projects.

To get a local copy up and running, please follow these simple steps.

## Prerequisites

Here is what you need to be able to run Katsu-web-mono

-   [Node.js (Version: >=18.x)](http://nodejs.org)
-   [pnpm](https://pnpm.io/) version 9.x.x or higher

## Setting up the project (First time)

1. Clone the repository

    ```sh
    git clone https://github.com/spacesio-org/Katsu-web-mono.git
    ```

2. Go to the project folder

    ```sh
    cd Katsu-web-mono
    ```

3. Install the dependencies in the root of the repo.

    ```sh
    pnpm install # install dependencies
    ```

## Running Application individually

You can run any of the application individually by following these simple steps:

1. Go to the application folder

-   **Agency Banking**

    ```sh
    cd apps/agency-banking
    ```

-   **Back Office**

    ```sh
    cd apps/backoffice
    ```

2. Set up your `.env` file within the application folder

    - Create a `.env` file
    - Copy the contents of `.env.example` to your newly created `.env` file and supply the environment variables values i.e NEXT_PUBLIC_ENV_NAME = ENV_VALUE

3. After that you can start Start the server in a development environment, by running the following command:

    ```sh
    pnpm dev 
    ```

   This will start the applications on:

   - http://localhost:3000 for Agency Banking
   - or
   - http://localhost:3001 for Back Office

4. For a production build, the following command:

    ```sh
    yarn build
    yarn start
    ```

## Running Applications simultaneously

You can run all the applications simultaneously by following these simple steps:

1. Navigate to the Root Directory

      - Ensure that you are in the root directory of the repository.

2. Set Up Your `.env` Files **(Skip this step if your .env files are already configured)**

    - Create a .env file in the corresponding application folder, such as apps/agency-banking/.env or apps/backoffice/.env
    - Copy the contents of the `.env.example` file into your new `.env` file and provide the appropriate values for the environment variables, e.g., NEXT_PUBLIC_ENV_NAME = ENV_VALUE

3. Start the Development Server

   - Run the following command from the root directory to start the applications in a development environment:

    ```sh
    pnpm dev 
    ```

   This will start the applications simultaneously on:

   - http://localhost:3000 for Agency Banking
   - and
   - http://localhost:3001 for Back Office


4. Build and Start for Production

   - To build and run the applications in a production environment, execute the following commands from the root directory:

    ```sh
    yarn build
    yarn start
    ```


## Installing packages

Installing a package in a specific workspace requires you to move to the workspace and then run the install command.

For example:

1. `cd packages/ui`: move to the `ui` workspace
2. `pnpm add dayjs`: installs `dayjs` into `ui` workspace

3. `cd apps/agency-banking`: move to the `agency-banking` workspace
4. `pnpm add dayjs`: installs `dayjs` into `agency-banking` workspace



# Environment_Variables

## Agency Banking

The following environment variables are required. Copy the variables listed below into your .env file and provide the appropriate values for each.

-   `NEXT_PUBLIC_ENCRYPT_KEY`
-   `NEXT_PUBLIC_COUNTRY_CODE`
-   `NEXT_PUBLIC_KATSU_MFB_WEBSITE_URL`
-   `NEXT_PUBLIC_TENANT_ID`
-   `NEXT_PUBLIC_API_URL`

## Backoffice

The following environment variables are required. Copy the variables listed below into your .env file and provide the appropriate values for each.

-   `NEXT_PUBLIC_MSAL_GRAPH_ENDPOINT`
-   `NEXT_PUBLIC_MSAL_AUTHORITY`
-   `NEXT_PUBLIC_MSAL_CLIENT_ID`
-   `NEXT_PUBLIC_MSAL_REDIRECT_URI`
-   `NEXT_PUBLIC_COUNTRY_CODE`
-   `NEXT_PUBLIC_API_URL`
-   `NEXT_PUBLIC_ENCRYPT_KEY `
-   `NEXT_PUBLIC_KATSU_WEB_TENANT_ID`
-   `NEXT_PUBLIC_TENANT_ID`



# Testing

## Unit Testing

Coming Soon!!!!!!

## E2E Testing

Coming Soon!!!!!!



# Contribution_Guidelines

Please follow the guidelines below to ensure a smooth collaboration.

---

## Onboarding Process

### Request Repository Access
- Ensure you have the necessary permissions to access the repository.

### Set Up Your Development Environment
- Clone the repository and install the required dependencies.
- Refer to the [Project Setup](#Project_Setup) for instructions.

### Create a New Branch for Your Work
- Always work on a separate branch to keep `dev` clean.
- Ensure your code is consistent with existing patterns.

### Submit Pull Requests (PRs)
- Open a PR to `dev` for review and feedbacks.

---

## Branch Naming Conventions

Follow these naming conventions to keep branches organized:

- **Feature Implementation**: `feature/feature-name` or `feat/feature-name`
- **Bug Fixes**: `fix/bug-name` or `bug-fix/bug-name`

---

## Pull Request Process

To ensure efficient collaboration, follow these steps when creating a PR:

### Create a New Branch
- Start by branching from the `dev` branch.

### Make Your Changes
- Implement your feature, fix, or update.
- Write clear and concise code.

### Test Thoroughly
- Verify functionality with tests or manual validation.

### Submit Your PR to Dev branch
- Provide a detailed description of your changes.
- Link relevant issues if applicable.

### Await Code Review
- Address any feedback or requested changes promptly.

### Merging
- Reach out to the tech lead for further instructions.

---


