# Getting Started with the Project

Welcome to the project setup guide! This document will help you configure the project locally on your machine, ensuring a smooth development experience. Follow the steps below to get everything up and running.

---

## ⚙️ Prerequisites

Before you begin, please ensure you have the following tools installed on your computer:

- **[GitHub Desktop](https://desktop.github.com/)** – A user-friendly application for managing Git repositories.
- **[Visual Studio Code](https://code.visualstudio.com/)** – A powerful and popular IDE for coding (or use your preferred IDE).
- **[Node.JS](https://https://nodejs.org/en)** – A runtime environment and library that is used for running web applications.
- **Environment Files** – These will be provided to you separately.

---

## 🚀 Step-by-Step Setup

### 1. Clone the Repository from GitHub

1. Navigate to the **Altzone Web-Pages** repository on GitHub and ensure you're on the `main` branch.
2. Click the **Code** button to reveal the repository URL.

   <img src="https://github.com/user-attachments/assets/08c19edb-15b9-47af-a1c3-4315a6e6cf9b" alt="Code button on GitHub" />

3. Confirm that the URL is correct, then select **Open with GitHub Desktop**.

   <img src="https://github.com/user-attachments/assets/8bcd78f7-b689-4228-a313-41c30b374c0c" alt="Open with GitHub Desktop" width="400" />

### 2. Set Up the Project Locally

1. In GitHub Desktop, verify the URL again and choose your preferred local directory for the project.
2. Click **Clone** to download the repository to your local machine.

   <img src="https://github.com/user-attachments/assets/fffcaa8d-72c8-4c20-a4a9-2c20c0d26682" alt="Clone in GitHub Desktop" width="600" />

### 3. Switch to the `dev` Branch

1. Once cloning is complete, switch to the `dev` branch (if you're a developer).
2. Click **Open in Visual Studio Code** to launch the project in your IDE.

   <img src="https://github.com/user-attachments/assets/a306e0ac-27d2-48cd-8c9f-b246035c3249" alt="Open in Visual Studio Code" width="400" />

### 4. Add Environment Files

1. In Visual Studio Code, navigate to the project folder named `frontend-next-migration`.
2. Add the provided `.env` file to the root directory of the project.

   <img src="https://github.com/user-attachments/assets/c6171361-cdd1-4ef8-9bac-5088485fd280" alt="Add .env file" width="400" />

---

## 🛠 Install Dependencies and Start the Project

Now that your project is set up, it’s time to install the necessary dependencies and start the development server. Choose the appropriate package manager for your setup:

> **Note:** The installation commands below are required only during the initial setup. If you have already installed the dependencies, you can skip this step.

### Commands

```bash
# Navigate to correct path (root directory where package manager runs)
cd frontend-next-migration

# Using npm
# Install dependencies
npm install
# If you are getting an error with this command you most likely are missing the package manager that comes with Node.JS. 
# Check that you have Node.JS installed by typing "node" in CMD
# If command reads "Welcome to Node.js" restart your computer and try again.

# Start the development server
npm run dev

# Using yarn
# Install dependencies
yarn install

# Start the development server
yarn dev

# Using pnpm (if you prefer pnpm)
# Install dependencies
pnpm install

# Start the development server
pnpm dev

```

If all steps have been successfully completed, you can now access the project at http://localhost:5173/.