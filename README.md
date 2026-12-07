# Ex04 Time Table
# Date:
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
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My College Timetable</title>

<style>
body {
    font-family: Georgia, serif;
    background: #ede7fb;
    margin: 0;
    padding: 10px;
}

.wrapper {
    max-width: 900px;
    margin: auto;
    background: white;
    padding: 15px 20px 25px;
    border: 2px solid #7e4fb5;
}

/* HEADER */
.header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    border-bottom: 3px solid #7e4fb5;
    padding-bottom: 12px;
    margin-bottom: 15px;
}

.logo {
    height: 80px;
}

.college {
    flex: 1;
    text-align: center;
}

.college h1 {
    margin: 0;
    color: #1f3a93;
    font-size: 30px;
}

.tag {
    display: inline-block;
    background: #c0392b;
    color: white;
    font-size: 14px;
    font-weight: bold;
    padding: 2px 10px;
}

.college p {
    margin: 4px 0;
    color: #1f3a93;
    font-size: 14px;
}

.code {
    background: #1f3a93;
    color: white;
    text-align: center;
    padding: 8px 14px;
}

.code small {
    display: block;
    font-size: 14px;
    font-weight: bold;
}

.code b {
    font-size: 38px;
}

h2 {
    text-align: center;
    color: #6a2fa0;
    margin: 10px 0 15px;
    text-transform: uppercase;
}

/* TIMETABLE */
table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    font-size: 13px;
    text-align: center;
    table-layout: fixed;
}

th, td {
    border: 1px solid #7e4fb5;
    padding: 8px 6px;
}

thead th {
    background: #7e4fb5;
    color: white;
    text-transform: uppercase;
}

/* REDUCED DAY COLUMN */
.timetable th:first-child,
td.day {
    width: 85px;
    padding: 5px 3px;
    font-size: 12px;
}

td.day {
    background: #d9c8f0;
    font-weight: bold;
    text-transform: uppercase;
}

td.lunch {
    background: #f5d5e6;
    font-weight: bold;
    width: 45px;
}

td.mentor {
    background: #d6e6f7;
    font-weight: bold;
    width: 40px;
}

.vert {
    writing-mode: vertical-rl;
    text-orientation: upright;
    letter-spacing: 2px;
    margin: auto;
}

/* SUBJECT LIST */
.subjects {
    margin-top: 30px;
}

.subjects th {
    background: #d9c8f0;
    color: #3b1a66;
}

.subjects td.name {
    text-align: left;
    padding-left: 12px;
}
</style>
</head>

<body>
<div class="wrapper">

<!-- COLLEGE HEADER -->
<div class="header">

    <img class="logo" src="logo.png" alt="Saveetha Logo">

    <div class="college">
        <span class="tag">AUTONOMOUS</span>
        <h1>SAVEETHA ENGINEERING COLLEGE</h1>
        <p>Approved by AICTE | Affiliated to Anna University</p>
    </div>

    <div class="code">
        <small>TNEA CODE</small>
        <b>1216</b>
    </div>

</div>

<h2>My College Timetable</h2>

<!-- MAIN TIMETABLE -->
<table class="timetable">

<thead>
<tr>
    <th>Day</th>
    <th>08:00 - 09:29 AM</th>
    <th>09:45 - 11:14 AM</th>
    <th>11:30 AM - 12:15 PM</th>
    <th>12:15 - 12:59 PM</th>
    <th>01:15 - 02:44 PM</th>
    <th>03:00 - 04:29 PM</th>
</tr>
</thead>

<tbody>

<tr>
    <td class="day">Monday</td>
    <td>Fundamentals of</td>
    <td>Python Programming</td>
    <td class="lunch" rowspan="6"><div class="vert">LUNCH BREAK</div></td>
    <td class="mentor" rowspan="6"><div class="vert">SCOFT MENTOR MEET</div></td>
    <td>Free Period</td>
    <td>Computer Architecture</td>
</tr>

<tr>
    <td class="day">Tuesday</td>
    <td>Fundamentals of Web Application Development</td>
    <td>Free Period</td>
    <td>Calculus and Matrix Algebra</td>
    <td>Python Programming</td>
</tr>

<tr>
    <td class="day">Wednesday</td>
    <td>Digital Electronics</td>
    <td>Free Period</td>
    <td>BEEE</td>
    <td>Free Period</td>
</tr>

<tr>
    <td class="day">Thursday</td>
    <td>Career Development</td>
    <td>Free Period</td>
    <td>Free Period</td>
    <td>Computer Architecture</td>
</tr>

<tr>
    <td class="day">Friday</td>
    <td>Python Programming</td>
    <td>Free Period</td>
    <td>Free Period</td>
    <td>Free Period</td>
</tr>

<tr>
    <td class="day">Saturday</td>
    <td>Digital Electronics</td>
    <td>Calculus and Matrix Algebra</td>
    <td>Fundamentals of Web Application Development</td>
    <td>Free Period</td>
</tr>

</tbody>
</table>

<!-- SUBJECT DETAILS -->
<table class="subjects">

<thead>
<tr>
    <th style="width:70px">S. No.</th>
    <th style="width:150px">Subject Code</th>
    <th>Subject Name</th>
</tr>
</thead>

<tbody>
<tr>
    <td>1.</td>
    <td>19AI414</td>
    <td class="name">Fundamentals of Web Application Development (FWAD)</td>
</tr>

<tr>
    <td>2.</td>
    <td>26ODJ091</td>
    <td class="name">Python Programming (PY)</td>
</tr>

<tr>
    <td>3.</td>
    <td>26ODJ103</td>
    <td class="name">Computer Architecture (CA)</td>
</tr>

<tr>
    <td>4.</td>
    <td>19MA201</td>
    <td class="name">Calculus and Matrix Algebra (MAT)</td>
</tr>

<tr>
    <td>5.</td>
    <td>26ODJ123</td>
    <td class="name">Digital Electronics (DE)</td>
</tr>

<tr>
    <td>6.</td>
    <td>26ODJ019</td>
    <td class="name">Career Development (CD)</td>
</tr>

<tr>
    <td>7.</td>
    <td>26ODJ150</td>
    <td class="name">Basic Electrical and Electronics Engineering (BEEE)</td>
</tr>
</tbody>

</table>

</div>
</body>
</html>

```
# OUTPUT
<img width="1896" height="960" alt="image" src="https://github.com/user-attachments/assets/3a157d08-4006-40c6-a4c0-a2244625a0cb" />

<img width="1472" height="376" alt="image" src="https://github.com/user-attachments/assets/a52a7646-59e7-465a-86c6-864895c85f24" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
