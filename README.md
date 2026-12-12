EX-02  ORM Web Application
## AIM:

To develop a Django Application to store and retrieve data from a Course Registration Database using ORM.

## DESIGN STEPS:

STEP 1:
Clone the problem from GitHub

STEP 2:
Create a new app in Django project

STEP 3:
Enter the code for admin.py and models.py

STEP 4:
Detect changes and create migration files that describe how to modify the database schema

STEP 5:
Execute the migration files and update the database schema to match your Django models

STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

STEP 7:
Apply the migration files of the created app to the database

STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM:
```html

<!DOCTYPE html>
<html>
<head>
    <title>Course Registration</title>
</head>
<body>

    <h1>Course Registration System</h1>

    <h2>Register a Student</h2>

    <form method="POST">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit">Register</button>
    </form>

    <hr>

    <h2>Registered Students</h2>

    <table border="1" cellpadding="10">
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Course</th>
            <th>Course Code</th>
            <th>Date</th>
            <th>Status</th>
        </tr>

        {% for student in registrations %}
        <tr>
            <td>{{ student.id }}</td>
            <td>{{ student.student_name }}</td>
            <td>{{ student.email }}</td>
            <td>{{ student.course_name }}</td>
            <td>{{ student.course_code }}</td>
            <td>{{ student.registration_date }}</td>
            <td>{{ student.status }}</td>
        </tr>
        {% endfor %}

    </table>

</body>
</html>
```
## OUTPUT:

<img width="1672" height="941" alt="Django Course Registration Dashboard" src="https://github.com/user-attachments/assets/bb08546f-f88a-4d02-8748-e2e3f3d53805" />

## RESULT:

Thus, the program for creating a Course Registration Database  using ORM has been executed successfully.
