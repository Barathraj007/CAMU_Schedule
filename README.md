# Ex08 CAMU Schedule using Bootstrap
## Date:06.12.26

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
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Dribbble - Discover Creative Work</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-light bg-white border-bottom">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">dribbble</a>

            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="menu">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item"><a class="nav-link" href="#">Explore</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Discover</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Jobs</a></li>
                </ul>

                <a href="#" class="btn btn-outline-dark me-2">Log in</a>
                <a href="#" class="btn btn-danger">Sign up</a>
            </div>
        </div>
    </nav>

    <!-- Home Section -->
    <div class="container text-center my-5">
        <h1 class="fw-bold">Discover the World's Top Designers</h1>
        <p class="lead">Explore creative work and get inspired by talented designers.</p>

        <div class="row justify-content-center">
            <div class="col-md-6">
                <div class="input-group">
                    <input type="text" class="form-control" placeholder="Search for inspiration">
                    <button class="btn btn-danger" type="button">Search</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Categories -->
    <div class="container mb-4">
        <div class="d-flex flex-wrap justify-content-center gap-2">
            <button class="btn btn-dark">Popular</button>
            <button class="btn btn-outline-secondary">Web Design</button>
            <button class="btn btn-outline-secondary">Illustration</button>
            <button class="btn btn-outline-secondary">Mobile</button>
            <button class="btn btn-outline-secondary">Animation</button>
        </div>
    </div>

    <!-- Design Cards -->
    <div class="container my-4">
        <div class="row g-4">

            <div class="col-12 col-sm-6 col-lg-3">
                <div class="card h-100">
                    <img src="https://images.unsplash.com/photo-1558655146-d09347e92766?w=600" class="card-img-top" alt="Graphic design">
                    <div class="card-body">
                        <h5 class="card-title">Creative Branding</h5>
                        <p class="card-text">Modern and colorful branding design.</p>
                        <a href="#" class="btn btn-outline-danger btn-sm">View Design</a>
                    </div>
                </div>
            </div>

            <div class="col-12 col-sm-6 col-lg-3">
                <div class="card h-100">
                    <img src="https://images.unsplash.com/photo-1559028006-448665bd7c7f?w=600" class="card-img-top" alt="Website design">
                    <div class="card-body">
                        <h5 class="card-title">Website Design</h5>
                        <p class="card-text">Simple and clean website layout.</p>
                        <a href="#" class="btn btn-outline-danger btn-sm">View Design</a>
                    </div>
                </div>
            </div>

            <div class="col-12 col-sm-6 col-lg-3">
                <div class="card h-100">
                    <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=600" class="card-img-top" alt="Poster design">
                    <div class="card-body">
                        <h5 class="card-title">Poster Design</h5>
                        <p class="card-text">Attractive poster and graphic artwork.</p>
                        <a href="#" class="btn btn-outline-danger btn-sm">View Design</a>
                    </div>
                </div>
            </div>

            <div class="col-12 col-sm-6 col-lg-3">
                <div class="card h-100">
                    <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?w=600" class="card-img-top" alt="App design">
                    <div class="card-body">
                        <h5 class="card-title">App Design</h5>
                        <p class="card-text">Creative mobile application design.</p>
                        <a href="#" class="btn btn-outline-danger btn-sm">View Design</a>
                    </div>
                </div>
            </div>

        </div>
    </div>

    <!-- About Section -->
    <div class="container-fluid bg-light py-5 mt-5">
        <div class="container text-center">
            <h2>Get Inspired</h2>
            <p class="lead">Find new ideas, explore creative projects and share your work with the design community.</p>
            <a href="#" class="btn btn-danger">Explore More</a>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3">
        <p class="mb-0">© 2026 Dribbble Design. Designed by BARATHRAJ</p>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```


## OUTPUT:

![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
