# **Lesson 01 — Project Setup & Custom User Model**



Beginner to Professional

Django RBAC Project



Today we'll build the foundation of our Role & Permission Based Login System.

**Project name:** `project01`

**Application name:** `account`

**Today's objective:** Create a custom User model using Django's `AbstractUser`, configure the project correctly, and prepare the database for authentication.

## **1. Understand what we're building**

Before writing code, understand these three concepts:

| Concept    | Purpose                     |
| ---------- | --------------------------- |
| User       | Stores account information  |
| Group      | Represents a role           |
| Permission | Controls what a user can do |

Our relationship will eventually look like this:

**User Model**

Username, email, password, status

**Group Model**

Admin, HR Manager, Manager, Employee

**Permission Model**

Add, view, change, delete

## **2. Create the Django project**

Open your terminal.

```bash
mkdir project01
cd project01

python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

Install Django:

```bash
python -m pip install Django
```

Check the installed version:

```bash
python -m django --version
```

Create the project:

```bash
django-admin startproject project01 .
```

Create the account application:

```bash
python manage.py startapp account
```

Your structure should now look like this:

```plaintext
project01/
│
├── account/
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
│
├── project01/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── venv/
└── manage.py
```

## **3. Configure&#x20;**`settings.py`

Open:

```plaintext
project01/settings.py
```

Find `INSTALLED_APPS` and add `account`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # Local applications
    'account',
]
```

Now, at the bottom of `settings.py`, add:

```python
# Custom User Model
AUTH_USER_MODEL = 'account.User'
```

**Why is this important?**

Django normally uses its built-in User model:

```python
django.contrib.auth.models.User
```

We're telling Django to use our own model instead:

```python
account.User
```

This configuration must happen before the first database migration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.djangoproject.com\&sz=32)

Django+1



## **4. Create Custom User Model**

Open:

```plaintext
account/models.py
```

Write this code:

```python

from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    """
    Custom User Model.

    Inherits Django's built-in authentication
    functionality through AbstractUser.
    """

    phone_number = models.CharField(
        max_length=20,
        blank=True,
        null=True
    )

    def __str__(self):
        return self.username

```

### **Understand the code**

**1. AbstractUser**

```python
from django.contrib.auth.models import AbstractUser
```

Django provides `AbstractUser` with existing authentication functionality.

It already includes:

- Username
- First name
- Last name
- Email
- Password
- Is active
- Is staff
- Is superuser
- Groups
- User permissions
- Last login

We don't need to recreate these fields.

**2. Custom User class**

```python
class User(AbstractUser):
```

We're extending Django's existing user functionality.

**3. Phone number**

```python
phone_number = models.CharField(
    max_length=20,
    blank=True,
    null=True
)
```

This is our additional field.

**4. String representation**

```python
def __str__(self):
    return self.username
```

This controls how a User object is displayed in Django Admin and other places.

For example:

```plaintext
bilal
ali
ahmad
```

## **5. Register Custom User in Admin**

Open:

```plaintext
account/admin.py
```

Add:

```python

from django.contrib import admin
from django.contrib.auth.admin import UserAdmin

from .models import User


@admin.register(User)
class CustomUserAdmin(UserAdmin):

    fieldsets = UserAdmin.fieldsets + (
        (
            'Additional Information',
            {
                'fields': ('phone_number',)
            }
        ),
    )

    add_fieldsets = UserAdmin.add_fieldsets + (
        (
            'Additional Information',
            {
                'fields': ('phone_number',)
            }
        ),
    )

```

This allows Django Admin to manage our custom user while retaining the built-in UserAdmin functionality.

## **6. Create database migrations**

Now save all files.

Run these commands one by one:

**Step 1 — Check project configuration**

```bash
python manage.py check
```

Expected result:

```plaintext
System check identified no issues (0 silenced).
```

**Step 2 — Create migration**

```bash
python manage.py makemigrations account
```

Expected result:

```plaintext
Migrations for 'account':
  account/migrations/0001_initial.py
    + Create model User
```

**Step 3 — Apply migrations**

```bash
python manage.py migrate
```

Django will create the necessary database tables, including authentication, permissions, groups and our custom User table.

## **7. Create administrator account**

Run:

```bash
python manage.py createsuperuser
```

Enter your details:

```plaintext
Username: bilal
Email address: bilal@example.com
Password:
Password (again):
```

Run the server:

```bash
python manage.py runserver
```

Open:

[Django Admin](http://127.0.0.1:8000/admin/?utm_source=chatgpt.com)

Login using your superuser credentials.

[Django Admin - Create User](https://images.openai.com/static-rsc-4/-fCY7w_jmIEK5wLMzVVZA0V2ku_DQktNrZKVm20AuMc50ZPwtpz6YysvB7QnBNbyWoafJCiL0116EN_XkYCeN-swTCuctiMa90tNFcWe9r_l-hjC-iY2N_glIrTF07SBvFotdqwhFWwmisLBtbkP7OSqnr4kYftDYbnD0S8WVUQ?purpose=inline)

[tutorialspoint.com](https://www.tutorialspoint.com/django/django_admin_create_user.htm?utm_source=chatgpt.com)

## **8. Lesson 01 — Final checklist**

**Your progress**

# **0/10**

Created project01 Django project

Created account application

Registered account in INSTALLED_APPS

Configured AUTH_USER_MODEL

Created custom User using AbstractUser

Added phone_number field

Registered User in Django Admin

Created and applied migrations

Created superuser

Successfully opened Django Admin

## **9. Test your understanding**

Answer these questions before Lesson 02:

**Lesson 01 Quiz**

4 MCQs

**1. Why are we using AbstractUser?**

To create HTML pages

To extend Django's built-in authentication functionality

To create database connections

Correct

AbstractUser provides existing user fields, password handling and authentication-related relationships.

**2. What does AUTH_USER_MODEL do?**

Selects the database

Defines the custom user model Django should use

Creates user passwords

Correct

It tells Django which model represents users throughout the project.

**3. Where do we define our custom User model?**

account/models.py

project01/urls.py

account/views.py

Correct

Django model classes are defined in models.py.

**4. What is the purpose of Groups?**

Store HTML templates

Represent collections of users and permissions

Store passwords

Correct

Groups are useful for implementing roles and assigning shared permissions.

Submit answers

## **Score: 4/4**

**Next lesson:** User Registration — we'll build registration forms with validation, password hashing, and proper user creation.

Reference: [Django 6.1 Authentication Documentation](https://docs.djangoproject.com/en/6.1/topics/auth/customizing/?utm_source=chatgpt.com). Latest official patch confirmed: Django 6.1.4.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.djangoproject.com\&sz=32)

Django+1



**Your task:** Complete Lesson 01 and tell me whether your Django Admin login works or share the error you encounter.