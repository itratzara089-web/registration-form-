!DOCTYPE html>
<html>
<head>
<title>Student Registration Form</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #667eea, #764ba2);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.box {
    background: white;
    width: 100%;
    max-width: 500px;
    padding: 30px;
    border-radius: 18px;
    box-shadow: 0 10px 35px rgba(0,0,0,0.2);
}

h1 {
    color: #4834a0;
    text-align: center;
    font-size: 27px;
}

.subtitle {
    text-align: center;
    color: #777;
    margin-bottom: 25px;
}

label {
    font-weight: bold;
    display: block;
    margin-top: 16px;
    color: #333;
}

input, select {
    width: 100%;
    padding: 12px;
    margin-top: 7px;
    border: 1px solid #ddd;
    border-radius: 9px;
    font-size: 15px;
    outline: none;
}

input:focus, select:focus {
    border-color: #667eea;
    box-shadow: 0 0 5px #c5cafa;
}

button {
    width: 100%;
    padding: 13px;
    margin-top: 20px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
    border: none;
    border-radius: 9px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    opacity: 0.9;
    transform: translateY(-2px);
}

.error {
    color: red;
    font-size: 13px;
    display: none;
    margin-top: 5px;
}

#captcha {
    background: #e8eaff;
    color: #4834a0;
    font-size: 25px;
    font-weight: bold;
    letter-spacing: 8px;
    padding: 14px;
    border-radius: 8px;
    text-align: center;
    font-style: italic;
    user-select: none;
}

.captcha-row {
    display: flex;
    gap: 10px;
    align-items: center;
    margin-top: 10px;
}

.refresh-btn {
    width: 55px;
    margin: 0;
    padding: 12px;
    font-size: 22px;
}

#summary {
    display: none;
    background: #e8f5e9;
    padding: 18px;
    border-radius: 12px;
    margin-top: 22px;
    border-left: 5px solid green;
}

#summary h3 {
    color: green;
    text-align: center;
}

#summary p {
    color: #333;
    line-height: 1.5;
}

.note {
    font-size: 12px;
    color: #888;
    text-align: center;
    margin-top: 20px;
}

.footer {
    text-align: center;
    color: #999;
    font-size: 12px;
    margin-top: 12px;
}

@media(max-width: 480px) {
    .box {
        padding: 20px;
    }

    h1 {
        font-size: 23px;
    }
}
</style>
</head>

<body>

<div class="box">

<h1>🎓 Student Registration</h1>

<p class="subtitle">
Welcome! Please complete your registration form.
</p>

<form id="myForm" onsubmit="return validateForm()">

<!-- FULL NAME -->

<label>Full Name:</label>

<input type="text" id="name"
placeholder="Enter your full name">

<p class="error" id="nameError">
Please enter your full name.
</p>

<!-- ROLL NUMBER -->

<label>Roll Number:</label>

<input type="text" id="roll"
placeholder="e.g. BSCSCSM-F26-03">

<p class="error" id="rollError">
Please enter your roll number.
</p>

<!-- EMAIL -->

<label>Email Address:</label>

<input type="email" id="email"
placeholder="Enter your email address">

<p class="error" id="emailError">
Please enter a valid email address.
</p>

<!-- DEPARTMENT -->

<label>Department:</label>

<select id="department">

<option value="">-- Select Department --</option>
<option>Computer Science</option>
<option>Software Engineering</option>
<option>Information Technology</option>
<option>Mathematics</option>
<option>English</option>
<option>Other</option>

</select>

<p class="error" id="deptError">
Please select your department.
</p>

<!-- SEMESTER -->

<label>Semester:</label>

<select id="semester">

<option value="">-- Select Semester --</option>
<option>1st Semester</option>
<option>2nd Semester</option>
<option>3rd Semester</option>
<option>4th Semester</option>
<option>5th Semester</option>
<option>6th Semester</option>
<option>7th Semester</option>
<option>8th Semester</option>

</select>

