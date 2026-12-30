# welcome-to-sports-website
helps to find the knowledge about games
made by :
Swayam Junghare(IT1345)
Suyash Nagre(IT1344)
Sushil Patil(IT1343)
code :
<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sports World</title>

<style>

/* General Design */

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f2f6f3;
  color: #222;
  text-align: center;
}

/* Header */

header {
  background-color: #1b5e20;
  color: white;
  padding: 22px;
}

header h1 {
  margin: 0;
  font-size: 28px;
}

/* Main Content */

main {
  max-width: 640px;
  margin: auto;
  padding: 16px;
}

/* Pages */

.page {
  display: none;
}

.page:target {
  display: block;
}

main:not(:has(.page:target)) #home {
  display: block;
}

/* Buttons */

.card {
  display: block;
  width: 100%;
  background-color: white;
  color: #1b5e20;
  border: 2px solid #1b5e20;
  border-radius: 10px;
  padding: 18px;
  margin: 12px 0;
  font-size: 19px;
  font-weight: bold;
  text-decoration: none;
  cursor: pointer;
}

.card:hover {
  background-color: #1b5e20;
  color: white;
}

/* Information Boxes */

.box {
  background-color: white;
  border-radius: 10px;
  padding: 16px;
  margin: 14px 0;
  text-align: left;
  line-height: 1.5;
}

.box h3 {
  color: #1b5e20;
  margin-top: 0;
}

.box p {
  margin: 6px 0;
}

.box ol {
  padding-left: 22px;
}

/* Back Button */

.back {
  display: inline-block;
  color: #1b5e20;
  font-size: 16px;
  margin: 16px;
  text-decoration: underline;
}

/* Footer */

.credits {
  text-align: center;
  padding: 16px;
  line-height: 1.8;
  background-color: #1b5e20;
  color: white;
}

/* Dark Mode */

@media (prefers-color-scheme: dark) {

  body {
    background-color: #101712;
    color: #e8efe9;
  }

  .box,
  .card {
    background-color: #1a241c;
  }

  .card,
  .box h3,
  .back {
    color: #6fcf76;
  }

  .card {
    border-color: #6fcf76;
  }

  .card:hover {
    background-color: #6fcf76;
    color: #101712;
  }
}

</style>

</head>

<body>

<header>
  <h1>🏆 Sports World</h1>
</header>

<main>

<!-- HOME PAGE -->

<section class="page" id="home">

  <h2>Welcome to Sports World</h2>

  <p>Explore different sports, academies and famous players.</p>

  <a class="card" href="#sports">
    Explore Sports →
  </a>

</section>


<!-- SPORTS SELECTION -->

<section class="page" id="sports">

  <h2>Choose a Sport</h2>

  <a class="card" href="#cricket">🏏 Cricket</a>

  <a class="card" href="#football">⚽ Football</a>

  <a class="card" href="#volleyball">🏐 Volleyball</a>

  <a class="card" href="#hockey">🏑 Hockey</a>

  <a class="back" href="#home">← Back</a>

</section>


<!-- ================= CRICKET ================= -->

<section class="page" id="cricket">

  <h2>🏏 Cricket</h2>

  <div class="box">

    <h3>About Cricket</h3>

    <p>
      Cricket is a bat-and-ball game played between
      two teams of 11 players. The main formats are
      Test, ODI and T20 cricket.
    </p>

  </div>

  <a class="card" href="#cricket-academies">
    Best Academies
  </a>

  <a class="card" href="#cricket-process">
    How to Become a Cricket Player
  </a>

  <a class="card" href="#cricket-idols">
    Cricket Idols
  </a>

  <a class="back" href="#sports">← Back</a>

</section>


<section class="page" id="cricket-academies">

  <h2>Cricket Academies</h2>

  <div class="box">

    <h3>BCCI Centre of Excellence</h3>

    <p>
      Bengaluru. Provides advanced training
      and rehabilitation for selected players.
    </p>

  </div>

  <div class="box">

    <h3>MRF Pace Foundation</h3>

    <p>
      Chennai. Famous for fast-bowling training.
    </p>

  </div>

  <div class="box">

    <h3>Ramakant Achrekar Cricket Academy</h3>

    <p>
      Mumbai. Sachin Tendulkar trained under
      Ramakant Achrekar.
    </p>

  </div>

  <a class="back" href="#cricket">← Back</a>

