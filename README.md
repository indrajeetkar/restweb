# Ex.05 Complex Problem: Restaurant Website
## Date: 30/11/2026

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
Publish the website in Localhost.

## PROGRAM:
```
<html>
    <head>
        <link rel="stylesheet" href="shop.css">
    </head>
    <body>
        <br><br>
        <h1 class="rus">Yorichi Restaurant</h1>
        <br><br>
        <h2 class="rus">Taste the best food available in the world</h2>
        <h3 class="rus">We make best,Serve best</h3>
        <img src="rest.png" class="rest">
        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <footer>
            Indrajeet Kar &copy; 26011904
        </footer>
    </body>
</html>
.header
{
    display: flex;
    border: 2px solid red;
    padding: 8px;
    background-color: rgb(215, 4, 4);
    position:fixed;
    width: 100%;
    top: 0%;
    left: 0%;
    justify-content: space-evenly;
}
footer
{
    position: fixed;
    bottom: 0;
    background: goldenrod;
    width: 100%;
    left: 0;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,yellow,blue,red);
}
a
{
    text-decoration: none;
    color: black;
}
.head-child1
{
    background-color: aqua;
}
.head-child2
{
    background-color: aqua;
}
.head-child3
{
    background-color: aqua;
}
.head-child4
{
    background-color: aqua;
}
.rus
{
    color: yellow;
}
<html>
    <head>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        <br><br>
        <h1 class="menu">Food Menu</h1>
        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="waffle.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Waffle</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.119</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="chickentikka.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Chicken tikka</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.140</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="chickenchilly.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Chicken chilly</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.159</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="pannerbutter.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Panner butter masala</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.139</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="friedrice.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Fried rice</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.149</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="naan.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Naan</h3>
            </div>
            <div class="card-child3">
                <h3>Rs.79</h3>
            </div>
        </div>
        </div>
        <footer>
            Indrajeet Kar &copy; 26011904
        </footer>
    </body>
</html>
.header
{
    display: flex;
    border: 2px solid red;
    padding: 8px;
    background-color: rgb(215, 4, 4);
    position:fixed;
    width: 100%;
    top: 0%;
    left: 0%;
    justify-content: space-evenly;
}
footer
{
    position: fixed;
    bottom: 0;
    background: goldenrod;
    width: 100%;
    left: 0;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,yellow,blue,red);
}
a
{
    text-decoration: none;
    color: black;
}
.head-child1
{
    background-color: aqua;
}
.head-child2
{
    background-color: aqua;
}
.head-child3
{
    background-color: aqua;
}
.head-child4
{
    background-color: aqua;
}
.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: rgb(174, 12, 39);
    border-radius: 20px;
    padding: 50px;
    margin-top: 200;
}
.parent-card
{
    display: flex;
    
}
.img
{
    height: 200px;
    width: 180px;
}
.menu
{
    color: aqua;
}
<html>
    <head>
        <link rel="stylesheet" href="admin.css"
    </head>
    <body>
        <br><br><br>
        <h1 class="ad">Administration Team</h1>
        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="CEO.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Indrajeet Kar</h3>
            </div>
            <div class="card-child3">
                <h3>CEO</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="marketing.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Moorthy anna</h3>
            </div>
            <div class="card-child3">
                <h3>Marketing Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="operation.png" class="img">
            </div>
            <div class="card-child2">
                <h3>ghost</h3>
            </div>
            <div class="card-child3">
                <h3>Operation Manager</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="hr.png" class="img">
            </div>
            <div class="card-child2">
                <h3>ayanokoji</h3>
            </div>
            <div class="card-child3">
                <h3>HR</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="executive.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Muzan</h3>
            </div>
            <div class="card-child3">
                <h3>Executive Chef</h3>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="customer.png" class="img">
            </div>
            <div class="card-child2">
                <h3>Gojo</h3>
            </div>
            <div class="card-child3">
                <h3>Customer Service Manager</h3>
            </div>
        </div>
        </div>
        <footer>
            Indrajeet Kar &copy; 26011904
        </footer>
    </body>
</html>
.header
{
    display: flex;
    border: 2px solid red;
    padding: 8px;
    background-color: rgb(215, 4, 4);
    position:fixed;
    width: 100%;
    top: 0%;
    left: 0%;
    justify-content: space-evenly;
}
footer
{
    position: fixed;
    bottom: 0;
    background: goldenrod;
    width: 100%;
    left: 0;
}
body
{
    background: linear-gradient(-45deg,purple,yellow,blue,red);
}
a
{
    text-decoration: none;
    color: black;
}
.head-child1
{
    background-color: aqua;
}
.head-child2
{
    background-color: aqua;
}
.head-child3
{
    background-color: aqua;
}
.head-child4
{
    background-color: aqua;
}
.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: rgb(12, 98, 174);
    border-radius: 20px;
    padding: 50px;
    margin-top: 200;
}
.parent-card
{
    display: flex;
    
}
.img
{
    height: 200px;
    width: 180px;
}
.ad
{
    color: aqua;
}
<html>
    <head>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>
        </footer>
        <h1 class="cont">Contact</h1>
        <h2>Visit Us At:</h2>
        <br><br>
        <h3>Saveetha hostel</h3>
        <h3>Thandalam</h3>
        <h3>Chennai</h3>
        <h3>6000012</h3>
        <br><br>
        <h2>Phone number</h2>
        <h3>+91 9000123456</h3>
        <br><br>
        <h2>Email address</h2>
        <h3>Yorichirest@gmail.com</h3>
        <footer>
            Indrajeet Kar &copy; 26011904
        </footer>
    </body>
.header
{
    display: flex;
    border: 2px solid red;
    padding: 8px;
    background-color: rgb(215, 4, 4);
    position:fixed;
    width: 100%;
    top: 0%;
    left: 0%;
    justify-content: space-evenly;
}
footer
{
    position: fixed;
    bottom: 0;
    background: goldenrod;
    width: 100%;
    left: 0;
    text-align: center;
}
body
{
    background: linear-gradient(-45deg,purple,yellow,blue,red);
}
a
{
    text-decoration: none;
    color: black;
}
.cont
{
    color: rgb(17, 154, 240);
}
.head-child1
{
    background-color: aqua;
}
.head-child2
{
    background-color: aqua;
}
.head-child3
{
    background-color: aqua;
}
.head-child4
{
    background-color: aqua;
}
```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
