# kpp

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mohan Chess Academy</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#f4f4f4;
    color:#333;
}

header{
    background:#111;
    color:white;
    padding:20px;
    text-align:center;
}

nav{
    background:#222;
    padding:10px;
    text-align:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-size:18px;
}

nav a:hover{
    color:gold;
}

section{
    padding:40px 20px;
}

.hero{
    text-align:center;
    background:white;
}

.hero h2{
    color:#0a4d8c;
    margin-bottom:15px;
}

.players{
    display:flex;
    justify-content:center;
    gap:30px;
    flex-wrap:wrap;
    margin-top:25px;
}

.player-card{
    background:white;
    padding:15px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
    width:250px;
}

.player-card img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:10px;
}

.player-card h3{
    margin-top:10px;
}

.about, .admissions, .achievers{
    background:white;
    margin:20px;
    border-radius:10px;
    box-shadow:0 0 8px rgba(0,0,0,0.1);
}

ul{
    margin-left:20px;
    margin-top:10px;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:15px;
}
</style>
</head>

<body>

<header>
    <h1>♟ Mohan Chess Academy ♟</h1>
    <p>Learn • Practice • Achieve</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About Academy</a>
    <a href="#admissions">Admissions</a>
    <a href="#achievers">Achievers</a>
</nav>

<!-- HOME -->
<section id="home" class="hero">
    <h2>Welcome to Mohan Chess Academy</h2>
    <p>Develop strategic thinking and become a champion.</p>

    <div class="players">

        <div class="player-card">
            <img src="images/magnus.jpg" alt="Magnus Carlsen">
            <h3>Magnus Carlsen</h3>
            <p>World Chess Champion & Inspiration</p>
        </div>

        <div class="player-card">
            <img src="images/vishy.jpg" alt="Viswanathan Anand">
            <h3>Viswanathan Anand</h3>
            <p>India's First World Chess Champion</p>
        </div>

        <div class="player-card">
            <img src="images/pragg.jpg" alt="Praggnanandhaa">
            <h3>R Praggnanandhaa</h3>
            <p>India's Young Chess Grandmaster</p>
        </div>

    </div>
</section>

<!-- ABOUT -->
<section id="about" class="about">
    <h2>About Academy</h2>
    <br>
    <p>
        Mohan Chess Academy is dedicated to training young minds in the art of chess.
        We provide professional coaching for beginners, intermediate players, and advanced competitors.
    </p>

    <br>

    <h3>Our Mission</h3>
    <p>
        To build future chess champions through systematic training, discipline, and strategic thinking.
    </p>
</section>

<!-- ADMISSIONS -->
<section id="admissions" class="admissions">
    <h2>Admissions</h2>
    <br>

    <ul>
        <li>Beginner Chess Program</li>
        <li>Intermediate Training Program</li>
        <li>Advanced Tournament Coaching</li>
        <li>Online & Offline Classes Available</li>
    </ul>

    <br>

    <p>
        Contact: +91 XXXXX XXXXX<br>
        Email: mohanchessacademy@gmail.com
    </p>
</section>

<!-- ACHIEVERS -->
<section id="achievers" class="achievers">
    <h2>Achievers</h2>
    <br>

    <ul>
        <li>State Level Chess Champions</li>
        <li>District Tournament Winners</li>
        <li>National School Chess Participants</li>
        <li>Rapid & Blitz Tournament Medalists</li>
    </ul>

    <br>

    <p>
        Our students consistently perform well in district, state, and national-level chess competitions.
    </p>
</section>

<footer>
    <p>© 2026 Mohan Chess Academy | All Rights Reserved</p>
</footer>

</body>
</html>