</section>


<section class="page" id="cricket-process">

  <h2>Become a Cricket Player</h2>

  <div class="box">

    <ol>

      <li>Learn batting, bowling and fielding.</li>

      <li>Join a cricket academy.</li>

      <li>Practice regularly and improve fitness.</li>

      <li>Play school and club tournaments.</li>

      <li>Try for district and state teams.</li>

      <li>Perform well in domestic cricket.</li>

      <li>Work towards national team selection.</li>

    </ol>

  </div>

  <a class="back" href="#cricket">← Back</a>

</section>


<section class="page" id="cricket-idols">

  <h2>Cricket Idols</h2>

  <div class="box">

    <h3>Sachin Tendulkar</h3>

    <p>Batter, known as the Master Blaster.</p>

    <p>Scored 100 international centuries.</p>

  </div>

  <div class="box">

    <h3>MS Dhoni</h3>

    <p>Wicketkeeper and former Indian captain.</p>

    <p>Known as Captain Cool.</p>

  </div>

  <div class="box">

    <h3>Virat Kohli</h3>

    <p>Famous Indian batter known for his fitness.</p>

  </div>

  <div class="box">

    <h3>Kapil Dev</h3>

    <p>
      All-rounder who captained India to the
      1983 Cricket World Cup victory.
    </p>

  </div>

  <a class="back" href="#cricket">← Back</a>

</section>


<!-- ================= FOOTBALL ================= -->

<section class="page" id="football">

  <h2>⚽ Football</h2>

  <div class="box">

    <h3>About Football</h3>

    <p>
      Football is played between two teams of
      11 players. The aim is to score goals
      by getting the ball into the opponent's net.
    </p>

  </div>

  <a class="card" href="#football-academies">
    Football Academies
  </a>

  <a class="card" href="#football-process">
    How to Become a Football Player
  </a>

  <a class="card" href="#football-idols">
    Football Idols
  </a>

  <a class="back" href="#sports">← Back</a>

</section>


<section class="page" id="football-academies">

  <h2>Football Academies</h2>

  <div class="box">

    <h3>AIFF Elite Academy</h3>

    <p>
      A development programme for talented
      young Indian football players.
    </p>

  </div>

  <div class="box">

    <h3>Tata Football Academy</h3>

    <p>
      A football training academy in Jamshedpur,
      Jharkhand.
    </p>

  </div>

  <a class="back" href="#football">← Back</a>

</section>


<section class="page" id="football-process">

  <h2>Become a Football Player</h2>

  <div class="box">

    <ol>

      <li>Learn passing, shooting and dribbling.</li>

      <li>Join a football academy.</li>

      <li>Practice regularly.</li>

      <li>Play school and club matches.</li>

      <li>Attend team selection trials.</li>

      <li>Work towards professional football.</li>

    </ol>

  </div>

  <a class="back" href="#football">← Back</a>

</section>


<section class="page" id="football-idols">

  <h2>Football Idols</h2>

  <div class="box">

    <h3>Lionel Messi</h3>

    <p>
      Argentine footballer famous for his
      dribbling and goal-scoring ability.
    </p>

  </div>

  <div class="box">

    <h3>Cristiano Ronaldo</h3>

    <p>
      Portuguese footballer known for his
      goal-scoring ability and athleticism.
    </p>

  </div>

  <div class="box">

    <h3>Sunil Chhetri</h3>

    <p>
      Indian footballer known for his
      international goals and leadership.
    </p>

  </div>

  <a class="back" href="#football">← Back</a>

</section>


<!-- ================= VOLLEYBALL ================= -->

<section class="page" id="volleyball">

  <h2>🏐 Volleyball</h2>

  <div class="box">

    <h3>About Volleyball</h3>

    <p>
      Volleyball is a team sport in which two
      teams of six players play on opposite
      sides of a net in indoor volleyball.
    </p>

  </div>

  <a class="card" href="#volleyball-academies">
    Volleyball Training
  </a>

  <a class="card" href="#volleyball-process">
    How to Become a Volleyball Player
  </a>

  <a class="card" href="#volleyball-idols">
    Volleyball Idols
  </a>

  <a class="back" href="#sports">← Back</a>

