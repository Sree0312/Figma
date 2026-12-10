# Ex09 Event Registration Web Application
# Date:
07/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>College Event Registration</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', sans-serif;
    background: #17152f;
    padding: 30px 15px;
}

h1 {
    text-align: center;
    color: white;
    margin-bottom: 30px;
    letter-spacing: 2px;
}

.container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    gap: 25px;
    flex-wrap: wrap;
}

.screen {
    width: 250px;
    min-height: 510px;
    padding: 20px;
    text-align: center;
    border-radius: 25px;
    box-shadow: 0 12px 30px #0005;
    transition: 0.3s;
}

.screen:hover {
    transform: translateY(-8px);
}

.header {
    background: white;
    color: #312e81;
    padding: 12px;
    border-radius: 12px;
    font-size: 11px;
    font-weight: bold;
    margin-bottom: 35px;
}

.header span {
    color: #db2777;
}

.screen1 {
    background: linear-gradient(160deg,#c4b5fd,#8b5cf6);
    color: white;
}

.screen1 h2 {
    margin: 55px 0 35px;
    font-size: 25px;
}

button {
    width: 170px;
    padding: 13px;
    margin: 10px;
    border: none;
    border-radius: 25px;
    background: #312e81;
    color: white;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #db2777;
    transform: scale(1.05);
}

.screen2 {
    background: linear-gradient(160deg,#f5d0fe,#c084fc);
    color: #581c87;
}

.screen2 h2 {
    margin-bottom: 25px;
    font-size: 29px;
}

.screen2 ul {
    text-align: left;
    padding-left: 20px;
    line-height: 2.2;
    font-weight: 600;
}

.screen3 {
    background: linear-gradient(160deg,#bfdbfe,#60a5fa);
    color: #1e3a8a;
}

.screen3 h2 {
    margin-bottom: 20px;
}

.screen3 form {
    text-align: left;
}

.screen3 label {
    display: block;
    font-weight: bold;
    margin-top: 12px;
}

.screen3 input,
.screen3 select {
    width: 100%;
    padding: 12px;
    border: none;
    border-radius: 15px;
    margin-top: 5px;
    outline: none;
}

.screen3 input:focus,
.screen3 select:focus {
    box-shadow: 0 0 0 2px #7c3aed;
}

.screen3 button {
    width: 100%;
    margin: 22px 0;
    background: #1e40af;
}

.screen4 {
    background: linear-gradient(160deg,#fbcfe8,#f472b6);
    color: #831843;
}

.screen4 h2 {
    margin: 65px 0 30px;
    font-size: 27px;
}

.screen4 p {
    font-size: 18px;
    font-weight: bold;
    line-height: 2;
}

@media(max-width:600px) {
    .container {
        flex-direction: column;
        align-items: center;
    }

    .screen {
        width: 290px;
    }

    h1 {
        font-size: 22px;
    }
}
</style>
</head>

<body>

<h1>COLLEGE EVENT REGISTRATION</h1>

<div class="container">

<!-- SCREEN 1 -->

<div class="screen screen1">

    <div class="header">
        ✦ SAVEETHA<br>
        ENGINEERING COLLEGE<br>
        <span>AUTONOMOUS</span>
    </div>

    <h2>Event Registration<br>2026-27</h2>

    <button onclick="showEvents()">Register</button>
    <button onclick="showEvents()">Login</button>

</div>

<!-- SCREEN 2 -->

<div class="screen screen2" id="events">

    <div class="header">
        ✦ SAVEETHA<br>
        ENGINEERING COLLEGE<br>
        <span>AUTONOMOUS</span>
    </div>

    <h2>Events</h2>

    <ul>
        <li>Treasure Hunt</li>
        <li>Tech War</li>
        <li>Circuit Circus</li>
        <li>Skill Events</li>
        <li>Sports Events</li>
        <li>Music Event</li>
        <li>Flash Mob</li>
        <li>Debate Clubs</li>
        <li>Meet and Greet</li>
    </ul>

</div>

<!-- SCREEN 3 -->

<div class="screen screen3" id="registration">

    <div class="header">
        ✦ SAVEETHA<br>
        ENGINEERING COLLEGE<br>
        <span>AUTONOMOUS</span>
    </div>

    <h2>Registration Form</h2>

    <form onsubmit="registerEvent(event)">

        <label>Name</label>
        <input type="text" placeholder="Enter Name" required>

        <label>Register Number</label>
        <input type="text" placeholder="Enter Register Number" required>

        <label>Email ID</label>
        <input type="email" placeholder="Enter Email" required>

        <label>Event</label>
        <select required>
            <option value="">Select Event</option>
            <option>Treasure Hunt</option>
            <option>Tech War</option>
            <option>Circuit Circus</option>
            <option>Skill Events</option>
            <option>Sports Events</option>
            <option>Music Event</option>
            <option>Flash Mob</option>
            <option>Debate Clubs</option>
            <option>Meet and Greet</option>
        </select>

        <button type="submit">Register</button>

    </form>

</div>

<!-- SCREEN 4 -->

<div class="screen screen4" id="thankyou">

    <div class="header">
        ✦ SAVEETHA<br>
        ENGINEERING COLLEGE<br>
        <span>AUTONOMOUS</span>
    </div>

    <h2>THANK YOU!!!</h2>

    <p>
        Thanks for registering!<br>
        We are eagerly waiting for your participation!
    </p>

</div>

</div>

<script>

function showEvents() {
    document.getElementById("events").scrollIntoView({
        behavior: "smooth"
    });

    document.getElementById("registration").scrollIntoView({
        behavior: "smooth"
    });
}

function registerEvent(event) {
    event.preventDefault();

    alert("Thank you! Your registration is successful.");

    document.getElementById("thankyou").scrollIntoView({
        behavior: "smooth"
    });
}

</script>

</body>
</html>

```
# OUTPUT:
<img width="1867" height="847" alt="Screenshot 2026-12-10 094101" src="https://github.com/user-attachments/assets/a5967ef2-f4c1-4b6d-b7d0-13058450e0a9" />

RESULT:

The program to design, develop and deploy a web application for event registration is completed successfully.
