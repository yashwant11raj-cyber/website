# Ex.05 Restaurant Website

# Date: 02/12/2026

# AIM:

To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:

## Step 1:

Requirement collection.

## Step 2:

Creating the layout using HTML and CSS.

## Step 3:

Updating the sample content.

## Step 4:

Choose the appropriate style and color scheme.

## Step 5:

Validate the layout in various browsers.

## Step 6:

Validate the HTML code.

## Step 7:

Publish the website in the given URL.

# PROGRAM:

index.html

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>The Saffron Spoon - Home</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="container">
      <!-- Header: animated mascot "Saffy the Spoon" + restaurant name -->
      <header>
        <div class="logo">
          <svg
            class="mascot"
            width="110"
            height="150"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon mascot"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <ellipse
              cx="38"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <ellipse
              cx="82"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
          <div class="brand">
            <h1>THE SAFFRON SPOON</h1>
            <p class="tagline">Where every spoonful tells a story</p>
          </div>
        </div>
      </header>

      <nav>
        <ul>
          <li><a href="index.html" class="active">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="administration.html">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>

      <main>
        <!-- ADD PHOTO: banner background image is set in style.css (.banner) -> images/banner.jpg -->
        <div class="banner">
          <h2>30% Off This Weekend</h2>
          <p>
            Step into The Saffron Spoon this weekend and let every dish tell its
            own story. Enjoy 30% off all plates, handcrafted with golden spices,
            slow-cooked love and a little sprinkle of magic. Come hungry, leave
            happy &mdash; Saffy the Spoon will be waiting at your table.
          </p>
        </div>

        <div class="cards">
          <div class="card">
            <h2>Our New Menu</h2>
            <!-- ADD PHOTO HERE: images/card1.jpg -->
            <img src="images/card1.jpg" alt="Grilled skewers" />
            <p>
              Our chefs have stirred up something special. Discover fresh
              flavours, fragrant spices and smoky grills, each one made to turn
              every spoonful into a small celebration.
            </p>
            <a href="menu.html">See our new menu</a>
          </div>

          <div class="card">
            <h2>Book a Table</h2>
            <!-- ADD PHOTO HERE: images/card2.jpg -->
            <img src="images/card2.jpg" alt="Fresh salad" />
            <p>
              The best stories are shared around a table. Reserve your spot and
              let Saffy welcome you with warm smiles, golden light and food you
              will talk about for days.
            </p>
            <a href="contact.html">Book your table now</a>
          </div>

          <div class="card">
            <h2>Opening Hours</h2>
            <!-- ADD PHOTO HERE: images/card3.jpg -->
            <img src="images/card3.jpg" alt="Chef at work" />
            <p>
              Our kitchen glows from afternoon until night, ready to serve you
              whenever the day slows down.
            </p>
            <div class="hours">
              <p>
                Mon - Fri: 2pm - 10pm<br />
                Sat: 2pm - 11pm<br />
                Sun: 2pm - 9pm
              </p>
            </div>
          </div>
        </div>
      </main>

      <footer>
        <div class="footer-logo">
          <svg
            width="45"
            height="60"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
        </div>
        <p>&copy; 2026 The Saffron Spoon. All rights reserved.</p>
        <!-- WRITE YOUR NAME BELOW: replace YOUR NAME HERE -->
        <p>
          Designed and Developed by <span class="name">YASHWANT RAJ P</span>
        </p>
      </footer>
    </div>
  </body>
