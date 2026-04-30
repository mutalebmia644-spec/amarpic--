# amarpic--
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AmarPick - Shop</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: #f4f4f4;
}

header {
    background: #111;
    color: white;
    padding: 15px;
    text-align: center;
}

.banner {
    background: url('https://via.placeholder.com/800x300') no-repeat center;
    background-size: cover;
    color: white;
    padding: 60px;
    text-align: center;
}

.container {
    padding: 20px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.card img {
    width: 100%;
    border-radius: 10px;
}

.btn {
    display: inline-block;
    margin-top: 10px;
    padding: 10px;
    background: #25D366;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}

.contact {
    background: #222;
    color: white;
    padding: 20px;
    text-align: center;
}

footer {
    background: #000;
    color: white;
    text-align: center;
    padding: 10px;
}
</style>

</head>

<body>

<header>
    <h1>AmarPick - আমার পছন্দ</h1>
    <p>Smart Online Shopping</p>
</header>

<div class="banner">
    <h2>Welcome to AmarPick</h2>
    <p>Best Deals Everyday 🔥</p>
</div>

<div class="container">
    <h2>Our Products</h2>

    <div class="products">

        <div class="card">
            <img src="https://via.placeholder.com/200" alt="">
            <h3>T-Shirt</h3>
            <p>৳499</p>
            <a href="https://wa.me/8801707275808?text=I want to buy T-Shirt from AmarPick" class="btn">Order on WhatsApp</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/200" alt="">
            <h3>Headphone</h3>
            <p>৳899</p>
            <a href="https://wa.me/8801707275808?text=I want to buy Headphone from AmarPick" class="btn">Order on WhatsApp</a>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/200" alt="">
            <h3>Book</h3>
            <p>৳299</p>
            <a href="https://wa.me/8801707275808?text=I want to buy Book from AmarPick" class="btn">Order on WhatsApp</a>
        </div>

    </div>
</div>

<div class="contact">
    <h2>Contact Us</h2>
    <p>📞 01707275808</p>
    <p>💳 bKash: 01707275808</p>
    <p>📧 amarpick@email.com</p>

    <p>
        👉 Facebook Page: <br>
        <a href="https://www.facebook.com/share/17RDREakD8/" style="color: #00acee;">
            Visit Our Page
        </a>
    </p>
</div>

<footer>
    <p>© 2026 AmarPick</p>
</footer>

</body>
</html>
