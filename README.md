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
    <title>Campus Connect 2026</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>CAMPUS CONNECT 2026</h1>
    <p>Discover Your Talent, Celebrate Your Campus!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="events.html">Events</a>
    <a href="register.html">Register</a>
    <a href="thankyou.html">Contact</a>
</nav>

<section>
    <h2>Welcome to Campus Connect!</h2>

    <p>
        Campus Connect 2026 is a special college event
        platform where students can explore different
        activities, showcase their skills and participate
        in exciting competitions.
    </p>

    <p>
        Get ready to experience creativity, entertainment,
        teamwork and unforgettable campus memories.
        Join us and make this celebration special!
    </p>
</section>

<section>
    <h2>Why Participate?</h2>

    <div class="event-card">
        <h3>Show Your Talent</h3>
        <p>Discover opportunities to present your skills.</p>
    </div>

    <div class="event-card">
        <h3>Meet New People</h3>
        <p>Connect with students and build new friendships.</p>
    </div>

    <div class="event-card">
        <h3>Enjoy the Experience</h3>
        <p>Take part in exciting activities and competitions.</p>
    </div>
</section>

<section>
    <h2>Be Part of the Celebration!</h2>
    <p style="text-align:center;">
        Explore our events and register for your favourite activity.
    </p>

    <center>
        <a href="events.html">
            <button>EXPLORE EVENTS</button>
        </a>
    </center>
</section>

<footer>
    <p>© 2026 Campus Connect | Designed by Gopikha</p>
</footer>

</body>
</html>
```
style.css
```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f2f7f7;
    color: #243746;
}

header {
    background-color: #142d4e;
    color: white;
    text-align: center;
    padding: 35px 20px;
}

header h1 {
    font-size: 32px;
    margin-bottom: 10px;
}

nav {
    background-color: #087e8b;
    padding: 16px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

nav a:hover {
    color: #ffcf56;
}

section {
    background: white;
    width: 85%;
    max-width: 850px;
    margin: 30px auto;
    padding: 28px;
    border-radius: 12px;
    box-shadow: 0 3px 12px #ccd9df;
}

h2 {
    color: #087e8b;
    text-align: center;
    margin-bottom: 20px;
}

.event-card {
    background-color: #e5f4f3;
    padding: 18px;
    margin: 15px 0;
    border-left: 5px solid #087e8b;
    border-radius: 8px;
}

label {
    display: block;
    margin-top: 15px;
    font-weight: bold;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    margin-top: 7px;
    border: 1px solid #b7cbd0;
    border-radius: 6px;
    font-size: 15px;
}

button {
    background-color: #087e8b;
    color: white;
    padding: 13px 25px;
    border: none;
    border-radius: 7px;
    margin-top: 20px;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background-color: #142d4e;
}

footer {
    background-color: #142d4e;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 30px;
}

@media (max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 8px;
    }

    section {
        width: 92%;
    }
}
```
register.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Registration</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>STUDENT REGISTRATION</h1>
    <p>Register Yourself and Be Part of Campus Connect 2026!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="events.html">Events</a>
    <a href="register.html">Register</a>
    <a href="thankyou.html">Contact</a>
</nav>

<section>
    <h2>Registration Form</h2>

    <form action="thankyou.html" method="get">

        <label>Full Name</label>
        <input type="text" name="studentname"
        placeholder="Enter your full name" required>

        <label>Register Number</label>
        <input type="text" name="regno"
        placeholder="Enter your register number" required>

        <label>Email Address</label>
        <input type="email" name="email"
        placeholder="Enter your email address" required>

        <label>Phone Number</label>
        <input type="tel" name="phone"
        placeholder="Enter your phone number"
        pattern="[0-9]{10}" required>

        <label>Gender</label>
        <select name="gender" required>
            <option value="">Choose Gender</option>
            <option>Male</option>
            <option>Female</option>
            <option>Other</option>
        </select>

        <label>Department</label>
        <select name="department" required>
            <option value="">Select Department</option>
            <option>Computer Science and Engineering</option>
            <option>Information Technology</option>
            <option>Artificial Intelligence and Data Science</option>
            <option>Electronics and Communication</option>
            <option>Mechanical Engineering</option>
        </select>

        <label>Select Your Event</label>
        <select name="event" required>
            <option value="">Choose an Event</option>
            <option>Coding Challenge</option>
            <option>Robotics Competition</option>
            <option>Poster Presentation</option>
            <option>Quiz Competition</option>
            <option>Singing Competition</option>
            <option>Dance Performance</option>
            <option>Drama Performance</option>
            <option>Fashion Show</option>
            <option>Cricket</option>
            <option>Badminton</option>
            <option>Running Race</option>
            <option>Football</option>
        </select>

        <label>Why do you want to participate?</label>
        <textarea name="description" rows="4"
        placeholder="Write a few words about yourself"></textarea>

        <center>
            <button type="submit">SUBMIT REGISTRATION</button>
        </center>

    </form>
</section>

<footer>
    <p>© 2026 Campus Connect | Designed by Gopikha</p>
</footer>

</body>
</html>
```
events.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Campus Events</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>EXPLORE OUR EVENTS</h1>
    <p>Find Your Passion and Join the Celebration!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="events.html">Events</a>
    <a href="register.html">Register</a>
    <a href="thankyou.html">Contact</a>
