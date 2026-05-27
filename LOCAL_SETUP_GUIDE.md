# Project Export & Setup Guide

This guide explains how to transfer your **Nexus Gaming E-commerce** project to another computer and run it successfully. 

There are two main ways to transfer the project: using **GitHub (Recommended)** or via **USB/Drive**.

---

## 1. Transferring the Project

### Method A: Via GitHub (Recommended)
Since you have already pushed this code to your GitHub repository, this is the easiest method.
1. On the **new computer**, install [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/).
2. Open a terminal (Command Prompt, PowerShell, or Git Bash).
3. Clone your repository by running:
   ```bash
   git clone https://github.com/Vivek-Gupta18/E-commerce-Gaming-site.git
   ```
4. Enter the project folder:
   ```bash
   cd E-commerce-Gaming-site
   ```

### Method B: Manual Copy (USB Drive / Zip File)
1. On your **current computer**, navigate to your project folder (`d:\code`).
2. **IMPORTANT:** Delete the `node_modules` folder and the `backend/node_modules` folder before copying. (These folders are huge, auto-generated, and specific to your current operating system, so you should not copy them).
3. Copy the entire folder to a USB drive or compress it into a `.zip` file.
4. Paste and extract the folder on your **new computer**.

---

## 2. Setting Up & Running the Project

Once the project files are on the new computer, follow these steps to get everything running. Remember that this is a **Full-Stack** application, meaning you have to start both the Backend (server) and the Frontend (website).

### Step 1: Install Node.js
Ensure the new system has [Node.js](https://nodejs.org/) installed. (Download the LTS version). Verify the installation by opening a terminal and typing `node -v` and `npm -v`.

### Step 2: Start the Backend (API Server)
The backend handles order processing and emails.
1. Open a terminal and navigate inside the `backend` folder:
   ```bash
   cd backend
   ```
2. Install the necessary server dependencies:
   ```bash
   npm install
   ```
3. Look for the `.env` file inside the `backend/` folder. It should contain your email credentials for order confirmations. **Note:** If you used Method A (GitHub), `.env` files are ignored by default. You will need to create a new `.env` file manually via Notepad in the `backend/` folder with:
   ```env
   EMAIL_USER=your_email@gmail.com
   EMAIL_APP_PASSWORD=your_app_password
   PORT=5000
   ```
4. Start the backend server:
   ```bash
   node server.js
   ```
   *(It should say "Server running on port 5000")*

### Step 3: Start the Frontend (Website)
Open a **second, separate terminal** for the frontend.
1. Make sure you are in the root directory of the project (`E-commerce-Gaming-site`).
2. Install the React frontend dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Look at the terminal output. It will give you a local web address (usually `http://localhost:5173`). Ctrl+Click that link to open your website in the browser!

---

### Summary of Commands (Quick Start)
Whenever you reboot your PC, open two terminals to run the site:

**Terminal 1 (Backend):**
```bash
cd backend
node server.js
```

**Terminal 2 (Frontend):**
```bash
npm run dev
```
