# CI/CD Pipeline Project with GitHub Actions

This project demonstrates a beginner-friendly CI/CD pipeline using **GitHub Actions**, **Node.js**, and **Express**. It is designed to showcase DevOps automation concepts suitable for entry-level roles.

## 🚀 Project Overview

The application is a lightweight Node.js web server built with Express. It includes simple API routes and unit tests to verify its functionality. The core focus of this project is the automation of the build, test, and deployment phases using a CI/CD pipeline.

## ⚙️ CI/CD Workflow Explanation

The pipeline is defined in `.github/workflows/ci-cd.yml` and consists of two main jobs:

### 1. Build and Test
- **Checkout**: Pulls the latest code from the repository.
- **Setup Node.js**: Configures the environment with the specified Node.js version.
- **Install Dependencies**: Runs `npm install` to set up all necessary libraries.
- **Run Tests**: Executes `npm test` using Jest to ensure the code is bug-free.
- **Build Verification**: Runs a build simulation to ensure the project can be bundled.

### 2. Simulated Deployment
- This job only runs if the **Build and Test** job passes successfully.
- It simulates the steps involved in a real-world deployment, providing a clear understanding of the "Continuous Deployment" phase.

## 🛠️ Technologies Used
- **Language**: Node.js
- **Framework**: Express.js
- **Testing**: Jest & Supertest
- **Automation**: GitHub Actions (YAML)

## 📖 How to Run Locally

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.
- [Git](https://git-scm.com/) for version control.

### Steps
1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd ci-and-cd-pipeline
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Run the server**:
   ```bash
   npm start
   ```
   The server will be available at `http://localhost:3000`.
4. **Run tests**:
   ```bash
   npm test
   ```

## 🧠 DevOps Automation Concepts
- **Continuous Integration (CI)**: Automatically testing and building code on every commit to catch issues early.
- **Continuous Deployment (CD)**: Automatically preparing or deploying the code once the build and tests pass.
- **Infrastructure as Code (IaC)**: Using YAML files to define the automation environment.
