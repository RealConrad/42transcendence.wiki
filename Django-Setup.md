## Django Setup Instructions
> NOTE: I am assuming everyone is working on Mac/Linux, im not bothered to check if this works on Windows

## Table of contents
- [Installing Postgres](#installing-postgresql)
- [Setting up Django](#setting-up-django)

The following instructions demonstrates how to setup Django and PostgreSQL.

## Installing PostgreSQL

1. Install PostgreSQL
    ```bash
    brew update
    brew install postgresql
    ```

2. Start up the PostgreSQL server
    ```bash
    brew services start postgresql
    ```

## Setting up Django
1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/42transcendence.git
    cd 42transcendence
    ```

2. Create .env file
    ```bash
    touch .env
    ```

3. Add the following elements to the env:
    ```.env
    DB_HOST=localhost
    DB_PORT=5432
    DB_NAME=db_name
    DB_USER=your_user
    DB_PASSWORD=password
    ```

4. Create the virtual environment
    ```bash
    python3 -m venv backend/venv
    ```

5. Run the virtual environment
    ```bash
    source backend/venv/bin/activate
    ```

6. Install dependencies:
    > NOTE: Ensure you have postgres install before running this, else you will get an error. 
    ```bash
    pip install -r requirements.txt
    ```

7. Sync settings with db
    ```bash
    python backend/manage.py migrate
    ```

8. Run the development server:
    ```bash
    python backend/manage.py runserver
    ```
