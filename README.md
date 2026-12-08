# Ex08 CAMU Schedule using Bootstrap
## Date:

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
<!DOCTYPE html>
<html>
<head>
<title>CAMU Schedule</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
<style>
body{background:#f8f9fa}
.header{background:#0d6efd;color:white;padding:25px;border-radius:0 0 20px 20px}
</style>
</head>
<body>

<div class="header text-center">
<h2>CAMU - Class Schedule</h2>
<p>II Year - Computer Science | Semester 3</p>
</div>

<div class="container mt-4">
<div class="row">
<div class="col-md-12">
<div class="card shadow">
<div class="card-header bg-primary text-white">
<b>Weekly Time Table</b>
</div>
<div class="card-body p-0">
<div class="table-responsive">
<table class="table table-bordered table-striped table-hover text-center mb-0">
<thead class="table-dark">
<tr>
<th>Day</th>
<th>9:00 - 9:50<br>Period 1</th>
<th>10:00 - 10:50<br>Period 2</th>
<th>11:00 - 11:50<br>Period 3</th>
<th>12:00 - 12:50<br>Period 4</th>
<th>2:00 - 3:30<br>Lab</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>Monday</b></td>
<td>Web Technology</td>
<td>DBMS</td>
<td>Maths</td>
<td>English</td>
<td class="bg-warning">Web Lab</td>
</tr>
<tr>
<td><b>Tuesday</b></td>
<td>DBMS</td>
<td>Maths</td>
<td>Web Technology</td>
<td>Python</td>
<td class="bg-warning">DBMS Lab</td>
</tr>
<tr>
<td><b>Wednesday</b></td>
<td>Python</td>
<td>Web Technology</td>
<td>DBMS</td>
<td>Maths</td>
<td class="bg-info">Library</td>
</tr>
<tr>
<td><b>Thursday</b></td>
<td>Maths</td>
<td>Python</td>
<td>English</td>
<td>DBMS</td>
<td class="bg-warning">Python Lab</td>
</tr>
<tr>
<td><b>Friday</b></td>
<td>English</td>
<td>DBMS</td>
<td>Python</td>
<td>Web Technology</td>
<td class="bg-success text-white">Seminar</td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
</div>

<div class="row mt-4">
<div class="col-md-4">
<div class="card text-center shadow">
<div class="card-body">
<h5>Today's Class</h5>
<p class="text-primary"><b>Web Technology - 9:00 AM</b></p>
<button class="btn btn-primary w-100">Join Class</button>
</div>
</div>
</div>
<div class="col-md-4">
<div class="card text-center shadow">
<div class="card-body">
<h5>Attendance</h5>
<p><b>85%</b></p>
<div class="progress"><div class="progress-bar bg-success" style="width:85%"></div></div>
</div>
</div>
</div>
<div class="col-md-4">
<div class="card text-center shadow">
<div class="card-body">
<h5>Next Exam</h5>
<p class="text-danger"><b>DBMS - Monday</b></p>
<button class="btn btn-outline-danger w-100">View Syllabus</button>
</div>
</div>
</div>
</div>

<p class="text-center text-muted mt-4">CAMU Schedule App - Created using Bootstrap</p>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```


## OUTPUT:
<img width="1357" height="715" alt="Screenshot 2026-12-08 190741" src="https://github.com/user-attachments/assets/44bda1ae-d19c-40e8-bf4e-b8a4b0985eee" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
