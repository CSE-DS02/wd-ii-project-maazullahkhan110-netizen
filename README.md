<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ShopKart - Online Shopping</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Segoe UI, sans-serif;
}

body{
    background:#f4f4f4;
}

header{
    background:#131921;
    color:white;
    padding:15px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
}

.logo{
    font-size:28px;
    font-weight:bold;
}

.search-box input{
    padding:10px;
    width:300px;
    border:none;
    border-radius:5px;
}

.cart{
    font-size:20px;
}

.banner{
    background:url('https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=1200');
    height:250px;
    background-size:cover;
    background-position:center;
}

.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:30px;
}

.card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:15px;
}

.card h3{
    margin-bottom:10px;
}

.price{
    color:green;
    font-size:20px;
    font-weight:bold;
    margin-bottom:10px;
}

button{
    width:100%;
    padding:10px;
    border:none;
    background:#ff9900;
    color:white;
    font-size:16px;
    cursor:pointer;
    border-radius:5px;
}

button:hover{
    background:#e68a00;
}

.cart-section{
    background:white;
    margin:20px;
    padding:20px;
    border-radius:10px;
}

.cart-item{
    margin:8px 0;
}

.total{
    margin-top:10px;
    font-size:20px;
    font-weight:bold;
}

footer{
    background:#131921;
    color:white;
    text-align:center;
    padding:15px;
    margin-top:30px;
}
</style>
</head>

<body>

<header>
    <div class="logo">ShopKart</div>

    <div class="search-box">
        <input type="text" id="search" placeholder="Search products..." onkeyup="searchProducts()">
    </div>

    <div class="cart">
        🛒 Cart: <span id="count">0</span>
    </div>
</header>

<div class="banner"></div>

<section class="products" id="products">

<div class="card">
<img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=600">
<div class="card-content">
<h3>iPhone 15</h3>
<p class="price">₹79,999</p>
<button onclick="addToCart('iPhone 15',79999)">Add To Cart</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1598327105666-5b89351aff97?w=600">
<div class="card-content">
<h3>Samsung Galaxy</h3>
<p class="price">₹49,999</p>
<button onclick="addToCart('Samsung Galaxy',49999)">Add To Cart</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600">
<div class="card-content">
<h3>Men T-Shirt</h3>
<p class="price">₹999</p>
<button onclick="addToCart('Men T-Shirt',999)">Add To Cart</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?w=600">
<div class="card-content">
<h3>Women's Fashion Dress</h3>
<p class="price">₹1,499</p>
<button onclick="addToCart('Fashion Dress',1499)">Add To Cart</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=600">
<div class="card-content">
<h3>Nike Shoes</h3>
<p class="price">₹3,999</p>
<button onclick="addToCart('Nike Shoes',3999)">Add To Cart</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1580910051074-3eb694886505?w=600">
<div class="card-content">
<h3>Headphones</h3>
<p class="price">₹2,499</p>
<button onclick="addToCart('Headphones',2499)">Add To Cart</button>
</div>
</div>

</section>

<div class="cart-section">
    <h2>Shopping Cart</h2>
    <div id="cartItems"></div>
    <div class="total" id="total">Total: ₹0</div>
</div>

<footer>
    © 2026 ShopKart | Web Development Project
</footer>

<script>
let cart = [];
let total = 0;

function addToCart(name, price){

    cart.push({name, price});

    document.getElementById("count").innerText = cart.length;

    let item = document.createElement("div");
    item.className = "cart-item";
    item.innerHTML = `${name} - ₹${price}`;

    document.getElementById("cartItems").appendChild(item);

    total += price;

    document.getElementById("total").innerHTML =
    "Total: ₹" + total.toLocaleString();
}

function searchProducts(){

    let input =
    document.getElementById("search")
    .value
    .toLowerCase();

    let cards =
    document.querySelectorAll(".card");

    cards.forEach(card => {

        let title =
        card.querySelector("h3")
        .innerText
        .toLowerCase();

        if(title.includes(input)){
            card.style.display="block";
        }
        else{
            card.style.display="none";
        }
    });
}
</script>

</body>
</html>