</nav>

<section>
    <h2>Technical Events</h2>

    <div class="event-card">
        <h3>💻 Coding Challenge</h3>
        <p>Test your programming knowledge through exciting coding problems.</p>
    </div>

    <div class="event-card">
        <h3>🤖 Robotics Competition</h3>
        <p>Show your innovation and creativity through robotics.</p>
    </div>

    <div class="event-card">
        <h3>🎨 Poster Presentation</h3>
        <p>Present your ideas through creative posters.</p>
    </div>

    <div class="event-card">
        <h3>🧠 Quiz Competition</h3>
        <p>Challenge your knowledge and compete with other students.</p>
    </div>
</section>

<section>
    <h2>Cultural Events</h2>

    <div class="event-card">
        <h3>🎤 Singing Competition</h3>
        <p>Showcase your voice and musical talent.</p>
    </div>

    <div class="event-card">
        <h3>💃 Dance Performance</h3>
        <p>Express yourself through different dance styles.</p>
    </div>

    <div class="event-card">
        <h3>🎭 Drama Performance</h3>
        <p>Bring stories to life through acting.</p>
    </div>

    <div class="event-card">
        <h3>👗 Fashion Show</h3>
        <p>Display your creativity and style on stage.</p>
    </div>
</section>

<section>
    <h2>Sports Events</h2>

    <div class="event-card">
        <h3>🏏 Cricket</h3>
        <p>Participate in an exciting team competition.</p>
    </div>

    <div class="event-card">
        <h3>🏸 Badminton</h3>
        <p>Show your speed and coordination.</p>
    </div>

    <div class="event-card">
        <h3>🏃 Running Race</h3>
        <p>Take part in our track competition.</p>
    </div>

    <div class="event-card">
        <h3>⚽ Football</h3>
        <p>Enjoy the spirit of teamwork and sportsmanship.</p>
    </div>
</section>

<section style="text-align:center;">
    <h2>Ready to Participate?</h2>
    <p>Choose your favourite event and complete your registration.</p>

    <a href="register.html">
        <button>REGISTER NOW</button>
    </a>
</section>

<footer>
    <p>© 2026 Campus Connect | Designed by Gopikha</p>
</footer>

</body>
</html>
```
thankyou.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thank You - Campus Connect</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>CAMPUS CONNECT 2026</h1>
    <p>We're Happy to Have You Here!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="events.html">Events</a>
    <a href="register.html">Register</a>
    <a href="thankyou.html">Contact</a>
</nav>

<section style="text-align:center;">

    <h2>Thank You!</h2>

    <h1 style="font-size:55px;">🎉</h1>

    <h3>Your Registration Has Been Submitted!</h3>

    <p>
        Thank you for showing interest in Campus Connect 2026.
        We appreciate your participation.
    </p>

    <p>
        Get ready for an exciting experience filled with
        creativity, learning and entertainment.
    </p>

    <br>

    <h3>Contact Information</h3>

    <p><b>Event Coordinator:</b> Campus Connect Team</p>
    <p><b>Email:</b> campusconnect@gmail.com</p>
    <p><b>Phone:</b> 9876543210</p>
    <p><b>Venue:</b> College Auditorium</p>

    <a href="index.html">
        <button>BACK TO HOME</button>
    </a>

</section>

<footer>
    <p>© 2026 Campus Connect | Designed by Gopikha</p>
</footer>

</body>
</html>
```
# OUTPUT:
<img width="1897" height="873" alt="image" src="https://github.com/user-attachments/assets/1a50d513-ae1a-4b36-9046-296f2d54628a" />
<img width="1900" height="853" alt="image" src="https://github.com/user-attachments/assets/d1e453d8-39aa-4d58-9774-01b806ec30aa" />
<img width="1893" height="875" alt="image" src="https://github.com/user-attachments/assets/a099b92b-10c0-4a10-b1b8-f4b52f3f567c" />
<img width="1880" height="852" alt="image" src="https://github.com/user-attachments/assets/2d209620-365a-47a9-b50c-77458b723473" />
<img width="1822" height="928" alt="image" src="https://github.com/user-attachments/assets/680b428a-0ff3-4f10-bbaf-9b2e1902b6a8" />
<img width="1897" height="856" alt="image" src="https://github.com/user-attachments/assets/805f33c6-2a8c-4838-b77b-0d0dd8fea077" />
<img width="1896" height="797" alt="image" src="https://github.com/user-attachments/assets/cd6a75cf-40a6-4dbe-aa7e-54fdaec04c36" />
# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
