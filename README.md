body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #b5b1b1;
    color: #050505;
    line-height: 1.6;
}

.profile-header {
    background-color: #706f6f;
    padding: 20px;
    text-align: center;
    border-bottom: 1px solid #ddd;
}

.profile-image {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
    margin-bottom: 10px;
}

.profile-info h1 {
    margin: 0;
    font-size: 2em;
}

.profile-info p {
    color: #0a0a0a;
}

.main-container {
    display: flex;
    padding: 20px;
}

.projects {
    flex: 70%;
    padding-right: 20px;
}

.sidebar {
    flex: 30%;
    background-color: #9a9dfb;
    padding: 20px;
    border-radius: 5px;
}

.project-list, .assignment-list {
    display: flex;
    flex-direction: column;
}

.project-item, .assignment-item {
    background-color: #7c66f9;
    margin-bottom: 10px;
    padding: 15px;
    border-radius: 5px;
}

.project-item h3 a, .assignment-item h3 a {
    color: #141517;
    text-decoration: none;
}

.project-item p, .assignment-item p {
    color: #1b1a1a;
}

.project-item span, .assignment-item span {
    color: #161616;
    font-size: 0.8em;
}

/* Basic list styling for the sidebar */
.sidebar ul {
    list-style: none;
    padding: 0;
}

.sidebar li {
    margin-bottom: 5px;
}






<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Dashboard Profile</title>
    <link rel="stylesheet" href="DASHBOARD,CSS.css">
</head>
<body>
    <div class="dashboard-container">
        <aside class="sidebar">
            <div class="profile">
                <img src="profile-image.png" alt="Profile Image" class="profile-image">
                <h3>Dela Torre, Obet Lanmar B.</h3>
                <p>Student</p>
            </div>
            <nav class="menu">
                <ul>
                    <li><a href="#">Dashboard</a></li>
                    <li><a href="#">Courses</a></li>
                    <li><a href="#">Grades</a></li>
                    <li><a href="#">Settings</a></li>
                    <li><a href="#">Logout</a></li>
                </ul>
            </nav>
        </aside>
        <main class="main-content">
            <header class="header">
                <h2>Dashboard</h2>
            </header>
            <section class="resume">
                <div class="resume-section">
                    <h3>Education</h3>
                    <p><strong>School:</strong>BESTLINK OF THE PHILIPPINIS </p>
                    <p><strong>Course:</strong>BSIT</p>
                    <p><strong>Year level:</strong>2nd year and 3rd year</p>
                    <p><strong>Major:</strong>N/A</p>
                    <p><strong>Subject:</strong>Advance Web/Platform</p>
                    <p><strong>Section:</strong>22003</p>
                    <p><strong>Teacher:</strong>Sheryl Adovas</p>
                </div>
                <div class="resume-section">
                    <h3>Skills</h3>
                    <ul>
                        <li>HTML</li>
                        <li>CSS</li>
                        
                    </ul>
                </div>
                <div class="resume-section">
                    <h3>Projects</h3>
                    <ul>
                        <li>
                            <strong>Project 1:</strong>Group Portfolio Website
                            <p>Description:To Created a Group portfolio website using HTML, CSS.</p>
                        </li>
                    </ul>
                </div>
                <div class="resume-section">
                    <h3>Contact</h3>
                    <p><strong>Email:</strong> obetlanmardelatorre.14@gmail.com</p>
                    <p><strong>Contact:</strong> <a href="#">09660064822</a></p>
                    <p><strong>year level:</strong> <a href="#">3rd year</a></p>
                </div>
            </section>
        </main>
    </div>
</body>
</html>
