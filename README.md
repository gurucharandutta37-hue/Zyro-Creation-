# Zyro-Creation-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Zyra Jewelry Store</title>
  <style>
    /* General Styles */
    body {
      font-family: 'Arial', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #fff;
      color: #333;
      overflow-x: hidden;
    }

    /* Header */
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px;
      background-color: #f8f5f0;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      animation: fadeDown 1s ease;
    }

    header .logo {
      font-size: 32px;
      font-weight: bold;
      color: #b78a4d;
      font-family: 'Georgia', serif;
      letter-spacing: 2px;
      cursor: pointer;
    }

    header nav a {
      margin-left: 20px;
      text-decoration: none;
      color: #333;
      font-weight: bold;
      transition: color 0.3s;
    }

    header nav a:hover {
      color: #b78a4d;
    }

    /* Hero */
    .hero {
      text-align: center;
      padding: 70px 20px;
      background-color: #fcf8f5;
      animation: fadeIn 1.2s ease;
    }

    .hero h1 {
      font-size: 42px;
      color: #b78a4d;
      margin-bottom: 10px;
      animation: slideUp 1s ease;
    }

    .hero p {
      font-size: 18px;
      color: #555;
      animation: slideUp 1.3s ease;
    }

    /* Products */
    .product-list {
      display: flex;
      justify-content: center;
      gap: 25px;
      flex-wrap: wrap;
      padding: 30px 20px;
    }

    .product {
      border: 1px solid #ddd;
      padding: 15px;
      text-align: center;
      width: 220px;
      border-radius: 15px;
      background-color: #fff;
      box-shadow: 0 5px 15px rgba(0,0,0,0.05);
      transform: translateY(50px);
      opacity: 0;
      animation: fadeUp 1s forwards;
    }

    .product:nth-child(1){animation-delay: 0.2s;}
    .product:nth-child(2){animation-delay: 0.4s;}
    .product:nth-child(3){animation-delay: 0.6s;}
    .product:nth-child(4){animation-delay: 0.8s;}
    .product:nth-child(5){animation-delay: 1s;}

    .product img {
      width: 100%;
      border-radius: 15px;
      transition: transform 0.5s, box-shadow 0.5s;
    }

    .product img:hover {
      transform: scale(1.1);
      box-shadow: 0 10px 25px rgba(183,138,77,0.4);
    }

    .product h3 {
      margin: 10px 0 5px 0;
      color: #b78a4d;
    }

    .product p {
      font-size: 14px;
      color: #555;
    }

    .product button {
      padding: 10px 15px;
      background-color: #b78a4d;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 10px;
      transition: background-color 0.3s, transform 0.3s;
    }

    .product button:hover {
      background-color: #9c6f3f;
      transform: scale(1.05);
    }

    /* Cart & Order */
    section#cart {
      padding: 30px 20px;
      background-color: #fcf8f5;
      max-width: 650px;
      margin: 40px auto;
      border-radius: 15px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.05);
      animation: fadeIn 1s ease;
    }

    ul {
      list-style: none;
      padding-left: 0;
    }

    ul li {
      display: flex;
      justify-content: space-between;
      margin: 12px 0;
      border-bottom: 1px solid #ddd;
      padding-bottom: 6px;
    }

    form {
      display: flex;
      flex-direction: column;
    }

    form label {
      margin-top: 10px;
      font-weight: bold;
    }

    form input, form textarea, form select {
      padding: 10px;
      margin-top: 5px;
      border-radius: 8px;
      border: 1px solid #ddd;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 20px;
      background-color: #f8f5f0;
      margin-top: 40px;
    }

    /* Animations */
    @keyframes fadeIn {
      from {opacity: 0;}
      to {opacity: 1;}
    }

    @keyframes fadeUp {
      from {opacity: 0; transform: translateY(50px);}
      to {opacity: 1; transform: translateY(0);}
    }

    @keyframes fadeDown {
      from {opacity: 0; transform: translateY(-50px);}
      to {opacity: 1; transform: translateY(0);}
    }

    @keyframes slideUp {
      from {opacity: 0; transform: translateY(30px);}
      to {opacity: 1; transform: translateY(0);}
    }
  </style>
</head>
<body>

