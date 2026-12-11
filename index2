
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>QuickQuote PH</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#f1f5f9;color:#172554}
header{background:#123c78;color:white;padding:30px 20px;text-align:center}
main{max-width:520px;margin:25px auto;padding:20px}
.card{background:white;padding:22px;border-radius:16px;box-shadow:0 5px 20px #0001}
input,select,textarea,button{width:100%;padding:14px;margin:9px 0;border:1px solid #cbd5e1;border-radius:9px;font-size:16px}
button{background:#1263d6;color:white;border:0;font-weight:bold}
#result{font-size:25px;font-weight:bold;color:#087443;padding:15px}
small{color:#64748b}
</style>
</head>
<body>
<header>
<h1>QuickQuote PH</h1>
<p>Fast and Easy Online Quotations</p>
</header>
<main>
<div class="card">
<h2>Get Your Free Estimate</h2>
<label>Your service</label>
<select id="service">
<option value="199">Website Design - ₱199 base</option>
<option value="99">Graphic Design - ₱99 base</option>
<option value="149">Data Entry - ₱149 base</option>
<option value="299">Other Digital Services - ₱299 base</option>
</select>
<label>Number of units / hours</label>
<input id="quantity" type="number" min="1" value="1">
<button onclick="calculate()">Calculate Estimate</button>
<div id="result">₱199</div>
<small>This is an estimated price, subject to confirmation.</small>
<hr>
<h2>Request a Quote</h2>
<form id="order">
<input id="name" placeholder="Your full name" required>
<input id="phone" placeholder="Your mobile number" required>
<input id="email" type="email" placeholder="Your email (optional)">
<textarea id="details" placeholder="Describe what you need"></textarea>
<button type="submit">Submit Request</button>
</form>
<p id="message"></p>
</div>
</main>
<script>
let total=199;
function calculate(){
let base=Number(document.getElementById('service').value);
let qty=Math.max(1,Number(document.getElementById('quantity').value)||1);
total=base*qty;
document.getElementById('result').textContent=
'₱'+total.toLocaleString('en-PH');
}
document.getElementById('order').addEventListener('submit',function(e){
e.preventDefault();
let order={
name:document.getElementById('name').value,
phone:document.getElementById('phone').value,
email:document.getElementById('email').value,
details:document.getElementById('details').value,
estimate:total,
date:new Date().toLocaleString()
};
let orders=JSON.parse(localStorage.getItem('quickquote_orders')||'[]');
orders.push(order);
localStorage.setItem('quickquote_orders',JSON.stringify(orders));
document.getElementById('message').textContent=
'Request saved on this device! We will contact you after you share your request.';
this.reset();
});
</script>
</body>
</html>
