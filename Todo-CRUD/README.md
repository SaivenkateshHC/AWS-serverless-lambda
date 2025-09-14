# Serverless To-Do Application

This is a simple, serverless To-Do application built with React, Tailwind CSS, and a powerful AWS back end. It demonstrates a full-stack, end-to-end workflow from a front-end client to a scalable, serverless architecture.

---

### Key Technologies

* **Frontend**: React, Tailwind CSS, Axios
* **Backend**: AWS Lambda, API Gateway, DynamoDB

---

### How It Works

The application follows a standard REST API pattern to perform CRUD (Create, Read, Update, Delete) operations on a DynamoDB table.

* **React + Axios**: The front-end application handles user interactions and sends requests to the API Gateway. Axios is used to manage all API calls, including fetching, adding, and deleting tasks.
* **API Gateway**: This service acts as the public entry point for the application. It receives all HTTP requests from the front end and routes them to the appropriate Lambda function.
* **AWS Lambda**: A single Lambda function serves as the back-end logic. It is responsible for:
    * Handling different HTTP methods (`GET`, `POST`, `DELETE`, `PATCH`) to perform specific actions.
    * Connecting to the DynamoDB table to retrieve or modify data.
* **DynamoDB**: A fast and flexible NoSQL database that stores the To-Do list items. It provides a simple, scalable, and fully managed solution for storing the application's data.