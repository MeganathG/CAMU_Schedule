# Ex08 CAMU Schedule using Bootstrap
## Date:9.12.26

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
gopi.html

<html>
    <head>
        <title></title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body >
        
        </center>
        <h1 align="center"><b>FIRST SEMESTER TIMETABLE</b></h1>
        <h3 align="center"><b>G.Meganath { REF NO: (26019301) }</b></h3>
        <table class="table table-bordered">
        
            <tr class="bg-success" align="center">
                <th class="bg-primary">Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr align="center">
                <td class="bg-warning">8:00-9:30</td>
                <td>PYT</td>
                <td>PYT</td>
                <td>FWAD</td>
                <td>ENG</td>
                <td>EDM</td>
                <td>CA</td>        
            <tr align="center">
                <td class="bg-info">9:45-11:15</td>
                <td>FWAD</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>CA</td>
                <td>FREE</td>
                <td>EEE</td>
            </tr>
            <tr align="center">
                <td class="bg-white">11:30-12:15</td>
                <td colspan="4">MENTOR MEET</td>
                <td>FREE</td>
                <td>MENTOR MEET</td>
            </tr>
            <tr align="center">
                <td class="bg-dark">12:15-1:00</td>
                <td>FREE</td>
                <td colspan="5">LUNCH</td>
            </tr>
            <tr align="center">
                <td class="bg-danger">1:15-2:45</td>
                <td>FREE</td>
                <td>FWAD</td>
                <td>PYT</td>
                <td>EDM</td>
                <td>FREE</td>
                <td>ENG</td>
            </tr>
            <tr align="center">
                <td class="bg-success">3:00-4:30</td>
                <td colspan="6">FREE</td>
            </tr>
        </table> 
    </body>
</html>

```

## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
