# Ex02 Time Table:


## AIM:
To write a html webpage page to display your slot timetable.

## ALGORITHM:
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM:

~~~

<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>

<h2 align="center">Harish K</h2>

<table border="1" align="center" cellpadding="12">
    <tr>
        <th>Day</th>
        <th>Slot 1</th>
        <th>Slot 2</th>
        <th>Slot 3</th>
        <th>Slot 4</th>
    </tr>

    <tr>
        <td>Monday</td>
        <td>Python</td>
        <td>Maths</td>
        <td>English</td>
        <td>DBMS</td>
    </tr>

    <tr>
        <td>Tuesday</td>
        <td>Java</td>
        <td>Python</td>
        <td>Maths</td>
        <td>DBMS</td>
    </tr>

    <tr>
        <td>Wednesday</td>
        <td>English</td>
        <td>Java</td>
        <td>Python</td>
        <td>Maths</td>
    </tr>

    <tr>
        <td>Thursday</td>
        <td>DBMS</td>
        <td>Java</td>
        <td>English</td>
        <td>Python</td>
    </tr>

    <tr>
        <td>Friday</td>
        <td>Maths</td>
        <td>DBMS</td>
        <td>Java</td>
        <td>English</td>
    </tr>
</table>

</body>
</html>
~~~

## OUTPUT:

<img width="1546" height="917" alt="image" src="https://github.com/user-attachments/assets/42597384-f5c0-4118-95e2-5b148f14ac67" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
