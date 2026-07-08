```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>S. Mahalakshmi | Portfolio Resume</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
color:white;
}

/* Header */

header{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
}

header h1{
font-size:60px;
letter-spacing:2px;
animation:slideDown 1.5s ease;
}

header h3{
font-weight:300;
margin-top:10px;
color:#90caf9;
animation:fadeIn 2s;
}

header p{
margin-top:20px;
font-size:18px;
width:70%;
line-height:1.8;
animation:fadeIn 3s;
}

.btn{
margin-top:30px;
padding:12px 30px;
background:#00c6ff;
color:white;
text-decoration:none;
border-radius:30px;
transition:.4s;
font-weight:bold;
}

.btn:hover{
background:#00ff99;
color:black;
transform:scale(1.1);
}

/* Cards */

.container{
width:90%;
max-width:1100px;
margin:auto;
padding:50px 0;
}

.card{
background:rgba(255,255,255,.08);
backdrop-filter:blur(10px);
padding:25px;
margin:30px 0;
border-radius:15px;
box-shadow:0 10px 25px rgba(0,0,0,.3);
transition:.5s;
}

.card:hover{
transform:translateY(-10px);
box-shadow:0 0 20px cyan;
}

h2{
color:#00e5ff;
margin-bottom:20px;
border-left:5px solid cyan;
padding-left:15px;
}

table{
width:100%;
border-collapse:collapse;
}

table th{
background:#00acc1;
padding:12px;
}

table td{
padding:12px;
text-align:center;
border-bottom:1px solid rgba(255,255,255,.3);
}

ul{
padding-left:20px;
}

ul li{
margin:10px 0;
}

.skills{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
gap:15px;
}

.skill{
background:#1565c0;
padding:15px;
border-radius:10px;
text-align:center;
transition:.4s;
}

.skill:hover{
background:#00c853;
transform:scale(1.08);
}

footer{
text-align:center;
padding:40px;
background:#111;
margin-top:40px;
}

footer a{
color:#00e5ff;
text-decoration:none;
}

/* Animations */

@keyframes slideDown{
from{
transform:translateY(-80px);
opacity:0;
}
to{
transform:translateY(0);
opacity:1;
}
}

@keyframes fadeIn{
from{
opacity:0;
}
to{
opacity:1;
}
}

.card{
animation:fadeIn 1.2s ease;
}

</style>

</head>

<body>

<header>

<h1>👩‍💻 S. Mahalakshmi</h1>

<h3>MCA Graduate | Software Professional | Java Enthusiast</h3>

<p>
Passionate software professional with nearly 5 years of experience,
strong analytical skills, and a keen interest in software development,
problem solving, and continuous learning.
</p>

<a class="btn" href="mailto:mahalakshmi19012001@gmail.com">
Contact Me
</a>

</header>

<div class="container">

<div class="card">

<h2>🎯 Career Objective</h2>

<p>
To work in a challenging organization that provides opportunities
to enhance my technical skills, encourages continuous learning,
and enables me to contribute effectively while growing professionally.
</p>

</div>

<div class="card">

<h2>🎓 Education</h2>

<table>

<tr>
<th>Degree</th>
<th>Institution</th>
<th>Year</th>
<th>Percentage</th>
</tr>

<tr>
<td>MCA</td>
<td>University of Madras</td>
<td>2023</td>
<td>80.5%</td>
</tr>

<tr>
<td>BCA</td>
<td>Shri Krishnaswamy College for Women</td>
<td>2021</td>
<td>71.8%</td>
</tr>

<tr>
<td>HSC</td>
<td>Chennai Girls Hr. Sec. School</td>
<td>2018</td>
<td>69.5%</td>
</tr>

<tr>
<td>SSLC</td>
<td>Chennai Girls Hr. Sec. School</td>
<td>2016</td>
<td>86.4%</td>
</tr>

</table>

</div>

<div class="card">

<h2>💼 Experience</h2>

<p>
<b>Acurus Solutions Pvt. Ltd.</b><br>
Experience: <b>4 Years 11 Months</b>
</p>

<ul>
<li>Worked with production and business support activities.</li>
<li>Handled data processing and quality assurance.</li>
<li>Collaborated with team members to achieve project goals.</li>
<li>Maintained accuracy and productivity under deadlines.</li>
</ul>

</div>

<div class="card">

<h2>💻 Technical Skills</h2>

<div class="skills">

<div class="skill">C</div>
<div class="skill">C++</div>
<div class="skill">Java (Basics)</div>
<div class="skill">MS Word</div>
<div class="skill">MS Excel</div>
<div class="skill">PowerPoint</div>
<div class="skill">HTML</div>
<div class="skill">CSS</div>

</div>

</div>

<div class="card">

<h2>📜 Certifications</h2>

<ul>
<li>PGDCA – Cyber Soft Solutions</li>
<li>Computer Applications</li>
<li>Office Productivity Tools</li>
</ul>

</div>

<div class="card">

<h2>⭐ Strengths</h2>

<ul>
<li>Quick Learner</li>
<li>Good Communication</li>
<li>Problem Solving</li>
<li>Hardworking</li>
<li>Team Player</li>
<li>Positive Attitude</li>
</ul>

</div>

<div class="card">

<h2>🌍 Languages</h2>

<ul>
<li>Tamil</li>
<li>English</li>
</ul>

</div>

<div class="card">

<h2>📞 Contact</h2>

<p>
📧 Email : mahalakshmi19012001@gmail.com
</p>

<p>
📱 Mobile : +91 7397471177
</p>

<p>
📍 Chennai, Tamil Nadu, India
</p>

</div>

</div>

<footer>

<p>
Designed with ❤️ by <b>S. Mahalakshmi</b>
</p>

</footer>

</body>
</html>
```