</section>


<section class="page" id="volleyball-academies">

  <h2>Volleyball Training</h2>

  <div class="box">

    <h3>School and District Coaching</h3>

    <p>
      Students can learn volleyball through
      school teams and district sports centres.
    </p>

  </div>

  <div class="box">

    <h3>Sports Authority of India</h3>

    <p>
      SAI centres provide sports training
      through various programmes.
      Check local availability for volleyball.
    </p>

  </div>

  <a class="back" href="#volleyball">← Back</a>

</section>


<section class="page" id="volleyball-process">

  <h2>Become a Volleyball Player</h2>

  <div class="box">

    <ol>

      <li>Learn serving, passing and setting.</li>

      <li>Practice jumping and ball control.</li>

      <li>Join a volleyball team.</li>

      <li>Play local tournaments.</li>

      <li>Attend district and state trials.</li>

      <li>Work towards national selection.</li>

    </ol>

  </div>

  <a class="back" href="#volleyball">← Back</a>

</section>


<section class="page" id="volleyball-idols">

  <h2>Volleyball Idols</h2>

  <div class="box">

    <h3>Karch Kiraly</h3>

    <p>
      American volleyball legend who played
      indoor and beach volleyball.
    </p>

  </div>

  <div class="box">

    <h3>Giba</h3>

    <p>
      Brazilian volleyball player famous
      for his attacking skills.
    </p>

  </div>

  <div class="box">

    <h3>Wilfredo León</h3>

    <p>
      Famous volleyball player known
      for powerful serves and attacks.
    </p>

  </div>

  <a class="back" href="#volleyball">← Back</a>

</section>


<!-- ================= HOCKEY ================= -->

<section class="page" id="hockey">

  <h2>🏑 Hockey</h2>

  <div class="box">

    <h3>About Hockey</h3>

    <p>
      Field hockey is played between two teams
      of 11 players. Players use curved sticks
      to move the ball and score goals.
    </p>

  </div>

  <a class="card" href="#hockey-academies">
    Hockey Training
  </a>

  <a class="card" href="#hockey-process">
    How to Become a Hockey Player
  </a>

  <a class="card" href="#hockey-idols">
    Hockey Idols
  </a>

  <a class="back" href="#sports">← Back</a>

</section>


<section class="page" id="hockey-academies">

  <h2>Hockey Training</h2>

  <div class="box">

    <h3>Roundglass Punjab Hockey Academy</h3>

    <p>
      A programme focused on developing
      young field hockey players in Punjab.
    </p>

  </div>

  <div class="box">

    <h3>Local Hockey Coaching</h3>

    <p>
      Students can practice at local hockey
      clubs and district sports centres.
    </p>

  </div>

  <a class="back" href="#hockey">← Back</a>

</section>


<section class="page" id="hockey-process">

  <h2>Become a Hockey Player</h2>

  <div class="box">

    <ol>

      <li>Learn stick handling and passing.</li>

      <li>Practice shooting and defending.</li>

      <li>Join a hockey academy.</li>

      <li>Improve fitness and teamwork.</li>

      <li>Play district and state tournaments.</li>

      <li>Work towards national selection.</li>

    </ol>

  </div>

  <a class="back" href="#hockey">← Back</a>

</section>


<section class="page" id="hockey-idols">

  <h2>Hockey Idols</h2>

  <div class="box">

    <h3>Major Dhyan Chand</h3>

    <p>
      Indian hockey legend famous
      for his exceptional ball control.
    </p>

  </div>

  <div class="box">

    <h3>PR Sreejesh</h3>

    <p>
      Former Indian goalkeeper known
      for his outstanding saves.
    </p>

  </div>

  <div class="box">

    <h3>Harmanpreet Singh</h3>

    <p>
      Indian hockey player known
      for his powerful drag-flicks.
    </p>

  </div>

  <a class="back" href="#hockey">← Back</a>

</section>

</main>


<!-- PROJECT MEMBERS -->

<footer class="credits">

  <div>Made by - Swayam Junghare (C1345)</div>

  <div>Sushil Nagre (C1344)</div>

  <div>Sushil Patil (C1343)</div>

</footer>

</body>
</html>
