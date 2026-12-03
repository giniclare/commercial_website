# Ex02 Commercial Website
## Date: 03/12/2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM

index.html
```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Shopping Store</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navigation Bar -->
    <header>
        <nav class="navbar">
            <h2>ShopEasy</h2>
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Welcome to ShopEasy</h1>
        <p>Discover amazing products at the best prices!</p>
        <a href="#products" class="btn">Shop Now</a>
    </section>

    <!-- Product Section -->
    <section class="products" id="products">
        <h1>Our Products</h1>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400" alt="Headphones">
                <h3>Headphones</h3>
                <p>Price: ₹999</p>
                <button>Buy Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400" alt="Watch">
                <h3>Smart Watch</h3>
                <p>Price: ₹1499</p>
                <button>Buy Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400" alt="Shoes">
                <h3>Sports Shoes</h3>
                <p>Price: ₹1999</p>
                <button>Buy Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1503602642458-232111445657?w=400" alt="Chair">
                <h3>Modern Chair</h3>
                <p>Price: ₹2499</p>
                <button>Buy Now</button>
            </div>

        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <h2>About Us</h2>
        <p>ShopEasy provides quality products at affordable prices.
           We make online shopping simple and convenient.</p>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <h3>ShopEasy</h3>
        <p>Email: shopeasy@gmail.com</p>
        <p>© 2026 ShopEasy. All Rights Reserved.</p>
    </footer>

</body>
</html>

```

style.css
```css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Navigation Bar */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #222;
    color: white;
    padding: 20px 40px;
}

.navbar h2 {
    color: orange;
}

.navbar ul {
    display: flex;
    list-style: none;
    gap: 25px;
}

.navbar a {
    color: white;
    text-decoration: none;
}

.navbar a:hover {
    color: orange;
}

/* Hero Section */
.hero {
    background-color: #e9f0f5;
    text-align: center;
    padding: 70px 20px;
}

.hero h1 {
    font-size: 35px;
    margin-bottom: 15px;
}

.hero p {
    margin-bottom: 25px;
}

.btn {
    background-color: orange;
    color: white;
    padding: 12px 25px;
    text-decoration: none;
    border-radius: 5px;
}

/* Products Section */
.products {
    padding: 40px 20px;
    text-align: center;
}

.products h1 {
    margin-bottom: 30px;
}

.product-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.product-card {
    width: 230px;
    padding: 15px;
    border: 1px solid #ddd;
    border-radius: 10px;
    box-shadow: 0 3px 8px #ccc;
}

.product-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 8px;
}

.product-card h3 {
    margin: 12px 0;
}

.product-card p {
    margin-bottom: 15px;
}

.product-card button {
    background-color: orange;
    color: white;
    border: none;
    padding: 10px 20px;
    cursor: pointer;
    border-radius: 5px;
}

.product-card button:hover {
    background-color: #222;
}

/* About Section */
.about {
    background-color: #f2f2f2;
    text-align: center;
    padding: 40px 20px;
}

.about p {
    margin-top: 15px;
}

/* Footer */
footer {
    background-color: #222;
    color: white;
    text-align: center;
    padding: 25px;
    line-height: 1.8;
}

/* Responsive Design */
@media (max-width: 600px) {
    .navbar {
        flex-direction: column;
        gap: 15px;
    }

    .navbar ul {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .product-container {
        flex-direction: column;
        align-items: center;
    }

    .hero h1 {
        font-size: 25px;
    }
}

```
## OUTPUT
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)


## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