<!-- Header -->
<header>
  <div class="logo">Zyra</div>
  <nav>
    <a href="#products">Products</a>
    <a href="#cart">Cart & Order</a>
  </nav>
</header>

<!-- Hero Section -->
<section class="hero">
  <h1>Welcome to Zyra Jewelry</h1>
  <p>Elegant. Premium. Timeless.</p>
</section>

<!-- Products -->
<section id="products">
  <h2 style="text-align:center; color:#b78a4d;">Our Collection</h2>
  <div class="product-list">
    <!-- Product 1 -->
    <div class="product">
      <img src="gold_necklace.jpg" alt="Gold Necklace">
      <h3>Gold Necklace</h3>
      <p>Price: ₹5000</p>
      <p>Description: Elegant handcrafted gold necklace.</p>
      <button onclick="addToCart('Gold Necklace', 5000)">Add to Cart</button>
    </div>
    <!-- Product 2 -->
    <div class="product">
      <img src="diamond_ring.jpg" alt="Diamond Ring">
      <h3>Diamond Ring</h3>
      <p>Price: ₹12000</p>
      <p>Description: Sparkling diamond ring for special occasions.</p>
      <button onclick="addToCart('Diamond Ring', 12000)">Add to Cart</button>
    </div>
    <!-- Product 3 -->
    <div class="product">
      <img src="silver_earrings.jpg" alt="Silver Earrings">
      <h3>Silver Earrings</h3>
      <p>Price: ₹3000</p>
      <p>Description: Stylish silver earrings for daily wear.</p>
      <button onclick="addToCart('Silver Earrings', 3000)">Add to Cart</button>
    </div>
    <!-- Product 4 -->
    <div class="product">
      <img src="pearl_necklace.jpg" alt="Pearl Necklace">
      <h3>Pearl Necklace</h3>
      <p>Price: ₹7500</p>
      <p>Description: Beautiful pearl necklace for weddings.</p>
      <button onclick="addToCart('Pearl Necklace', 7500)">Add to Cart</button>
    </div>
    <!-- Product 5 -->
    <div class="product">
      <img src="gold_bangles.jpg" alt="Gold Bangles">
      <h3>Gold Bangles</h3>
      <p>Price: ₹4500</p>
      <p>Description: Elegant gold bangles set for festive occasions.</p>
      <button onclick="addToCart('Gold Bangles', 4500)">Add to Cart</button>
    </div>
  </div>
</section>

<!-- Cart & Order -->
<section id="cart">
  <h2 style="color:#b78a4d;">Your Cart</h2>
  <ul id="cart-items"></ul>
  <p id="total">Total: ₹0</p>

  <h3 style="color:#b78a4d;">Customer Details</h3>
  <form id="order-form">
    <label for="name">Full Name:</label>
    <input type="text" id="name" required>

    <label for="phone">Phone Number:</label>
    <input type="tel" id="phone" required>

    <label for="address">Shipping Address:</label>
    <textarea id="address" required></textarea>

    <button type="submit">Place Order on WhatsApp</button>
  </form>
  <p id="order-msg" style="color:green;"></p>
</section>

<!-- Footer -->
<footer>
  <p>&copy; 2025 Zyra Jewelry. All rights reserved.</p>
</footer>

<!-- JS Cart Functionality -->
<script>
  let cart = [];
  let total = 0;

  function addToCart(name, price) {
    cart.push({ name, price });
    total += price;
    renderCart();
  }

  function renderCart() {
    const cartItems = document.getElementById('cart-items');
    cartItems.innerHTML = '';
    cart.forEach((item, index) => {
      const li = document.createElement('li');
      li.textContent = `${item.name} - ₹${item.price}`;

      const removeBtn = document.createElement('button');
      removeBtn.textContent = 'Remove';
      removeBtn.onclick = () => removeFromCart(index);
      li.appendChild(removeBtn);

      cartItems.appendChild(li);
    });
    document.getElementById('total').textContent = `Total: ₹${total}`;
  }

  function removeFromCart(index) {
    total -= cart[index].price;
    cart.splice(index, 1);
    renderCart();
  }

  document.getElementById('order-form').addEventListener('submit', function(e) {
    e.preventDefault();
    if(cart.length === 0){ alert('Your cart is empty!'); return; }

    const
