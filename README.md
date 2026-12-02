# Ex04 Time Table
# Date:02-12-2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table - YAZHINI V (26008645)</title>
</head>
<body>
    <IMG SRC="images.png"HEIGHT="100"WIDTH="500"BORDER=6>
    <h2>Saveetha Engineering College</h2>
    <h3>SLOT TIME TABLE - YAZHINI V (26008645)</h3>

    <table border="1">
        <tr BGCOLOR="YELLOW">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">8-10</td>
            <td>FWAD</td>
            <td>FWAD</td>
            <td>CYBER</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>PYTHON</td>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">10-12</td>
            <td>BEEE</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>CD</td>
        </tr>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">12-1</td>
            <td COLSPAN=6 ALIGN="CENTER">LUNCH</td>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">1-3</td>
            <td>FREE SLOT</td>
            <td>CYBER</td>
            <td>FREE SLOT</td>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">3-5</td>
            <td>EDM</td>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
            <td>FREE SLOT</td>
        </tr>
    </table>

    <h3>Subjects</h3>
    <table border="1">
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>19EE305</td>
            <td>Basic Electric, Electronics and Measurement Engineerng(BEEE)</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>19AI302</td>
            <td>Engineering Design And Modelling(EDM)</td>
        </tr>
        <tr>
            <td>4.</td>
            <td>19AI301</td>
            <td>Python Programming(PYTHON)</td>
        </tr>
        <tr>
            <td>5.</td>
            <td>19CS418</td>
            <td>Cyber Law and Compliance (CYBER)</td>
        </tr>
        <tr>
            <td>6.</td>
            <td>19EN101</td>
            <td>Communicative English (COMMUNICATIVE ENGLISH)</td>
        </tr>
        <tr>
            <td>7.</td>
            <td>19EY708</td>
            <td>Career Development Skills (CD)</td>

    </table>
</body>
</html>
```
# OUTPUT
![alt text](image.png)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
