# Sabi-online
Online Study
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Онлайн Академия</title>
<style>
body { margin:0; font-family:Arial, sans-serif; background:#f7f7f7; }
header { background:#ffffff; padding:20px 10%; display:flex; justify-content:space-between; align-items:center; box-shadow:0 2px 6px rgba(0,0,0,0.1); }
header .logo { font-size:26px; font-weight:bold; color:#2a2a8a; }
nav a { margin:0 15px; text-decoration:none; color:#444; font-size:16px; }
.hero { background:#e8ebff; padding:80px 10%; display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; }
.hero-text { max-width:500px; }
.hero-text h1 { font-size:42px; margin:0 0 20px; color:#111; }
.hero-text p { font-size:18px; color:#444; }
.hero img { width:420px; border-radius:10px; }
.courses { padding:60px 10%; }
.courses h2 { font-size:32px; margin-bottom:25px; }
.grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(250px,1fr)); gap:25px; }
.card { background:#fff; border-radius:10px; padding:20px; box-shadow:0 2px 5px rgba(0,0,0,0.1); }
.card img { width:100%; height:150px; object-fit:cover; border-radius:10px; }
.card h3 { margin:15px 0 10px; }
.card a { padding:8px 15px; background:#2a2a8a; color:#fff; border-radius:6px; text-decoration:none; }
footer { text-align:center; background:#2a2a8a; color:#fff; padding:20px; margin-top:40px; }
</style>
</head>
<body>


<header>
<div class="logo">ACADEMIA</div>
<nav>
<a href="#home">Главная</a>
<a href="#courses">Курсы</a>
<a href="#about">О нас</a>
<a href="#contact">Контакты</a>
</nav>
</header>


<section class="hero" id="home">
<div class="hero-text">
<h1>Современная онлайн‑академия</h1>
<p>Онлайн‑курсы, сертификация, обучение для школьников, студентов и взрослых.</p>
</div>
<img src="https://picsum.photos/500/350?random=40" alt="education" />
</section>


<section class="courses" id="courses">
<h2>Популярные направления</h2>
<div class="grid">


<div class="card">
<img src="https://picsum.photos/500/300?random=41" />
<h3>Программирование</h3>
<a href="#">Перейти</a>
</div>


<div class="card">
<img src="https://picsum.photos/500/300?random=42" />
<h3>Английский язык</h3>
<a href="#">Перейти</a>