</html>
```

menu.html

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>The Saffron Spoon - Menu</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="container">
      <header>
        <div class="logo">
          <svg
            class="mascot"
            width="110"
            height="150"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon mascot"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <ellipse
              cx="38"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <ellipse
              cx="82"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
          <div class="brand">
            <h1>THE SAFFRON SPOON</h1>
            <p class="tagline">Where every spoonful tells a story</p>
          </div>
        </div>
      </header>

      <nav>
        <ul>
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html" class="active">Menu</a></li>
          <li><a href="administration.html">Administration</a></li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>

      <main>
        <h2 class="page-title">Our Menu</h2>
        <p class="page-sub">
          Twelve little stories, served one spoonful at a time.
        </p>

        <div class="menu-grid">
          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food1.jpg -->
            <img src="images/food1.jpg" alt="Saffron-Kissed Penne" />
            <h3>Saffron-Kissed Penne</h3>
            <p>
              Penne dancing in a fiery tomato blush, finished with a golden
              thread of saffron.
            </p>
            <span class="price">₹250</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food2.jpg -->
            <img src="images/food2.jpg" alt="Ember Skewers" />
            <h3>Ember Skewers</h3>
            <p>
              Smoky, charred and kissed by the flame. One bite and you are
              hooked.
            </p>
            <span class="price">₹320</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food3.jpg -->
            <img src="images/food3.jpg" alt="Golden Citrus Salad" />
            <h3>Golden Citrus Salad</h3>
            <p>
              Tender chicken, crisp greens and a zesty whisper of fresh citrus.
            </p>
            <span class="price">₹280</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food4.jpg -->
            <img src="images/food4.jpg" alt="Sunrise Margherita" />
            <h3>Sunrise Margherita</h3>
            <p>
              A wood-fired crust glowing like dawn, topped with basil and
              melting cheese.
            </p>
            <span class="price">₹300</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food5.jpg -->
            <img src="images/food5.jpg" alt="Garden Spoonful Salad" />
            <h3>Garden Spoonful Salad</h3>
            <p>
              Cool cucumber, olives and feta, gathered fresh from the garden.
            </p>
            <span class="price">₹220</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food6.jpg -->
            <img src="images/food6.jpg" alt="Velvet Alfredo" />
            <h3>Velvet Alfredo</h3>
            <p>Silky ribbons of fettuccine wrapped in a creamy, velvety hug.</p>
            <span class="price">₹270</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food7.jpg -->
            <img src="images/food7.jpg" alt="Little Chef's Burger" />
            <h3>Little Chef's Burger</h3>
            <p>A crispy golden patty stacked high with the freshest veggies.</p>
            <span class="price">₹180</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food8.jpg -->
            <img src="images/food8.jpg" alt="Moonlit Grilled Fish" />
            <h3>Moonlit Grilled Fish</h3>
            <p>
              The day's best catch, grilled slow with herbs and lemon butter.
            </p>
            <span class="price">₹380</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food9.jpg -->
            <img src="images/food9.jpg" alt="Ruby Tomato Soup" />
            <h3>Ruby Tomato Soup</h3>
            <p>
              A warm spoonful of sunshine, served with garlic bread on the side.
            </p>
            <span class="price">₹140</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food10.jpg -->
            <img src="images/food10.jpg" alt="Golden Garlic Toast" />
            <h3>Golden Garlic Toast</h3>
            <p>
              Crisp outside, soft inside and buttery from the first crunch to
              the last.
            </p>
            <span class="price">₹120</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food11.jpg -->
            <img src="images/food11.jpg" alt="Sweet Finale Brownie" />
            <h3>Sweet Finale Brownie</h3>
            <p>
              Warm chocolate bliss with a cool scoop of vanilla, the perfect
              last spoonful.
            </p>
            <span class="price">₹160</span>
          </div>

          <div class="menu-item">
            <!-- ADD PHOTO HERE: images/food12.jpg -->
            <img src="images/food12.jpg" alt="Saffron Sparkle Cooler" />
            <h3>Saffron Sparkle Cooler</h3>
            <p>Chilled lemonade, fresh mint and a splash of golden sunshine.</p>
            <span class="price">₹80</span>
          </div>
        </div>
      </main>

      <footer>
        <div class="footer-logo">
          <svg
            width="45"
            height="60"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
        </div>
        <p>&copy; 2026 The Saffron Spoon. All rights reserved.</p>
        <!-- WRITE YOUR NAME BELOW: replace YOUR NAME HERE -->
        <p>
          Designed and Developed by <span class="name">YASHWANT RAJ P</span>
        </p>
      </footer>
    </div>
  </body>
</html>
```

