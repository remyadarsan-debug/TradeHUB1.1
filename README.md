<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TraderHUB</title>
<style>
body {margin:0; font-family: Arial, sans-serif; background:#121212; color:#fff;}
header {background:#1f1f1f; padding:20px; display:flex; justify-content:space-between; align-items:center; border-bottom:2px solid #ff4d4d;}
header h1 {color:#ff4d4d;}
nav a {margin:0 15px; font-weight:bold; color:#fff;}
section {padding:40px 20px;}
h2 {color:#ff4d4d;}
.trade-list {display:grid; grid-template-columns:repeat(auto-fit, minmax(250px,1fr)); gap:20px;}
.card {background:#1f1f1f; padding:20px; border-radius:12px; box-shadow:0 0 15px rgba(255,77,77,0.3);}
.card img {width:100%; border-radius:12px;}
.card:hover {transform:scale(1.05); transition:0.2s;}
.card h3 {margin-top:0; color:#ff9999;}
.card p {margin:5px 0;}
input, select {padding:8px; margin:5px; border-radius:6px; border:none; width:200px;}
button {padding:8px 12px; border:none; border-radius:6px; background:#ff4d4d; color:#fff; cursor:pointer;}
button:hover {background:#ff1a1a;}
footer {text-align:center; padding:20px; background:#1f1f1f; border-top:2px solid #ff4d4d;}
</style>
</head>
<body>

<header>
<h1>TraderHUB</h1>
<nav><a href="#trade">Trades</a><a href="#contact">Contact</a></nav>
</header>

<section id="home">
<h2>Welcome to TraderHUB</h2>
<p>Add your collectibles for trade and see what others are offering!</p>
</section>

<section id="trade">
<h2>Looking for Trades</h2>
<div class="trade-list" id="tradeList"></div>

<h3>Add Your Trade</h3>
<input type="text" id="itemName" placeholder="Item Name">
<input type="text" id="itemValue" placeholder="Value (AED)">
<input type="text" id="itemImage" placeholder="Image URL">
<input type="text" id="itemColor" placeholder="Color">
<input type="text" id="itemCondition" placeholder="Condition">
<input type="text" id="itemContact" placeholder="Contact Info">
<button onclick="addTrade()">Add Trade</button>
</section>

<section id="contact">
<h2>Contact</h2>
<p>Email: traderhub@example.com</p>
</section>

<footer>
<p>© 2025 TraderHUB. All Rights Reserved.</p>
</footer>

<script>
const tradeList = document.getElementById('tradeList');

// Load trades from Local Storage
window.onload = () => {
  const trades = JSON.parse(localStorage.getItem('trades')) || [];
  trades.forEach(trade => addTradeCard(trade));
};

// Add trade
function addTrade() {
  const trade = {
    item: document.getElementById('itemName').value,
    value: document.getElementById('itemValue').value,
    image: document.getElementById('itemImage').value,
    color: document.getElementById('itemColor').value,
    condition: document.getElementById('itemCondition').value,
    contact: document.getElementById('itemContact').value
  };

  if(trade.item && trade.value && trade.image && trade.color && trade.condition && trade.contact){
    addTradeCard(trade);

    const trades = JSON.parse(localStorage.getItem('trades')) || [];
    trades.push(trade);
    localStorage.setItem('trades', JSON.stringify(trades));

    // Clear inputs
    document.getElementById('itemName').value='';
    document.getElementById('itemValue').value='';
    document.getElementById('itemImage').value='';
    document.getElementById('itemColor').value='';
    document.getElementById('itemCondition').value='';
    document.getElementById('itemContact').value='';
  } else {
    alert('Please fill all fields!');
  }
}

// Create trade card
function addTradeCard(trade){
  const card = document.createElement('div');
  card.className = 'card';
  card.innerHTML = `
    <img src="${trade.image}" alt="${trade.item}">
    <h3>${trade.item}</h3>
    <p>Value: AED ${trade.value}</p>
    <p>Color: ${trade.color}</p>
    <p>Condition: ${trade.condition}</p>
    <p>Contact: ${trade.contact}</p>`;
  tradeList.appendChild(card);
}
</script>

</body>
</html>
