# Ex03 Time Table
## Date: 18/12/26

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
<!DOCTYPE html>
<html>
<head>
    <title>Time Table</title>
</head>
<body>

    <h2 align="center">SAVEETHA ENGINEERING COLLEGE</h2>
    <h3 align="center">SLOT TIME TABLE - S. Sriram (26004562)</h3>

    <table border="1" cellpadding="8" cellspacing="0" align="center">
        <tr bgcolor="#e0e0e0">
            <th>Day / Time</th>
            <th>8-10</th>
            <th>10-12</th>
            <th>12-1</th>
            <th>1-3</th>
            <th>3-5</th>
        </tr>
        <tr>
            <td>MONDAY</td>
            <td>Python</td>
            <td>HTML</td>
            <td rowspan="6" align="center">LUNCH</td>
            <td>MySQL</td>
            <td>Maths</td>
        </tr>
        <tr>
            <td>TUESDAY</td>
            <td>Maths</td>
            <td>MySQL</td>
            <td>Free Slot</td>
            <td>Python</td>
        </tr>
        <tr>
            <td>WEDNESDAY</td>
            <td>HTML</td>
            <td>Maths</td>
            <td>Python</td>
            <td>Free Slot</td>
        </tr>
        <tr>
            <td>THURSDAY</td>
            <td>MySQL</td>
            <td>Python</td>
            <td>HTML</td>
            <td>Maths</td>
        </tr>
        <tr>
            <td>FRIDAY</td>
            <td>Maths</td>
            <td>HTML</td>
            <td>Free Slot</td>
            <td>MySQL</td>
        </tr>
        <tr>
            <td>SATURDAY</td>
            <td>Python</td>
            <td>Free Slot</td>
            <td>Maths</td>
            <td>HTML</td>
        </tr>
    </table>

    <br>

    <table border="1" cellpadding="6" cellspacing="0" align="center">
        <tr bgcolor="#e0e0e0">
            <th>Course Code</th>
            <th>Course Name</th>
        </tr>
        <tr>
            <td>CS101</td>
            <td>Python</td>
        </tr>
        <tr>
            <td>CS102</td>
            <td>HTML</td>
        </tr>
        <tr>
            <td>CS103</td>
            <td>MySQL</td>
        </tr>
        <tr>
            <td>MA101</td>
            <td>Maths</td>
        </tr>
        <tr>
            <td>FS101</td>
            <td>Free Slot</td>
        </tr>
    </table>

</body>
</html>

## OUTPUT

<img width="2688" height="1512" alt="exp 3 re" src="https://github.com/user-attachments/assets/94c82278-a5fc-4d6b-a20d-7be9f4170a2c" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
