# Ex02 Django ORM Web Application
## Date: 05-12-2026

## AIM
To develop a Django Application to manage an online food delivery platform like Zomato / Swiggy using Object Relational Mapping (ORM)
## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
<!DOCTYPE html>
<html>
<head>
    <title>Online Food Delivery</title>
    <style>
        body {
            font-family: Arial;
            background-color: #f5f5f5;
            text-align: center;
        }

        h1 {
            color: #e65100;
        }

        table {
            margin: auto;
            width: 85%;
            border-collapse: collapse;
            background: white;
        }

        th, td {
            padding: 12px;
            border: 1px solid #ddd;
        }

        th {
            background-color: #e65100;
            color: white;
        }
    </style>
</head>

<body>

    <h1>Online Food Delivery System</h1>
    <h3>Available Food Items</h3>

    <table>
        <tr>
            <th>Food Name</th>
            <th>Restaurant</th>
            <th>Category</th>
            <th>Price</th>
            <th>Rating</th>
            <th>Availability</th>
        </tr>

        {% for food in foods %}
        <tr>
            <td>{{ food.food_name }}</td>
            <td>{{ food.restaurant_name }}</td>
            <td>{{ food.category }}</td>
            <td>₹{{ food.price }}</td>
            <td>{{ food.rating }}</td>
            <td>{{ food.is_available|yesno:"Available,Not Available" }}</td>
        </tr>
        {% endfor %}

    </table>

</body>
</html>


## OUTPUT
<img width="1857" height="862" alt="Screenshot 2026-12-05 105924" src="https://github.com/user-attachments/assets/2d132bfe-e4af-4c7f-874a-d0b265c32dea" />



## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
