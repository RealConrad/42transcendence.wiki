## Django Setup Instructions
> NOTE: I am assuming everyone is working on Mac/Linux, im not bothered to check if this works on Windows

Install Python 3, yes - version 3 of python. Figure out how to install it yourself.

## Table of contents
- [Installing Postgres](#installing-postgresql)
- [Setting up Django](#setting-up-django)
- [Django Concepts](#django-concepts)
- [PostgreSQL commands](#postgresql-commands)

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

3. Setup PostgreSQL with VSCode (OPTIONAL)
    1. Search for "PostgreSQL" and install the extension by Chris Kolkman
    2. Open Command Palette (Cmd+Shift+P)
    3. Search for "PostgreSQL: Add Connection"
    4. In the connection setup window fill out the following details (NOTE: They MUST match the details you provide in your .env file that you setup later)
        - Host
        - Port (5432 is default PostgreSQL port
        - Database name
        - User
        - Password
        - SSL you can disable
    5. Once you save you should be able to navigate to the PostgreSQL icon on the Explorer and you should see the newly create connection

## Setting up Django
1. Clone the repository:
    ```bash
    git clone https://github.com/RealConrad/42transcendence.git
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
    > To exit out of the virtual env, you can run: `deactivate`. HOWEVER - it's recommended to develop in this virtual environment.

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

## Django Concepts
### What is a 'view' in Django? 
A `view` is a component that receives web requests and returns web responses. It encapsulates the logic needed to process a user's request, interact with the database, and return the appropriate response. Views form part of the Model-View-Template (MVT) architecture that Django follows.

### Types of Views:
Function-Based Views (FBVs): 
- Function-based views are simple Python functions that take a web request and return a web response

Class-Based Views (CBVs): 
- Class-based views provide more structure and reusability by organizing view logic within classes. They can be extended and modified using inheritance, making them more flexible

Example of a simple `view` function:
```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello, world!")

```

Example of a simple `view` class:
```python
from django.http import HttpResponse
from django.views import View

class HomeView(View):
    def get(self, request):
        return HttpResponse("Hello, world!")
```

### What is a Serializer?
A serializer in Django REST Framework (DRF) is a component that is responsible for converting complex data types, such as Django models or querysets, into native Python data types that can then be easily rendered into `JSON`. Serializers also handle deserialization, allowing parsed data to be converted back into complex types, after first validating the incoming data.

Components of a Serializer:
- Fields: Define the data that will be included in the serialization process. These can be simple fields like CharField, EmailField, etc., or complex fields related to model relationships.
- Validation: Ensure that the incoming data meets certain criteria before it is accepted and processed. Custom validation methods can be added for individual fields or for the whole serializer.

Read more [here](https://www.django-rest-framework.org/api-guide/serializers/)


## PostgreSQL Commands
Connect to PostgreSQL via terminal: 
```bash
psql postgres
```

Exit postgres:
```bash
\q
```

List all users
```sql
SELECT username, email FROM auth_user;
```

Delete a user from your database
```sql
DELETE FROM token_blacklist_outstandingtoken WHERE user_id = (SELECT id FROM auth_user WHERE username = 'your_user_name');
```
```sql
DELETE FROM auth_user WHERE username = 'your_user_name';

```