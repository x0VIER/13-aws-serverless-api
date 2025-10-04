# Lab 13: Serverless API with AWS Lambda & API Gateway

## Overview

This lab guides participants through building a fully serverless RESTful API using AWS Lambda and API Gateway, with Amazon DynamoDB as the backend database. This architecture demonstrates how to create scalable, cost-effective, and highly available APIs without managing any servers, a key skill for modern cloud development.

## Technologies Used

*   AWS Lambda
*   AWS API Gateway
*   Amazon DynamoDB
*   AWS IAM (Identity and Access Management)
*   Python 3.x (for Lambda functions)
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Design and create a DynamoDB table.
*   Write AWS Lambda functions to perform CRUD operations on DynamoDB.
*   Configure API Gateway to expose Lambda functions as RESTful API endpoints.
*   Understand IAM roles and policies for securing serverless resources.
*   Test API endpoints using tools like Postman or `curl`.

## Lab Structure

```
.gitignore
README.md
lambda_functions/
├── create_item.py
├── get_item.py
├── update_item.py
└── delete_item.py
```

## Setup Instructions

1.  **AWS Account:** Ensure you have an active AWS account with appropriate permissions to create Lambda functions, API Gateways, DynamoDB tables, and IAM roles.
2.  **AWS CLI (Optional):** Install and configure the AWS Command Line Interface for programmatic interaction, though the AWS Management Console can be used for all steps.
3.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/13-aws-serverless-api.git
    cd 13-aws-serverless-api
    ```

## Lab Tasks

### Task 1: Create a DynamoDB Table

*   Create a new DynamoDB table named `Products`.
*   Define `ProductID` (String) as the Partition Key.
*   Add attributes for `Name` (String), `Description` (String), and `Price` (Number).

### Task 2: Develop AWS Lambda Functions

*   For each of the following operations, create a separate Python Lambda function in the `lambda_functions/` directory:
    *   `create_item.py`: Inserts a new item into the `Products` table.
    *   `get_item.py`: Retrieves an item by `ProductID`.
    *   `update_item.py`: Updates an existing item by `ProductID`.
    *   `delete_item.py`: Deletes an item by `ProductID`.
*   Each Lambda function should have an IAM role with permissions to access the `Products` DynamoDB table.
*   Ensure the Lambda functions are configured with appropriate handlers and runtime.

### Task 3: Configure API Gateway

*   Create a new REST API in API Gateway.
*   For each CRUD operation, create a corresponding API Gateway resource and method (e.g., `/products` with POST, GET, PUT, DELETE methods).
*   Integrate each API Gateway method with its respective Lambda function.
*   Enable CORS for the API to allow requests from web browsers.
*   Deploy the API to a new stage (e.g., `dev`).

### Task 4: Test the Serverless API

*   Use `curl` or a tool like Postman to test each of your API endpoints:
    *   **POST /products:** Create a new product.
    *   **GET /products/{product_id}:** Retrieve a product.
    *   **PUT /products/{product_id}:** Update a product.
    *   **DELETE /products/{product_id}:** Delete a product.
*   Verify that the operations correctly interact with your DynamoDB table.

## Expected Outcome

By the end of this lab, you will have a fully functional serverless REST API that can perform CRUD operations on a DynamoDB table. Your `README.md` should include the API Gateway endpoint, example `curl` commands for testing, and screenshots/output demonstrating successful API calls and DynamoDB interactions.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

