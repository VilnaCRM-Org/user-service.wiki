# Getting Started Guide

Welcome to the User Service, a modern PHP microservice for user management, including registration and authentication. This guide will help you set up the service, configure it, and quickly get started with its basic functionalities.

## Installation Instructions

### Prerequisites

Before you begin, ensure you have the following installed on your system:
- Docker
- Docker Compose
- Git

### Steps

1. **Clone the Repository**

   Start by cloning the repository to your local machine:

   ```bash
   git clone https://github.com/VilnaCRM-Org/user-service.git
   cd user-service
   ```

   If you're using Windows, make sure to run these commands beforehand:

    ```bash
   git config --global core.autocrlf input
   git config --global core.eol lf
   ```

2. **Start the project**

   Use the make command to start the project:

   ```bash
   make start
   ```
    
   That's it! Now you can service is ready for work.

3. **Configuration**

    Configuration is managed through environment variables. You can copy `.env` to `.env.local` and customize the environment variables for local development. 
    Here's an example configuration:

    ```bash
    DB_ROOT_PASSWORD=root
    DB_NAME=db
    DB_PORT=3306
    DATABASE_URL="mysql://root:$DB_ROOT_PASSWORD@database:$DB_PORT/$DB_NAME"
    ```


4. **Quick start guide**

    Once the service is up and running, you can check these URLs for a list of available endpoints and detailed info about them.

   [REST API docs](https://localhost/api/docs)

   [GraphQL docs](https://localhost/api/graphql/graphql_playground)
 