<p class="error" id="semError">
Please select your semester.
</p>

<!-- CAPTCHA VERIFICATION -->

<label>Security Verification:</label>

<div class="captcha-row">

<div id="captcha"></div>

<button type="button"
class="refresh-btn"
onclick="generateCaptcha()"
title="Refresh CAPTCHA">
↻
</button>

</div>

<input type="text" id="captchaInput"
placeholder="Enter the code shown above"
autocomplete="off">

<p class="error" id="captchaError">
Incorrect CAPTCHA. Please try again.
</p>

<!-- REGISTER BUTTON -->

<button type="submit">
Register Now →
</button>

</form>

<!-- SUCCESS SUMMARY -->

<div id="summary">

<h3>✅ Registration Successful!</h3>

<p><b>Full Name:</b>
<span id="showName"></span></p>

<p><b>Roll Number:</b>
<span id="showRoll"></span></p>

<p><b>Email:</b>
<span id="showEmail"></span></p>

<p><b>Department:</b>
<span id="showDept"></span></p>

<p><b>Semester:</b>
<span id="showSem"></span></p>

</div>

<p class="note">
Note: This is a demo form. Data is not stored permanently.
</p>

<div class="footer">
Student Registration System | Project 
</div>

</div>

<script>

// GENERATE RANDOM CAPTCHA

let captchaCode = "";

function generateCaptcha() {

    let characters = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";

    captchaCode = "";

    for (let i = 0; i < 6; i++) {

        let randomIndex = Math.floor(
            Math.random() * characters.length
        );

        captchaCode += characters[randomIndex];
    }

    document.getElementById("captcha").innerText = captchaCode;

    document.getElementById("captchaInput").value = "";

    document.getElementById("captchaError").style.display = "none";
}

// VALIDATE REGISTRATION FORM

function validateForm() {

    // Hide previous error messages

    document.querySelectorAll(".error").forEach(function(error) {
        error.style.display = "none";
    });

    document.getElementById("summary").style.display = "none";

    // Get input values

    let name = document.getElementById("name").value.trim();

    let roll = document.getElementById("roll").value.trim();

    let email = document.getElementById("email").value.trim();

    let dept = document.getElementById("department").value;

    let sem = document.getElementById("semester").value;

    let enteredCaptcha = document.getElementById("captchaInput")
        .value.trim().toUpperCase();

    let isValid = true;

    // NAME VALIDATION

    if (name === "") {

        document.getElementById("nameError").style.display = "block";

        isValid = false;
    }

    // ROLL NUMBER VALIDATION

    if (roll === "") {

        document.getElementById("rollError").style.display = "block";

        isValid = false;
    }

    // EMAIL VALIDATION

    let emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (!emailPattern.test(email)) {

        document.getElementById("emailError").style.display = "block";

        isValid = false;
    }

    // DEPARTMENT VALIDATION

    if (dept === "") {

        document.getElementById("deptError").style.display = "block";

        isValid = false;
    }

    // SEMESTER VALIDATION

    if (sem === "") {

        document.getElementById("semError").style.display = "block";

        isValid = false;
    }

    // CAPTCHA VALIDATION

    if (enteredCaptcha === "" || enteredCaptcha !== captchaCode) {

        document.getElementById("captchaError").style.display = "block";

        generateCaptcha();

        isValid = false;
    }

    // CHECK ALL FIELDS

    if (!isValid) {

        return false;
    }

    // DISPLAY SUCCESSFUL REGISTRATION

    document.getElementById("showName").innerText = name;

    document.getElementById("showRoll").innerText = roll;

    document.getElementById("showEmail").innerText = email;

    document.getElementById("showDept").innerText = dept;

    document.getElementById("showSem").innerText = sem;

    document.getElementById("summary").style.display = "block";

    // Generate new CAPTCHA for next attempt

    generateCaptcha();

    return false;
}

// GENERATE CAPTCHA WHEN PAGE LOADS

generateCaptcha();

</script>

</body>
</html>

