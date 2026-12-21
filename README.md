# Ex08 CAMU Schedule using Bootstrap
## Ref no:26017947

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
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    .top-bar, .footer-bar { background-color: #6a1b9a; color: white; }
    .table thead th { background-color: #d0a2f7; }
    .lunch { background-color: #ffffcc !important; }
  </style>
</head>
<body>

<div class="top-bar d-flex justify-content-between px-4 py-3">
  <h5 class="m-0 fw-bold">CAMU Schedule</h5>
  <span>Timetable</span>
</div>

<div class="container">
  <h2 class="text-center my-4 fw-bold">Student Class Timetable</h2>

  <div class="table-responsive">
    <table class="table table-bordered text-center align-middle">
      <thead>
        <tr>
          <th>Day</th><th>9:00-10:00</th><th>10:00-11:00</th><th>11:00-12:00</th><th>12:00-1:00</th><th>2:00-3:00</th><th>3:00-4:00</th>
        </tr>
      </thead>
      <tbody>
        <tr><th>Monday</th><td>Mathematics</td><td>Python</td><td>English</td><td class="lunch">Lunch</td><td>Physics</td><td>Python Lab</td></tr>
        <tr><th>Tuesday</th><td>Physics</td><td>Mathematics</td><td>Python</td><td class="lunch">Lunch</td><td>ICT</td><td>English</td></tr>
        <tr><th>Wednesday</th><td>Python</td><td>English</td><td>Mathematics</td><td class="lunch">Lunch</td><td>Physics Lab</td><td>Physics Lab</td></tr>
        <tr><th>Thursday</th><td>Mathematics</td><td>ICT</td><td>Physics</td><td class="lunch">Lunch</td><td>Python</td><td>Library</td></tr>
        <tr><th>Friday</th><td>English</td><td>Python</td><td>ICT</td><td class="lunch">Lunch</td><td>Mathematics</td><td>Sports</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="footer-bar text-center py-3 mt-5">Designed by Harini</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
## OUTPUT:
<img width="1272" height="952" alt="Screenshot 2026-12-21 223313" src="https://github.com/user-attachments/assets/c6f860cb-efff-43a1-97cc-b358056f9e92" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
