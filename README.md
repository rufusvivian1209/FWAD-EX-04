EX-04 Slot Time Table using CSS and HTML

AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

PROGRAM

<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f0f4f8;
            text-align: center;
        }

        h1 {
            color: #172554;
        }

        table {
            width: 90%;
            margin: 30px auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 1px solid black;
            padding: 15px;
            text-align: center;
        }

        th {
            background-color: #2563eb;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #dbeafe;
        }

        .lunch {
            background-color: #fde68a;
            font-weight: bold;
        }
    </style>
</head>

<body>

<h1>MY COLLEGE SLOT TIME TABLE</h1>

<table>
    <tr>
        <th>Day</th>
        <th>8-10 AM</th>
        <th>10-12 PM</th>
        <th>12-1 PM</th>
        <th>1-3 PM</th>
        <th>3-5 PM</th>
    </tr>

    <tr>
        <td>Monday</td>
        <td>-</td>
        <td>Python</td>
        <td class="lunch">Lunch</td>
        <td>-</td>
        <td>Calculus & Matrix Algebra</td>
    </tr>

    <tr>
        <td>Tuesday</td>
        <td>FWD</td>
        <td>EMD</td>
        <td class="lunch">Lunch</td>
        <td>Calculus & Matrix Algebra</td>
        <td>Python</td>
    </tr>

    <tr>
        <td>Wednesday</td>
        <td colspan="5">Holiday</td>
    </tr>

    <tr>
        <td>Thursday</td>
        <td>English</td>
        <td>CA</td>
        <td class="lunch">Lunch</td>
        <td>FWD</td>
        <td>EMD</td>
    </tr>

    <tr>
        <td>Friday</td>
        <td colspan="5">No Classes</td>
    </tr>

</table>

</body>
</html>


views.py:
from django.shortcuts import render

def home(request):
    return render(request, 'timetable.html')


urls.py:
from django.contrib import admin
from django.urls import path
from timetable import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
]
OUTPUT
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/d80a831c-0720-4923-ab7a-262cf6c5abd3" />

RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.