administration.html

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>The Saffron Spoon - Administration</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="container">
      <header>
        <div class="logo">
          <svg
            class="mascot"
            width="110"
            height="150"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon mascot"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <ellipse
              cx="38"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <ellipse
              cx="82"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
          <div class="brand">
            <h1>THE SAFFRON SPOON</h1>
            <p class="tagline">Where every spoonful tells a story</p>
          </div>
        </div>
      </header>

      <nav>
        <ul>
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li>
            <a href="administration.html" class="active">Administration</a>
          </li>
          <li><a href="contact.html">Contact Us</a></li>
        </ul>
      </nav>

      <main>
        <h2 class="page-title">Administration</h2>
        <p class="page-sub">Meet the hearts behind every spoonful.</p>

        <div class="team-grid">
          <div class="person">
            <!-- ADD PHOTO HERE: images/person1.jpg -->
            <img src="images/person1.jpg" alt="Arun Kumar" />
            <h3>Arun Kumar</h3>
            <p>Founder &amp; Managing Director</p>
          </div>

          <div class="person">
            <!-- ADD PHOTO HERE: images/person2.jpg -->
            <img src="images/person2.jpg" alt="Meena Lakshmi" />
            <h3>Meena Lakshmi</h3>
            <p>Restaurant Manager</p>
          </div>

          <div class="person">
            <!-- ADD PHOTO HERE: images/person3.jpg -->
            <img src="images/person3.jpg" alt="Karthik Raja" />
            <h3>Karthik Raja</h3>
            <p>Head Chef</p>
          </div>

          <div class="person">
            <!-- ADD PHOTO HERE: images/person4.jpg -->
            <img src="images/person4.jpg" alt="Priya Dharshini" />
            <h3>Priya Dharshini</h3>
            <p>Assistant Manager</p>
          </div>

          <div class="person">
            <!-- ADD PHOTO HERE: images/person5.jpg -->
            <img src="images/person5.jpg" alt="Suresh Babu" />
            <h3>Suresh Babu</h3>
            <p>Accounts Officer</p>
          </div>

          <div class="person">
            <!-- ADD PHOTO HERE: images/person6.jpg -->
            <img src="images/person6.jpg" alt="Divya Bharathi" />
            <h3>Divya Bharathi</h3>
            <p>Guest Relations Officer</p>
          </div>
        </div>
      </main>

      <footer>
        <div class="footer-logo">
          <svg
            width="45"
            height="60"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
        </div>
        <p>&copy; 2026 The Saffron Spoon. All rights reserved.</p>
        <!-- WRITE YOUR NAME BELOW: replace YOUR NAME HERE -->
        <p>
          Designed and Developed by <span class="name">YASHWANT RAJ P</span>
        </p>
      </footer>
    </div>
  </body>
