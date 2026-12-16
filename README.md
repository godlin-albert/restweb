# Ex.05 Restaurant Website
## Date: 17/12/26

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
home.html
<html>
<head>
    <title>My Hotel Website</title>

    <link rel="stylesheet" href="home.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <div class="whatever">
        <h1>FRITZ</h1>
        <h2>Taste the happiness, soda and music</h2>
        <p class="quote">"Food is not just eating energy. It's an experience"</p>
        <p class="intro">A welcoming neighborhood restaurant serving freshly prepared food and drinks in warm, relaxed setting and a piano concert.</p>
    <div class="photos">
        <img src="hotel.png">
        <img src="courtyar hotel.png" alt="Restaurant courtyard">
        </div>

    </div>

    
    <footer>
        &copy;Godlin A (26012702)
    </footer>

</body>
</html>


home.css
body 
{
    margin: 0;
    background-image:url(backgroun.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family:"Times New Roman";
    color: antiquewhite;
}

header
{
    background-color: #efa267;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #08060b;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}


.whatever 
{
    padding: 30px;
}


h1 
{
    font-size: 70px;
    color: #140e03;
    margin: 0;
    font-weight: bold;
}


h2 
{
    font-size: 38px;
    margin-top: 0;
    margin-bottom: 20px;
}


p 
{
    font-size: 70px;
    color: #140e03;
    margin: 0;
    font-weight: bold;
}


.quote 
{
    text-align: center;
    font-size: 24px;
    font-style: italic;
    margin-top: 20px;
}


.intro 
{
    text-align: center;
    font-size: 22px;
    margin: 30px;
}

.photos 
{
    display: flex;
    justify-content: center;
    gap: 100px;
}

.photos img 
{
    width: 45%;
    height: 300px;
    border: 4px solid rgba(14, 13, 12, 0.82);
    border-radius: 18px;
}


footer 
{
    background-color: #ed9e77;
    color: #0a0606;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}
```

```
menu.html
<html>
<head>
    <title>Menu</title>

    <link rel="stylesheet" href="menu.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
        <h1>MENU</h1>
            <div class="cards">
                <div class="card"><img src="Loaded fries.jpg" alt="Loaded Truffle Fries"><h3>Loaded Truffle Fries</h3><p>Rs. 290</p></div>
                <div class="card"><img src="fried calamri.jpg" alt="Crispy Calamari"><h3>Crispy Calamari</h3><p>Rs. 500</p></div>
                <div class="card"><img src="BBQ  Ribs.jpg" alt="BBQ Ribs"><h3>BBQ Ribs</h3><p>Rs. 550</p></div>
                <div class="card"><img src="Shrimp Burger.jpg" alt="Cheeseburger"><h3>Cheeseburger</h3><p>Rs. 520</p></div>
                <div class="card"><img src="Margherita Pizza.jpg" alt="Margherita"><h3>Margherita</h3><p>Rs. 370</p></div>
                <div class="card"><img src="Creamy Mushrooms.jpg" alt="Creamy Mushroom"><h3>Creamy Mushroom</h3><p>Rs. 410</p></div>
                <div class="card"><img src="Baked Lemon Garlic Butter.jpg" alt="Salmon with Butter"><h3>Salmon with Butter</h3><p>Rs. 650</p></div>
                <div class="card"><img src="brownie.jpg" alt="Warm brownie"><h3>Warm brownie</h3><p>Rs. 400</p></div>
            </div>
    <footer>
        &copy;Godlin A (26012702)
    </footer>

</body>
</html>

menu.css
body 
{
    margin: 0;
    background-image: url(backgroun.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #f6cc5a;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #b47eed;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}
h1
{
  color: #0f0b03;
  font-size: 70px;
  margin: 22px 0 10px;
}
.cards {
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
 
}
.card {
  background: rgba(29, 21, 1, 0.96);
  color: #f5b18a;
  width: 220px;
  padding: 12px 12px 18px;
  border-radius: 16px;
  text-align: center;
}
.card img
{
 width: 100%;
 height:160px;

}
footer 
{
    background-color: #605c5a;
    color: #e8e2e2;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}
```
```
admin.html
<html>
<head>
    <title>Admin</title>

    <link rel="stylesheet" href="admin.css">
</head>

<body >

    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>ADMINISTRATION TEAM</h1>
      <div class="cards">
        <div class="card person"><img src="me.jpeg" alt="GODLIN"><h3>Godlin A</h3><p>CEO</p></div>
        <div class="card person"><img src="sis.jpeg" alt="GRACELIN"><h3>Gracelin A</h3><p>Customer Service Manager</p></div>
        <div class="card person"><img src="mom.jpeg" alt="MERCY PREMA KUMARI"><h3>Mercy prema kumari K</h3><p>Marketing Manager</p></div>
        <div class="card person"><img src="dad.jpeg" alt="ALBERT VICTOR RAJ"><h3>Albert Victor raj</h3><p>Operations Manager</p></div>
        <div class="card person"><img src="vijay.jpeg" alt="JOSEPH VIJAY"><h3>Joseph vijay</h3><p>HR Manager</p></div>
        <div class="card person"><img src="dhoni.jpeg" alt="MAHENDRA SINGH DHONI"><h3>Mahendra singh dhoni </h3><p>Executive Chef</p></div>
      </div>
      <footer>
        &copy;Godlin A (26012702)
    </footer>

</body>
</html>

admin.css
body 
{
    margin: 0;
    background-image: url(backgroun.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: #fef855;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}
h1
{
  color: #f8daa8;
  font-size: 70px;
  margin: 22px 0 10px;
}
.cards {
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
 
}
.card {
  background: rgba(240, 71, 203, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border-radius: 16px;
  text-align: center;
}
.card img
{
 width: 100%;
 height:260px;
}
footer 
{
    background-color: #f55de6;
    color: #1d1515;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}
```
```
contact.html
<html>
    <head>
        <title>Contact</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

        <h1>CONTACT</h1>
        <div class="contact-info">
            <h3>Visit us at:</h3>
            <p>gg restaurant,<br>46,vip nagar ,<br> chennai ,<br>India.</p>
            <h3>Phone:</h3>
            <p>+91 6379602377</p>
            <h3>Email ID:</h3>
            <p>ggrestaurants@gmail.com</p>
        </div>
        <footer>
            &copy;Godlin A (26012702)
        </footer>

    </body>
</html>

contact.css
body
{
    margin: 0;
    background-image: url(backgroun.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}
header
{
    background-color: #52b1fa;
    padding: 18px;
    width: 37%;
    position: fixed;
    top: 0;
    right: 0;
    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 18px;
    font-family: Verdana, sans-serif;
    font-weight: bold;
}

.contact-info 
{
  
  margin: auto;
  padding: 28px 36px;
  border-radius: 18px;
 
}
h1
{
  color: #000000;
  font-size: 70px;
  margin: 22px 0 10px;
}
.contact-info h3 
{
  color: #f2eaea;
  font-size: 25px;
  margin: 22px 0 10px;
}
.contact-info p 
{
    color:rgb(232, 229, 225);
    font-size: 18px;
    line-height: 1.55;
}
footer 
{
    background-color: #f98b54;
    color: #130b0b;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom:0;
}

```

## OUTPUT:
![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
