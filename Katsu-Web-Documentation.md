# Welcome to the Katsu Web Documentation


## Table of Contents

- [Overview](#Overview)
- [Project Setup](#Project_Setup)
- [Environment Variables](#Environment_Variables)
- [Testing](#Testing)
- [Contributing](#Contribution_Guidelines)

## Relevant Links
* [Link to Repo](https://github.com/spacesio-org/Katsu-web)
* [Dev Link](https://dev--katsu-web.netlify.app)



# Overview

Katsu Microfinance Bank is a comprehensive banking solutions for individuals and businesses offering the following functionalities

- Customer Registration
- Customer Login
- Account Overview
- Transaction Management
- Loan Management
- Savings and Investment
- Bills Payment
- Staff Management
- Account Settings

## Built With

- [Next.js](https://nextjs.org/)
- [Material UI](https://mui.com/material-ui/getting-started/)
- [Tailwind CSS](https://tailwindcss.com/)


## Project Structure.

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



# Project_Setup

To get a local copy up and running, please follow these simple steps.

## Prerequisites

Here is what you need to be able to run Katsu-web

-   [Node.js (Version: >=18.x)](http://nodejs.org)
-   [Yarn](https://classic.yarnpkg.com/lang/en/docs/)

## Setting up the project (First time)

1. Clone the repository

    ```sh
    git clone https://github.com/spacesio-org/Katsu-Web.git
    ```

2. Install required dependencies

    ```sh
    yarn install # install dependencies
    ```

## Running Application

You can run the application by following these simple steps:


1. Set Up Your `.env` Files **(Skip this step if your .env files are already configured)**

    - Create a .env file in the application folder
    - Copy the contents of the `.env.example` file into your new `.env` file and provide the appropriate values for the environment variables, e.g., NEXT_PUBLIC_ENV_NAME = ENV_VALUE

2. Start the Development Server

   - Run the following command to start the applications in a development environment:

    ```sh
    yarn dev 
    ```

   This will start the applications on:

   - http://localhost:3000
  
3. Build and Start for Production

   - To build and run the application in a production environment, execute the following commands:

    ```sh
    yarn build
    yarn start
    ```


## Installing packages

For example:

1. `yarn add dayjs`: installs `dayjs` into the project

2. `yarn remove dayjs`: removes `dayjs` from the project


## Environment_Variables


The following environment variables are required. Copy the variables listed below into your .env file and provide the appropriate values for each.


- `COUNTRY_CODE=`
- `TENANT_ID=`
- `API_URL=`
- `ENCRYPT_KEY=`
- `ENABLE_FIXED_DEPOSIT=true`
- `ENABLE_PERSONAL_ACCOUNT=true`
- `ENABLE_BILLS_PAYMENT=true`
- `SUPPORT_EMAIL='info@katsumfb.com'`
- `SUPPORT_PHONE = '+2347005287872'`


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