</html>
```

contact.html

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>The Saffron Spoon - Contact Us</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="container">
      <header>
        <div class="logo">
          <svg
            class="mascot"
            width="110"
            height="150"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon mascot"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <ellipse
              cx="38"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <ellipse
              cx="82"
              cy="95"
              rx="7"
              ry="4"
              fill="#E8743B"
              opacity="0.6"
            />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
          <div class="brand">
            <h1>THE SAFFRON SPOON</h1>
            <p class="tagline">Where every spoonful tells a story</p>
          </div>
        </div>
      </header>

      <nav>
        <ul>
          <li><a href="index.html">Home</a></li>
          <li><a href="menu.html">Menu</a></li>
          <li><a href="administration.html">Administration</a></li>
          <li><a href="contact.html" class="active">Contact Us</a></li>
        </ul>
      </nav>

      <main>
        <!-- ADD PHOTO: banner background is set in style.css (.contact-banner) -> images/contact-banner.jpg -->
        <div class="banner contact-banner">
          <h2>Let's Share a Table</h2>
          <p>
            Reserve your spot, ask us a question, or simply say hello. Saffy the
            Spoon loves good company and a warm welcome is always waiting for
            you.
          </p>
        </div>

        <!-- Quick contact cards -->
        <div class="info-grid">
          <div class="info-card">
            <span class="icon">📍</span>
            <h3>Visit Us</h3>
            <p>
              45, Main Road, Near Bus Stand,<br />Ramanathapuram,<br />Tamil
              Nadu - 623501, India
            </p>
          </div>
          <div class="info-card">
            <span class="icon">📞</span>
            <h3>Call Us</h3>
            <p>+91 98765 43210<br />+91 4567 234 567</p>
          </div>
          <div class="info-card">
            <span class="icon">✉️</span>
            <h3>Write to Us</h3>
            <p>hello@saffronspoon.com<br />booking@saffronspoon.com</p>
          </div>
          <div class="info-card">
            <span class="icon">🕑</span>
            <h3>Opening Hours</h3>
            <p>
              Mon - Fri: 2pm - 10pm<br />Sat: 2pm - 11pm<br />Sun: 2pm - 9pm
            </p>
          </div>
        </div>

        <!-- Reservation form + map -->
        <div class="contact-layout">
          <div class="form-box">
            <h2>Reserve Your Table</h2>
            <form action="#" method="post">
              <label for="name">Your Name</label>
              <input
                type="text"
                id="name"
                name="name"
                placeholder="Enter your full name"
              />

              <div class="form-row">
                <div>
                  <label for="email">E-mail</label>
                  <input
                    type="email"
                    id="email"
                    name="email"
                    placeholder="you@example.com"
                  />
                </div>
                <div>
                  <label for="phone">Phone</label>
                  <input
                    type="tel"
                    id="phone"
                    name="phone"
                    placeholder="+91 00000 00000"
                  />
                </div>
              </div>

              <div class="form-row">
                <div>
                  <label for="date">Date</label>
                  <input type="date" id="date" name="date" />
                </div>
                <div>
                  <label for="guests">Guests</label>
                  <select id="guests" name="guests">
                    <option>1 - 2 people</option>
                    <option>3 - 4 people</option>
                    <option>5 - 8 people</option>
                    <option>9 or more</option>
                  </select>
                </div>
              </div>

              <label for="message">Message</label>
              <textarea
                id="message"
                name="message"
                rows="4"
                placeholder="Tell Saffy about your special occasion..."
              ></textarea>

              <button type="submit" class="btn">Book My Table</button>
            </form>
          </div>

          <div class="map-box">
            <h2>Find Us Here</h2>
            <!-- ADD PHOTO HERE: images/map.jpg (screenshot of your location map) -->
            <img
              src="images/map.jpg"
              alt="Map showing The Saffron Spoon location"
            />
            <p>
              Look for the golden spoon above our door. Free parking is
              available right beside the restaurant.
            </p>
          </div>
        </div>
      </main>

      <footer>
        <div class="footer-logo">
          <svg
            width="45"
            height="60"
            viewBox="0 0 120 160"
            aria-label="Saffy the Spoon"
          >
            <rect
              x="54"
              y="122"
              width="12"
              height="34"
              rx="6"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <ellipse
              cx="60"
              cy="85"
              rx="38"
              ry="42"
              fill="#F4A300"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle cx="48" cy="80" r="4.5" fill="#2E2A27" />
            <circle cx="72" cy="80" r="4.5" fill="#2E2A27" />
            <path
              d="M48 98 Q60 112 72 98"
              fill="none"
              stroke="#2E2A27"
              stroke-width="3"
              stroke-linecap="round"
            />
            <circle
              cx="44"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="60"
              cy="20"
              r="16"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <circle
              cx="76"
              cy="28"
              r="15"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
            <rect
              x="40"
              y="38"
              width="40"
              height="16"
              rx="3"
              fill="#ffffff"
              stroke="#6B2737"
              stroke-width="3"
            />
          </svg>
        </div>
        <p>&copy; 2026 The Saffron Spoon. All rights reserved.</p>
        <!-- WRITE YOUR NAME BELOW: replace YOUR NAME HERE -->
        <p>
          Designed and Developed by <span class="name">YASHWANT RAJ P</span>
        </p>
      </footer>
    </div>
  </body>
</html>
```

style.css

