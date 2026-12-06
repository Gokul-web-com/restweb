# Ex.07 Restaurant Website
## Date:6/12/2026
## REG NO:26004714

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saffron &amp; Sage | Kitchen &amp; Table</title>
<style>
  :root{
    --ink:#1f2a24; --sage:#5c7a63; --leaf:#2f4a3a; --saffron:#e8a317;
    --paper:#f7f3ea; --plate:#ffffff; --muted:#5d665f;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:Georgia,"Times New Roman",serif;background:var(--paper);color:var(--ink);line-height:1.65}
  a{color:inherit}
  .wrap{max-width:1080px;margin:0 auto;padding:0 20px}

  /* Header */
  header{background:var(--leaf);color:#fff}
  header .wrap{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;padding-top:16px;padding-bottom:16px}
  .brand{font-size:1.6rem;font-weight:bold;letter-spacing:.5px;text-decoration:none}
  .brand span{color:var(--saffron)}
  nav ul{list-style:none;display:flex;gap:6px;flex-wrap:wrap}
  nav a{display:block;padding:8px 16px;border-radius:999px;text-decoration:none;font-family:Arial,sans-serif;font-size:.95rem}
  nav a:hover,nav a:focus-visible{background:var(--saffron);color:var(--ink);outline:none}

  /* Hero */
  .hero{display:grid;grid-template-columns:1.1fr .9fr;gap:30px;align-items:center;padding:56px 0}
  .hero h1{font-size:clamp(2rem,5vw,3.4rem);line-height:1.1;margin-bottom:16px}
  .hero p{color:var(--muted);max-width:46ch;margin-bottom:24px}
  .badge{display:inline-block;background:var(--saffron);color:var(--ink);font-family:Arial,sans-serif;font-weight:bold;padding:6px 14px;border-radius:6px;margin-bottom:16px;transform:rotate(-2deg)}
  .btn{display:inline-block;background:var(--leaf);color:#fff;padding:12px 26px;border-radius:6px;text-decoration:none;font-family:Arial,sans-serif;font-weight:bold}
  .btn:hover,.btn:focus-visible{background:var(--saffron);color:var(--ink)}
  .hero-art{aspect-ratio:1/1;max-height:380px;margin-left:auto;width:100%;border-radius:50% 50% 12px 50%;
    background:radial-gradient(circle at 30% 30%,#f6c953,#e8a317 45%,#c7780a);display:grid;place-items:center;font-size:7rem}

  /* Cards */
  h2{font-size:1.8rem;margin-bottom:22px}
  .cards{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;padding-bottom:56px}
  .card{background:var(--plate);border-top:6px solid var(--sage);border-radius:4px 4px 14px 14px;overflow:hidden;box-shadow:0 6px 18px rgba(31,42,36,.08)}
  .card:nth-child(2){border-top-color:var(--saffron)}
  .card:nth-child(3){border-top-color:var(--leaf)}
  .pic{height:150px;display:grid;place-items:center;font-size:4rem;background:#e9efe6}
  .card:nth-child(2) .pic{background:#fbefcf}
  .card:nth-child(3) .pic{background:#dbe5dd}
  .card .body{padding:20px}
  .card h3{font-size:1.25rem;margin-bottom:8px}
  .card p{color:var(--muted);font-size:.95rem;margin-bottom:12px}
  .card a.link{font-family:Arial,sans-serif;font-weight:bold;color:var(--leaf)}
  table{width:100%;border-collapse:collapse;font-family:Arial,sans-serif;font-size:.9rem}
  td{padding:5px 0;border-bottom:1px dashed #cfd6cf}
  td:last-child{text-align:right;font-weight:bold}

  /* Footer */
  footer{background:var(--ink);color:#d9dfd9;text-align:center;padding:26px 20px;font-family:Arial,sans-serif;font-size:.9rem}
  footer strong{color:var(--saffron)}

  @media (max-width:800px){
    .hero{grid-template-columns:1fr;padding:36px 0}
    .hero-art{max-height:240px;margin:0 auto;font-size:5rem}
    .cards{grid-template-columns:1fr}
  }
</style>
</head>
<body>

<header>
  <div class="wrap">
    <a class="brand" href="#home">Saffron <span>&amp;</span> Sage</a>
    <nav aria-label="Main">
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#menu">Menu</a></li>
        <li><a href="#book">Reservations</a></li>
        <li><a href="#hours">Contact Us</a></li>
      </ul>
    </nav>
  </div>
</header>

<main class="wrap" id="home">
  <section class="hero">
    <div>
      <span class="badge">30% off this weekend</span>
      <h1>Slow-cooked food, fresh from the garden.</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p>
      <a class="btn" href="#book">Book a table</a>
    </div>
    <div class="hero-art" role="img" aria-label="Plate of pasta">🍝</div>
  </section>

  <h2>What's cooking</h2>
  <section class="cards">
    <article class="card" id="menu">
      <div class="pic" aria-hidden="true">🍢</div>
      <div class="body">
        <h3>Our new menu</h3>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam ut tortor magna. Nunc eu finibus magna, sed vulputate magna.</p>
        <a class="link" href="#">See our new menu</a>
      </div>
    </article>

    <article class="card" id="book">
      <div class="pic" aria-hidden="true">🥗</div>
      <div class="body">
        <h3>Book a table</h3>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
        <a class="link" href="#">Reserve your table now</a>
      </div>
    </article>

    <article class="card" id="hours">
      <div class="pic" aria-hidden="true">👨‍🍳</div>
      <div class="body">
        <h3>Opening hours</h3>
        <table>
          <tr><td>Mon – Fri</td><td>2pm – 10pm</td></tr>
          <tr><td>Saturday</td><td>2pm – 11pm</td></tr>
          <tr><td>Sunday</td><td>2pm – 9pm</td></tr>
        </table>
      </div>
    </article>
  </section>
</main>

<footer>
  <p>&copy; 2026 Saffron &amp; Sage. All rights reserved.</p>
  <p>Created and designed by <strong>V. Gokul</strong></p>
</footer>

</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2026-12-06 140913.png>)
![alt text](<../Screenshot 2026-12-06 140959.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

