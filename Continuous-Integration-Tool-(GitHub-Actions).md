# Continuous Intergration Testing Tool - Github Actions

## Author
Taufiq Islam (TI), Abrar Haneem (AH), Md. Soad Anam (SA)

## Overview
**Continuous integration (CI)** is a software development practice where developers regularly merge their code changes into a shared repository, often multiple times a day. Automated tools then build and test the code to ensure that new changes do not break the existing codebase. This helps in identifying and resolving integration issues early, improving code quality and accelerating development.<br>
**GitHub Actions** is a CI/CD (Continuous Integration/Continuous Delivery) automation tool built into GitHub. It allows you to create workflows that automate tasks like building, testing, and deploying your code. These workflows are triggered by events such as code pushes or pull requests. You define the workflow steps using YAML files in your repository, enabling easy integration with a wide range of tools and services.

## Advantages of Github Actions

- **Integrated with GitHub**: Directly built into GitHub, making it easy to manage workflows without needing third-party services.
- **Custom Workflows**: Allows for highly customizable workflows using YAML syntax to automate tasks like testing, building, and deployment.
- **Event-Driven**: Workflows can be triggered by various GitHub events such as pushes, pull requests, or issue creations.
- **Parallel Job Execution**: Supports running multiple jobs in parallel, reducing the time it takes for builds and tests to complete.
- **Built-in Marketplace**: Access to a large marketplace of pre-built actions to simplify setting up common tasks like deployments, linting, or notifications.
- **Cross-Platform Support**: Enables workflows to run on different operating systems like Linux, macOS, and Windows.
- **Secret Management**: Securely manages secrets like API keys or passwords within your repository for use in workflows.
- **Scalable and Fast**: Efficiently scales to accommodate larger projects, allowing quick feedback with each code change.

## **Creating a workflow with Github Actions to automate continuous intergration**

### **What is a Workflow?**
A **workflow** in GitHub Actions is a configurable automated process that can run on specific events, such as a code push, pull request, or on a schedule. Workflows are defined in `.yml` files within the `.github/workflows` directory in your repository. They are used to perform Continuous Integration (CI) and Continuous Delivery (CD) tasks like running tests, building your code, or deploying it.

### **Key Workflow Terms**:
- **`on:`**: This keyword specifies the **trigger events** that cause the workflow to run. Common triggers include:
  - `push`: Runs the workflow when code is pushed to the repository.
  - `pull_request`: Runs the workflow when a pull request is opened.
  
- **`jobs:`**: Workflows consist of **jobs** that define what tasks will be performed. Each job contains a series of **steps**.

- **`runs-on:`**: Specifies the **runner** or virtual environment in which the job will execute. The most common environment is `ubuntu-latest`.

- **`steps:`**: The actions that will be performed within a job. This can include:
  - Checking out the code.
  - Setting up dependencies (like Node.js).
  - Running scripts (e.g., tests or linters).

- **`uses:`**: This keyword allows you to use actions provided by GitHub or the community. Example: `actions/checkout@v3` is used to check out the code from your repository.

- **`run:`**: This keyword allows you to run shell commands or scripts. Example: `run: yarn install` will install your project's dependencies using Yarn.

---

## **Step-by-Step Guide to a Workflow**

### **Step 1: Setting up Github repository**
1. Ensure you have a GitHub repository where the workflow will be applied.
2. If you don’t have a repository, create a new one in GitHub.
3. Identify the events that should trigger the workflow (e.g., push, pull request).
4. Check for any dependencies or services your workflow may need (e.g., eslint, Mocha Chai, JSDoc etc.).
5. Prepare the necessary project files (e.g., source code, tests).


### **Step 2: Creating the Workflow File**

1. **Create a Directory for Workflows**:
   GitHub looks for workflows in the `.github/workflows` directory, so let’s create it:

   ```bash
   mkdir -p .github/workflows
   ```

2. **Create the Workflow Configuration File**:
   Inside the `workflows` directory, create a file named `nodejs.yml` (or another name of your choice):

   ```bash
   touch .github/workflows/nodejs.yml
   ```

3. **Write the Workflow**:
   Add the following YAML configuration to `nodejs.yml`. This file defines the steps for testing and linting the Node.js project:

   ```yaml
   name: Node.js CI  # Name of the workflow

   on:
     push:
       branches: [master]  # Trigger workflow on push to main branch
     pull_request:
       branches: [master]  # Trigger workflow on pull request to main branch

   jobs:
     build:
       runs-on: ubuntu-latest  # Run on an Ubuntu virtual environment

       strategy:
         matrix:
           node-version: [18.x, 20.x, 22.x]  # Test against multiple Node.js versions

       steps:
       - name: Checkout repository code
         uses: actions/checkout@v4  # Checkout the code

       - name: Set up Node.js
         uses: actions/setup-node@v4  # Set up Node.js
         with:
           node-version: ${{ matrix.node-version }}  # Use versions from the matrix

       - name: Install dependencies
         run: yarn install  # Install dependencies using Yarn

       - name: Lint the code
         run: yarn lint  # Run ESLint for linting

       - name: Run tests
         run: yarn test  # Run Mocha tests
   ```

---

## **Breakdown of the Workflow**

### **Trigger Events (`on:`)**:
- **`push:`**: The workflow will be triggered when code is pushed to the `master` branch.
- **`pull_request:`**: The workflow will be triggered when a pull request is made to the `master` branch.

### **Job (`jobs:`)**:
- **`build:`**: Defines the job to be run. In this case, it will install Node.js, run ESLint, and execute tests.
- **`runs-on:`**: The environment where the job will run. We are using `ubuntu-latest`, a Linux environment.
- **`strategy:`**: Defines the `matrix` strategy to test the project on multiple Node.js versions (18.x, 20.x, 22.x).

### **Steps (`steps:`)**:
- **`actions/checkout@v4`**: This action checks out the current version of the code from the repository.
- **`actions/setup-node@v4`**: Sets up the Node.js version for the workflow. The version is determined by the `matrix` strategy.
- **`yarn install`**: Installs the project dependencies using Yarn.
- **`yarn lint`**: Runs ESLint to check for coding standard violations.
- **`yarn test`**: Runs the Mocha tests to ensure the code works as expected.

---

## **Step 3: Testing the Workflow**

1. **Push Your Changes**:
   After setting up the workflow file, commit your changes and push them to GitHub.

   ```bash
   git add .
   git commit -m "Add GitHub Actions workflow"
   git push origin master
   ```

2. **View the Workflow in GitHub**:
   - Go to your GitHub repository.
   - Click on the **"Actions"** tab.
   - You should see your workflow running automatically under the **"Node.js CI"** name.

---

## **Step 4: Understanding the Workflow Logs**

Once the workflow runs, the logs will show whether each step passed or failed. This helps you understand where potential issues might lie in your code.

### **Pass Case Example**:

- **Screenshot of logs for a successful build**:
  - This is a successful workflow run showing all steps (Checkout, Setup Node.js, Install, Lint, Test) as passed.

  ```
  [[resources/images/github_actions_success.jpeg]]
  ```

### **Failure Case Example**:

- **Screenshot of logs for a failed build**:
  - This is a failure workflow showing a failure case (failed linting) and how the logs indicate the error.

  ```
  [[resources/images/github_actions_failure.jpeg]]
  ```

---

