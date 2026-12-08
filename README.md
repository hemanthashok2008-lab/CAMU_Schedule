# Ex08 CAMU Schedule using Bootstrap
## Date:08-12-2026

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

    <!DOCTYPE html>
    <html>
    <head>
        <title>Schedule</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    </head>
    
    <body>

    <div class="container mt-4">

        <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-17 113923.png"
             class="d-block mx-auto mb-4 img-fluid">

        <table class="table table-bordered border-4 border-primary text-center align-middle w-50 mx-auto">

            <caption class="caption-top text-center">
                <h3>TIMETABLE</h3>
            </caption>

            <tr>
                <th class="table-info">DAY</th>
                <th class="table-info">8:00am to 9:30am</th>
                <th class="table-info">9:45am to 11:15am</th>
                <th class="table-info">11:15am to 12:15pm</th>
                <th class="table-info">12:15pm to 1:00pm</th>
                <th class="table-info">1:15pm to 2:45pm</th>
                <th class="table-info">3:00pm to 4:30pm</th>
            </tr>

            <tr>
                <th class="table-info">MON</th>
                <td rowspan="2" class="table-warning">WEB DEVELOPMENT</td>
                <td class="table-warning">DIGITAL ELECTRONICS</td>
                <td rowspan="6" class="table-warning">LUNCH</td>
                <td rowspan="6" class="table-warning">MENTOR MEET</td>
                <td class="table-warning">-</td>
                <td class="table-warning">-</td>
            </tr>

            <tr>
                <th class="table-info">TUESDAY</th>
                <td class="table-warning">PYTHON</td>
                <td class="table-warning">ENGINEERING MECHANICS</td>
                <td class="table-warning">-</td>
            </tr>

            <tr>
                <th class="table-info">WEDNESDAY</th>
                <td class="table-warning">MATHS(STATISTICS)</td>
                <td class="table-warning">-</td>
                <td class="table-warning">-</td>
                <td class="table-warning">ENGINEERING MECHANICS</td>
            </tr>

            <tr>
                <th class="table-info">THURSDAY</th>
                <td class="table-warning">DIGITAL ELECTRONICS</td>
                <td class="table-warning">PYTHON</td>
                <td class="table-warning">EDM</td>
                <td class="table-warning">-</td>
            </tr>

            <tr>
                <th class="table-info">FRIDAY</th>
                <td class="table-warning">EDM</td>
                <td class="table-warning">-</td>
                <td class="table-warning">-</td>
                <td class="table-warning">-</td>
            </tr>

            <tr>
                <th class="table-info">SATURDAY</th>
                <td class="table-warning">MATHS(STATISTICS)</td>
                <td class="table-warning">PYTHON</td>
                <td class="table-warning">WEB DEVELOPMENT</td>
                <td class="table-warning">-</td>
            </tr>

        </table>

        <br>

        <table class="table table-bordered border-2 text-center align-middle w-50 mx-auto">

            <tr>
                <th class="table-secondary">S.NO</th>
                <th class="table-secondary">SUBJECT CODE</th>
                <th class="table-secondary">SUBJECT NAME</th>
            </tr>

            <tr>
                <td class="table-secondary">1</td>
                <td class="table-secondary">19AI414</td>
                <td class="table-secondary">FUNDAMENTALS OF WEB APPLICATION</td>
            </tr>

            <tr>
                <td class="table-secondary">2</td>
                <td class="table-secondary">19AI303</td>
                <td class="table-secondary">ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
            </tr>

            <tr>
                <td class="table-secondary">3</td>
                <td class="table-secondary">19AI302</td>
                <td class="table-secondary">ENGINEERING DESIGN AND MODELLING</td>
            </tr>

            <tr>
                <td class="table-secondary">4</td>
                <td class="table-secondary">19AI301</td>
                <td class="table-secondary">PYTHON PROGRAMMING</td>
            </tr>

            <tr>
                <td class="table-secondary">5</td>
                <td class="table-secondary">SH2211</td>
                <td class="table-secondary">STATISTICS AND NUMERICAL METHODS</td>
            </tr>

            <tr>
                <td class="table-secondary">6</td>
                <td class="table-secondary">19EE404</td>
                <td class="table-secondary">DIGITAL ELECTRONICS</td>
            </tr>

        </table>

    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

    </body>
    </html>


## OUTPUT:
<img width="1872" height="911" alt="Screenshot 2026-12-08 184427" src="https://github.com/user-attachments/assets/33701819-0742-4fcc-8f7a-6f334c60e61d" />

<img width="1908" height="907" alt="Screenshot 2026-12-08 184440" src="https://github.com/user-attachments/assets/e0b2e854-3169-4a9a-97bc-5582c905198d" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