```
/* =====================================================
   THE SAFFRON SPOON - Stylesheet
   ---------- Colour scheme ----------
   Primary (maroon)   : #6B2737  - name, headings, borders
   Navigation (dark)  : #2E2A27  - navigation bar
   Accent (saffron)   : #F4A300  - mascot, price tags, nav hover, buttons
   Card background    : #FDEBD3  - cards
   Page background    : #FAF7F2  - body
   Text               : #222222
   ===================================================== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Georgia, "Times New Roman", serif;
  background-color: #faf7f2;
  color: #222222;
  line-height: 1.7;
}

.container {
  width: 90%;
  max-width: 1200px;
  margin: 0 auto;
}

/* ---------- Header (mascot + restaurant name) ---------- */
header {
  text-align: center;
  padding: 25px 0 20px;
}
.logo {
  display: inline-flex;
  align-items: center;
  gap: 25px;
}
.brand {
  text-align: left;
}
.brand h1 {
  font-family: "Courier New", monospace;
  font-size: 42px;
  letter-spacing: 6px;
  color: #6b2737;
  line-height: 1.2;
}
.tagline {
  font-style: italic;
  color: #8a5a3c;
  font-size: 18px;
  letter-spacing: 1px;
}

/* ---------- Mascot animation (gentle floating) ---------- */
.mascot {
  animation: float 3s ease-in-out infinite;
}
@keyframes float {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
  100% {
    transform: translateY(0);
  }
}

/* ---------- Navigation ---------- */
nav {
  background-color: #2e2a27;
  border-radius: 30px;
  padding: 12px 40px;
  margin-bottom: 30px;
}
nav ul {
  list-style: none;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
}
nav a {
  display: block;
  color: #ffffff;
  text-decoration: none;
  font-family: "Courier New", monospace;
  font-size: 24px;
  font-weight: bold;
  padding: 6px 14px;
  border-radius: 20px;
}
nav a:hover,
nav a.active {
  background-color: #f4a300;
  color: #2e2a27;
}

/* ---------- Page headings ---------- */
h2.page-title {
  text-align: center;
  font-size: 36px;
  color: #6b2737;
  margin-bottom: 10px;
}
.page-sub {
  text-align: center;
  font-style: italic;
  margin-bottom: 30px;
}

/* ---------- Banner (Home + Contact) ---------- */
.banner {
  background-color: #6b2737;
  background-image: url("images/banner.jpg");
  background-size: cover;
  background-position: center;
  border-radius: 25px;
  padding: 45px 30px;
  color: #ffffff;
  margin-bottom: 30px;
}
.banner h2 {
  font-size: 44px;
  margin-bottom: 40px;
  text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.7);
}
.banner p {
  max-width: 1000px;
  text-shadow: 1px 1px 4px rgba(0, 0, 0, 0.8);
}
.contact-banner {
  background-image: url("images/contact-banner.jpg");
}

/* ---------- Home cards ---------- */
.cards {
  display: flex;
  gap: 30px;
  margin-bottom: 30px;
}
.card {
  flex: 1;
  background-color: #fdebd3;
  border-radius: 25px;
  padding: 30px;
}
.card h2 {
  font-size: 32px;
  margin-bottom: 30px;
}
.card img {
  width: 100%;
  height: 240px;
  object-fit: cover;
  display: block;
  margin-bottom: 25px;
  background-color: #e0d2bd;
}
.card p {
  margin-bottom: 20px;
}
.card a {
  color: #6b2737;
  font-weight: bold;
}
.card a:hover {
  color: #c7871a;
}
.hours {
  margin-left: 50px;
}

/* ---------- Menu page ---------- */
.menu-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 25px;
  margin-bottom: 30px;
}
.menu-item {
  background-color: #fdebd3;
  border-radius: 20px;
  padding: 15px;
  text-align: center;
}
.menu-item img {
  width: 100%;
  height: 170px;
  object-fit: cover;
  border-radius: 14px;
  background-color: #e0d2bd;
  margin-bottom: 12px;
}
.menu-item h3 {
  color: #6b2737;
  font-size: 20px;
}
.menu-item p {
  font-size: 15px;
  margin: 5px 0 10px;
  font-style: italic;
}
.price {
  display: inline-block;
  background-color: #f4a300;
  color: #2e2a27;
  font-weight: bold;
  padding: 2px 14px;
  border-radius: 15px;
}

/* ---------- Administration page ---------- */
.team-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  margin-bottom: 30px;
}
.person {
  background-color: #fdebd3;
  border-radius: 20px;
  padding: 25px;
  text-align: center;
}
.person img {
  width: 170px;
  height: 170px;
  object-fit: cover;
  border-radius: 50%;
  border: 5px solid #6b2737;
  background-color: #e0d2bd;
  margin-bottom: 15px;
}
.person h3 {
  font-size: 22px;
}
.person p {
  color: #6b2737;
  font-weight: bold;
}

/* ---------- Contact page ---------- */
.info-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 30px;
}
.info-card {
  background-color: #fdebd3;
  border-radius: 20px;
  padding: 25px 20px;
  text-align: center;
  border-bottom: 5px solid #f4a300;
}
.info-card .icon {
  display: block;
  font-size: 36px;
  margin-bottom: 8px;
}
.info-card h3 {
  color: #6b2737;
  margin-bottom: 8px;
}
.info-card p {
  font-size: 15px;
}

.contact-layout {
  display: flex;
  gap: 30px;
  margin-bottom: 30px;
}
.form-box,
.map-box {
  flex: 1;
  background-color: #fdebd3;
  border-radius: 25px;
  padding: 30px;
}
.form-box h2,
.map-box h2 {
  color: #6b2737;
  margin-bottom: 15px;
}
.form-box label {
  display: block;
  font-weight: bold;
  margin-top: 10px;
}
.form-box input,
.form-box textarea,
.form-box select {
  width: 100%;
  padding: 10px;
  margin-top: 4px;
  border: 2px solid #e0c9a6;
  border-radius: 10px;
  font-family: Georgia, serif;
  font-size: 16px;
  background-color: #ffffff;
}
.form-box input:focus,
.form-box textarea:focus,
.form-box select:focus {
  outline: none;
  border-color: #6b2737;
}
.form-row {
  display: flex;
  gap: 15px;
}
.form-row div {
  flex: 1;
}
.btn {
  margin-top: 20px;
  background-color: #6b2737;
  color: #ffffff;
  border: none;
  border-radius: 25px;
  padding: 12px 35px;
  font-family: "Courier New", monospace;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
}
.btn:hover {
  background-color: #f4a300;
  color: #2e2a27;
}
.map-box img {
  width: 100%;
  height: 330px;
  object-fit: cover;
  border-radius: 15px;
  background-color: #e0d2bd;
  display: block;
  margin-bottom: 15px;
}

/* ---------- Footer ---------- */
footer {
  border-top: 3px solid #6b2737;
  padding: 25px 0;
  text-align: center;
  margin-top: 20px;
}
footer .footer-logo {
  margin-bottom: 10px;
}
footer p {
  color: #444444;
}
footer .name {
  color: #6b2737;
  font-weight: bold;
}

/* ---------- Small screens ---------- */
@media (max-width: 900px) {
  .cards,
  .contact-layout {
    flex-direction: column;
  }
  .menu-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .team-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .info-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .brand h1 {
    font-size: 26px;
    letter-spacing: 3px;
  }
  .tagline {
    font-size: 14px;
  }
  nav a {
    font-size: 18px;
  }
}
@media (max-width: 560px) {
  .menu-grid,
  .team-grid,
  .info-grid {
    grid-template-columns: 1fr;
  }
  .form-row {
    flex-direction: column;
    gap: 0;
  }
}
```

# OUTPUT:

HOME PAGE 1:
![home1](Experiment-5/h1.png)

HOME PAGE 2:
![home2](Experiment-5/h2.png)

HOME PAGE 3:
![home3](Experiment-5/h3.png)

HOME PAGE 4:
![home4](Experiment-5/h4.png)

HOVER EFFECT ON MENU:
![hover](Experiment-5/hover.png)

MENU PAGE 1:
![menu1](Experiment-5/m1.png)

MENU PAGE 2:
![menu2](Experiment-5/m2.png)

MENU PAGE 3:
![menu3](Experiment-5/m3.png)

ADMINISTRATION PAGE 1:
![admin1](Experiment-5/a1.png)

ADMINISTRATION PAGE 2:
![admin2](Experiment-5/a2.png)

CONTACT PAGE 1:
![contact1](Experiment-5/c1.png)

CONTACT PAGE 2:
![contact2](Experiment-5/c2.png)

CONTACT PAGE 3:
![contact3](Experiment-5/c3.png)

# RESULT:

The program for designing software company website using HTML and CSS is completed successfully.
