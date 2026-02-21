<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>tx.venyx | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
    font-family: 'Poppins', sans-serif;
}

body {
    background: #0f0f1a;
    color: white;
    overflow-x: hidden;
}

/* Animated Background */
.bg-animation {
    position: fixed;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at 20% 30%, rgba(0,245,255,0.15), transparent 40%),
                radial-gradient(circle at 80% 70%, rgba(0,140,255,0.15), transparent 40%);
    animation: moveBg 10s infinite alternate ease-in-out;
    z-index: -3;
}

@keyframes moveBg {
    0% { transform: scale(1); }
    100% { transform: scale(1.2); }
}

/* Grid overlay */
.grid {
    position: fixed;
    width: 100%;
    height: 100%;
    background-image: linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
                      linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
    z-index: -2;
}

/* Floating Orbs */
.orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.4;
}

.orb1 {
    width: 300px;
    height: 300px;
    background: #00f5ff;
    top: 10%;
    left: 10%;
    animation: float 12s infinite alternate ease-in-out;
}

.orb2 {
    width: 250px;
    height: 250px;
    background: #0077ff;
    bottom: 10%;
    right: 10%;
    animation: float 14s infinite alternate ease-in-out;
}

@keyframes float {
    0% { transform: translateY(0px); }
    100% { transform: translateY(40px); }
}

/* Navbar */
nav {
    position: fixed;
    width: 100%;
    padding: 20px 10%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    backdrop-filter: blur(12px);
    background: rgba(255,255,255,0.05);
    border-bottom: 1px solid rgba(255,255,255,0.1);
    z-index: 1000;
}

nav h1 {
    font-weight: 700;
    font-size: 1.5rem;
    letter-spacing: 2px;
}

nav ul {
    display: flex;
    gap: 30px;
    list-style: none;
}

nav ul li a {
    text-decoration: none;
    color: white;
    transition: 0.3s ease;
}

nav ul li a:hover {
    color: #00f5ff;
}

/* Hero */
.hero {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 0 20px;
}

.hero h2 {
    font-size: 3rem;
    font-weight: 700;
    animation: fadeIn 1.2s ease forwards;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.hero span {
    color: #00f5ff;
}

.hero p {
    margin-top: 15px;
    opacity: 0.8;
}

.hero-buttons {
    margin-top: 30px;
    display: flex;
    gap: 15px;
}

.hero button,
.discord-btn {
    padding: 12px 30px;
    border: none;
    border-radius: 30px;
    cursor: pointer;
    font-weight: 600;
    transition: 0.3s ease;
}

.hero button {
    background: #00f5ff;
    color: black;
}

.hero button:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px #00f5ff;
}

.discord-btn {
    background: #5865F2;
    color: white;
    text-decoration: none;
    display: inline-block;
}

.discord-btn:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px #5865F2;
}

/* Sections */
section {
    padding: 100px 10%;
    opacity: 0;
    transform: translateY(40px);
    transition: 0.8s ease;
}

section.show {
    opacity: 1;
    transform: translateY(0);
}

.section-title {
    font-size: 2rem;
    margin-bottom: 40px;
    border-left: 4px solid #00f5ff;
    padding-left: 10px;
}

/* Projects */
.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
}

.card {
    background: rgba(255,255,255,0.05);
    padding: 25px;
    border-radius: 15px;
    transition: 0.3s ease;
    border: 1px solid rgba(255,255,255,0.08);
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 0 25px rgba(0,245,255,0.3);
}

.card h3 {
    margin-bottom: 10px;
    color: #00f5ff;
}

/* Footer */
footer {
    text-align: center;
    padding: 30px;
    opacity: 0.6;
}

/* Responsive */
@media(max-width:768px) {
    nav ul {
        display: none;
    }
}
</style>
</head>
<body>

<div class="bg-animation"></div>
<div class="grid"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>

<nav>
    <h1>tx.venyx</h1>
    <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>

<div class="hero">
    <h2>Hello, I'm <span>tx.venyx</span></h2>
    <p>Developer • Creator • Designer</p>
    <div class="hero-buttons">
        <button onclick="scrollToSection('projects')">View My Work</button>
        <a class="discord-btn" href="https://discord.com/users/871000468854308884" target="_blank">Discord</a>
    </div>
</div>

<section id="about">
    <h2 class="section-title">About Me</h2>
    <p>I create clean, modern digital experiences with smooth design and powerful functionality. Passionate about development, UI design, and building creative systems.</p>
</section>

<section id="projects">
    <h2 class="section-title">Projects</h2>
    <div class="projects">
        <div class="card">
            <h3>Project One</h3>
            <p>Full Web App</p>
        </div>
        <div class="card">
            <h3>Project Two</h3>
            <p>Custom dashboard system with responsive design.</p>
        </div>
        <div class="card">
            <h3>Project Three</h3>
            <p>Interactive project built with JavaScript logic.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2 class="section-title">Contact</h2>
    <p>Email: boiholland797@gmail.com</p>
    <br>
    <a class="discord-btn" href="https://discord.com/users/871000468854308884" target="_blank">Message Me on Discord</a>
</section>

<footer>
    © 2026 tx.venyx — All Rights Reserved
</footer>

<script>
function scrollToSection(id) {
    document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
}

const sections = document.querySelectorAll("section");

window.addEventListener("scroll", () => {
    sections.forEach(section => {
        const sectionTop = section.getBoundingClientRect().top;
        if(sectionTop < window.innerHeight - 100) {
            section.classList.add("show");
        }
    });
});
</script>

</body>
</html>
