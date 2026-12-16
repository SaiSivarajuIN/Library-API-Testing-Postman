![API Automation Testing](https://github.com/SaiSivarajuIN/Library-API-Testing-Postman/actions/workflows/api-testing.yml/badge.svg)

# Library API Testing – Postman & Newman

## 📌 Project Overview

This project demonstrates REST API testing and automation for a Library Management API using Postman and Newman.

It covers adding, retrieving, and deleting books, along with automated response validation, dynamic test data generation, data-driven testing setup, command-line execution, and HTML report generation.

## 🛠️ Tools & Technologies

- Postman
- Newman CLI
- Newman Reporter HTML Extra
- Node.js & npm
- JavaScript
- REST API
- JSON
- CSV
- Git & GitHub

## 📂 Project Structure

```text
Library-API-Testing-Postman/
│
├── newman/
│   └── Generated HTML Reports
├── BookTestAPIData.csv
├── LibraryAPI.postman_collection.json
├── LibraryEnvironment.postman_environment.json
└── README.md
```

## 🚀 API Endpoints

| Operation | Method | Endpoint |
|---|---|---|
| Add Book | POST | /Library/Addbook.php |
| Get Book | GET | /Library/GetBook.php |
| Delete Book | POST | /Library/DeleteBook.php |

## 🧪 Testing Features

- HTTP status code validation
- Response body validation
- Response header validation
- Response time validation
- JSON schema validation
- Dynamic ISBN generation
- Book ID validation
- Pre-request and post-response scripts
- Collection and environment variables
- CSV-based data-driven testing setup
- Command-line test execution
- HTML test report generation
- Test data cleanup

## ⚙️ Execute Using Postman

1. Clone or download this repository.
2. Open Postman.
3. Import the collection and environment JSON files.
4. Select the Library Environment.
5. Configure the required collection variables.
6. Open Collection Runner.
7. Select the CSV test data file if required.
8. Run the collection and verify the results.

## 💻 Newman CLI

Newman is a command-line interface (CLI) tool used to execute Postman collections directly from the terminal without opening the Postman application.

### Prerequisites

- Node.js
- npm

### Install Newman

```bash
npm install -g newman
```

### Verify Installation

```bash
newman --version
```

### 1. Execute a Postman Collection

```bash
newman run LibraryAPI.postman_collection.json
```

The required environment variables must be available for successful execution.

### 2. Execute a Collection with CSV Test Data

```bash
newman run LibraryAPI.postman_collection.json -d BookTestAPIData.csv -e LibraryEnvironment.postman_environment.json
```

### 3. Execute a Collection with an External Environment

```bash
newman run LibraryAPI.postman_collection.json -e LibraryEnvironment.postman_environment.json
```

### Newman Quick Reference

| Option | Description |
|---|---|
| run | Execute a Postman collection |
| -d | Provide external test data |
| -e | Provide an environment file |
| -r | Specify reporters |
| -n | Specify iteration count |

## 📊 Newman HTML Extra Reporter

Newman Reporter HTML Extra generates detailed HTML reports for API test execution.

### Install HTML Extra Reporter

```bash
npm install -g newman-reporter-htmlextra
```

### 4. Generate HTML Reports

Execute the collection with environment variables and generate an HTML report:

```bash
newman run LibraryAPI.postman_collection.json -e LibraryEnvironment.postman_environment.json -r htmlextra
```

Execute the collection with CSV test data, environment variables, and HTML reporting:

```bash
newman run LibraryAPI.postman_collection.json -d BookTestAPIData.csv -e LibraryEnvironment.postman_environment.json -r htmlextra
```

### Generate CLI and HTML Reports Together

```bash
newman run LibraryAPI.postman_collection.json -d BookTestAPIData.csv -e LibraryEnvironment.postman_environment.json -r cli,htmlextra
```

The generated HTML reports are stored in the `newman/` directory by default.

### Report Details

- Total requests
- Total iterations
- Passed and failed assertions
- Request and response details
- Response execution time
- Test execution summary

### Reports Preview

![Newman Report – Summary View](screenshots/newman1.png)

![Newman Report – Detailed View](screenshots/newman2.png)

## 🔄 CI/CD Automation – GitHub Actions

This project integrates GitHub Actions with Newman CLI to automate REST API testing.

### Workflow Features

- Automatic execution on push and pull requests.
- Manual workflow execution.
- Automated Node.js environment setup.
- Newman CLI installation.
- CSV-based data-driven testing.
- HTML Extra report generation.
- Test report artifact upload.

### Workflow Configuration

The workflow configuration is available at:

`.github/workflows/api-testing.yml`

### Execute Workflow Manually

1. Open the GitHub repository.
2. Navigate to the **Actions** tab.
3. Select **Library API Automation Testing**.
4. Click **Run workflow**.
5. Wait for test execution to complete.
6. Download the **Library-API-Test-Report** artifact.

### CI/CD Execution Flow

Push Code → GitHub Actions → Newman CLI → API Testing → HTML Report → Upload Artifact


## 🎯 Learning Outcomes

- REST API testing using Postman
- Automated API testing using JavaScript
- Dynamic test data generation
- Data-driven testing using CSV files
- Environment and collection variable management
- API automation using Newman CLI
- HTML test report generation
- Version control using Git and GitHub

## 👨‍💻 Author

**Sai**

API Testing | Software Testing | QA Automation

---

⭐ Feel free to star this repository if you find it useful.
