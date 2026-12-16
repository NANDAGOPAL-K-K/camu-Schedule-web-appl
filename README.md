# Ex08 CAMU Schedule using Bootstrap
## Date:6/12/26

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>SLOT - TIMETABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <CENTER>

<h1>SLOT TIME TABLE - NANDAGOPAL K K(26017428)</h1>
<table class="table" table-striped >
    <tr class="bg-primary">
        <th>DAY/TIME</th>
        <th>MONDAY</th>
        <th>TUESDAY</th>
        <th>WEDNESDAY</th>
        <th>THURSDAY</th>
        <th>FRIDAY</th>
        <th>SATURDAY</th>
    <tr class="bg-warning">
        <td>8 - 9:30</td>
        <td >PY</td>
        <td >PY</td>
        <td >PY</td>
        <td>FREE</td>
        <td >STAT</td>
        <td >FREE</td>
       
    </tr>
    <tr class="bg-danger">
        <td >9:45 - 11:15</td>
        <td >CA</td>
        <td >FWAD</td>
        <td >FREE</td>
        <td >STAT</td>
        <td >FWAD</td>
        <td >FREE</td>
    </tr>
    <tr class="bg-success">
        <td >1:15 - 2:45</td>
        <td >FWAD</td>
        <td>BEEE</td>
        <td >FREE</td>
        <td >JAP</td>
        <td >FREE</td>
        <td >JAP</td>
    </tr>
    <tr class="bg-primary">
        <td >3 - 4:30</td>
        <td >FREE</td>
        <td >FREE</td>
        <td >CA</td>
        <td >FREE</td>
        <td >FREE</td>
        <td >FREE</td>
    </tr>




    
</table>
</center>
<br>
<center>
<table class="table" table-striped>
    <tr class="bg-primary" >
        <th> S.NO </th>
        <th>SUBJECT CODE</th>
        <th>SUBJECT NAME </th>
     </tr>
     <tr class="bg-primary">
        <td>1.</td>
        <td>19AI414</td>
        <td>Fundamentals of web application development(FWAD)</td>
     </tr>
     <tr class="bg-success">
        <td>2.</td>
        <td>19AI301</td>
        <td>Python programming(PYTHON)</td>
        
     </tr>
     <tr class="bg-danger">
        <td>3.</td>
        <td>19CS305</td>
        <td>COMPUTER ARCHITECTURE</td>
     </tr>
     <tr class="bg-warning">
        <td>4.</td>
        <td>19GE624</td>
        <td>JAPANESE(JAP)</td>
     </tr>
     <tr class="bg-danger">
     <td>5.</td>
     <td>19AI302</td>
     <td>Statistics and numerical methods(STAT)</td>
     </tr>
     <tr class="bg-primary">

    <td>6.</td>
    <td>19EE305</td>
    <td>Basic electrical,electronics and measurement Engineering(BEEE)</td>
   </tr>

</table>
</center>

    </body>
</html>




```

## OUTPUT:
![alt text](<Screenshot (74).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
