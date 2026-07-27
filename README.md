# Ex01 Portfolio
## Date:27/7/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM

### HTML
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vishnu Priya A K | Portfolio</title>
    <link rel="stylesheet" href="portfolio.css">
</head>
<body>

<header>
    <nav>
        <h2 class="logo">Portfolio</h2>

        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<section id="home" class="hero">

    <div class="hero-text">
        <h1>Hello, I'm</h1>
        <h2>Vishnu Priya A K</h2>
        <h3>Web Developer & Designer</h3>

        <p>
            Passionate about building modern, responsive,
            and user-friendly websites using HTML, CSS,
            JavaScript and React.
        </p>

        <a href="#contact" class="btn">Contact Me</a>
    </div>

    <div class="hero-image">
        <img src="profile.jpeg" alt="Vishnu Priya A K">
    </div>

</section>

<section id="about">

<h2>About Me</h2>

<p>
I am a passionate web developer who loves creating responsive,
creative and user-friendly websites. I did my B.tech Artificial Intelligence and Data Science
 in Saveetha Engineering College. I enjoy learning new
technologies and improving my programming skills every day.
</p>

</section>

<section id="skills">

<h2>My Skills</h2>

<div class="skills-container">

<div class="skill">HTML</div>
<div class="skill">CSS</div>
<div class="skill">JavaScript</div>
<div class="skill">React</div>
<div class="skill">Python</div>
<div class="skill">SQL</div>
<div class="skill">C Programming</div>

</div>

</section>

<section id="projects">

<h2>Projects</h2>

<div class="project-card">
<h3>Portfolio Website</h3>
<p>Designed a responsive personal portfolio using HTML and CSS.</p>
</div>

<div class="project-card">
<h3>Calculator</h3>
<p>Built a responsive calculator using HTML, CSS and JavaScript.</p>
</div>

<div class="project-card">
<h3>Restaurant Management App</h3>
<p>Developed a restaurant management website with an attractive UI.</p>
</div>

</section>

<section id="contact">

<h2>Contact Me</h2>

<p>📧 Email: <strong>akvichu2405@gmail.com</strong></p>
<p>📱 Phone: <strong>+91 8368346402</strong></p>

</section>

<footer>

<p>© 2026 Vishnu Priya A K | All Rights Reserved</p>

</footer>

</body>
</html>

```
### CSS
```
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
    scroll-behavior:smooth;
}

body{
    background:#0f172a;
    color:white;
}

/* Navigation */

header{
    width:100%;
    position:fixed;
    top:0;
    background:#111827;
    z-index:1000;
}

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 8%;
}

.logo{
    color:#38bdf8;
}

nav ul{
    display:flex;
    list-style:none;
}

nav ul li{
    margin-left:25px;
}

nav ul li a{
    color:white;
    text-decoration:none;
    transition:.3s;
}

nav ul li a:hover{
    color:#38bdf8;
}

/* Hero */

.hero{
    min-height:100vh;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:120px 10%;
    background:linear-gradient(135deg,#0f172a,#1e3a8a);
}

.hero-text{
    max-width:600px;
}

.hero-text h1{
    font-size:35px;
}

.hero-text h2{
    color:#38bdf8;
    font-size:55px;
    margin:10px 0;
}

.hero-text h3{
    margin-bottom:20px;
}

.hero-text p{
    line-height:1.8;
    margin-bottom:30px;
}

.btn{
    background:#38bdf8;
    color:white;
    padding:14px 30px;
    text-decoration:none;
    border-radius:8px;
    transition:.3s;
}

.btn:hover{
    background:#0ea5e9;
}

/* Passport Photo */

.hero-image img{
    width:220px;
    height:280px;
    object-fit:cover;
    border-radius:12px;
    border:5px solid #38bdf8;
    box-shadow:0 0 25px rgba(56,189,248,.6);
    transition:.4s;
}

.hero-image img:hover{
    transform:scale(1.05);
}

/* Sections */

section{
    padding:90px 10%;
}

section h2{
    text-align:center;
    color:#38bdf8;
    margin-bottom:30px;
}

#about p{
    max-width:800px;
    margin:auto;
    text-align:center;
    line-height:1.8;
}

/* Skills */

.skills-container{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
    gap:20px;
}

.skill{
    background:#1f2937;
    padding:20px;
    text-align:center;
    border-radius:10px;
    transition:.3s;
}

.skill:hover{
    background:#38bbf8;
    transform:translateY(-5px);
}

/* Projects */

.project-card{
    background:#1f2937;
    padding:25px;
    margin:20px auto;
    max-width:700px;
    border-radius:10px;
    transition:.3s;
}

.project-card:hover{
    transform:translateY(-5px);
    background:#273549;
}

/* Contact */

#contact{
    text-align:center;
}

#contact p{
    margin:15px 0;
    font-size:18px;
}

/* Footer */

footer{
    background:#111827;
    text-align:center;
    padding:20px;
}

/* Responsive */

@media(max-width:768px){

.hero{
    flex-direction:column-reverse;
    text-align:center;
}

.hero-image img{
    margin-bottom:40px;
    width:180px;
    height:230px;
}

.hero-text h2{
    font-size:40px;
}

nav{
    flex-direction:column;
}

nav ul{
    margin-top:15px;
    flex-wrap:wrap;
    justify-content:center;
}
}
```
## OUTPUT
![alt text](<Screenshot 2026-07-25 113859.png>)
![alt text](<Screenshot 2026-07-25 113947.png>)
![alt text](<Screenshot 2026-07-25 114002.png>)
![alt text](<Screenshot 2026-07-25 114023.png>)
## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.