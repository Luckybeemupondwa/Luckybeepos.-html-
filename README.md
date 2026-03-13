<!DOCTYPE html><html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Lucky Bee POS 6.2</title><style>

body{
font-family:Arial;
margin:0;
background:#eef2f7;
}

header{
background:#111827;
color:white;
text-align:center;
padding:18px;
font-size:24px;
font-weight:bold;
}

.container{
max-width:900px;
margin:auto;
padding:15px;
}

.card{
background:white;
padding:20px;
border-radius:12px;
margin-bottom:20px;
box-shadow:0 4px 12px rgba(0,0,0,0.1);
}

h3{margin-top:0}

input{
width:100%;
padding:12px;
margin:8px 0;
border-radius:6px;
border:1px solid #ccc;
}

button{
padding:12px;
border:none;
border-radius:8px;
font-weight:bold;
cursor:pointer;
margin:5px;
color:white;
}

.loginBtn{background:#2563eb;width:100%}
.invBtn{background:#2563eb}
.sellBtn{background:#16a34a}
.salesBtn{background:#f59e0b}
.logoutBtn{background:#dc2626}
.backBtn{background:#6b7280}

.dashboard{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
gap:10px;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
gap:10px;
}

.productBtn{
background:#2563eb;
padding:16px;
border-radius:10px;
}

.cartItem{
display:flex;
justify-content:space-between;
border-bottom:1px solid #ddd;
padding:8px;
}

.checkoutBtn{
background:#16a34a;
width:100%;
font-size:18px;
}

.lowStock{
color:red;
font-weight:bold;
}

#dashboard,#inventoryPage,#posPage,#salesPage{
display:none;
}

</style></head><body><header>🐝 Lucky Bee POS 6.2</header><div class="container"><div id="loginPage" class="card"><h3>Login</h3><input id="username" placeholder="Username">
<input id="password" type="password" placeholder="Password"><button class="loginBtn" onclick="login()">Login</button>

<p>
Admin: admin / 1234<br>
Cashier: cashier / 1111
</p></div><div id="dashboard" class="card"><h3>Sales Dashboard</h3><p>Total Products: <span id="totalProducts">0</span></p>
<p>Total Sales: <span id="totalSales">0</span></p><div class="dashboard">
<button class="invBtn" onclick="showInventory()">Inventory</button>
<button class="sellBtn" onclick="showPOS()">Start Selling</button>
<button class="salesBtn" onclick="showSales()">Sales</button>
<button class="logoutBtn" onclick="logout()">Logout</button>
</div></div><div id="inventoryPage" class="card"><button class="backBtn" onclick="showDashboard()">Back</button>

<h3>Add Product</h3><input id="pname" placeholder="Product name">
<input id="pprice" placeholder="Price">
<input id="pqty" placeholder="Quantity"><button class="invBtn" onclick="addProduct()">Add Product</button>

<h3>Inventory</h3><div id="inventoryList"></div></div><div id="posPage" class="card"><button class="backBtn" onclick="showDashboard()">Back</button>

<h3>Search Product</h3>
<input id="searchProduct" placeholder="Search product..." onkeyup="searchProduct()"><h3>Products</h3><div id="productButtons" class="products"></div><h3>Cart</h3><div id="cartList"></div><h3>Total: K <span id="totalValue">0</span></h3><button class="checkoutBtn" onclick="checkout()">CHECKOUT</button>
<button class="salesBtn" onclick="printReceipt()">PRINT RECEIPT</button>

</div><div id="salesPage" class="card"><button class="backBtn" onclick="showDashboard()">Back</button>

<h3>Sales History</h3><div id="salesList"></div></div></div><script>

const users={
admin:"1234",
cashier:"1111"
}

let inventory=JSON.parse(localStorage.getItem("inventory"))||[]
let sales=JSON.parse(localStorage.getItem("sales"))||[]
let cart=[]

function saveData(){
localStorage.setItem("inventory",JSON.stringify(inventory))
localStorage.setItem("sales",JSON.stringify(sales))
}

function login(){

let u=document.getElementById("username").value.trim()
let p=document.getElementById("password").value.trim()

if(users[u]===p){

document.getElementById("loginPage").style.display="none"
document.getElementById("dashboard").style.display="block"

updateDashboard()
loadInventory()
loadProducts()
loadSales()

}else{

alert("Wrong login")

}

}

function logout(){
location.reload()
}

function hideAll(){

inventoryPage.style.display="none"
posPage.style.display="none"
salesPage.style.display="none"
dashboard.style.display="none"

}

function showDashboard(){
hideAll()
dashboard.style.display="block"
updateDashboard()
}

function showInventory(){
hideAll()
inventoryPage.style.display="block"
}

function showPOS(){
hideAll()
posPage.style.display="block"
}

function showSales(){
hideAll()
salesPage.style.display="block"
}

function updateDashboard(){
totalProducts.innerText=inventory.length
totalSales.innerText=sales.length
}

function addProduct(){

let name=pname.value
let price=parseFloat(pprice.value)
let qty=parseInt(pqty.value)

inventory.push({name,price,qty})

saveData()

loadInventory()
loadProducts()
updateDashboard()

}

function loadInventory(){

inventoryList.innerHTML=""

inventory.forEach((p,i)=>{

let low=p.qty<=5?"<span class='lowStock'>LOW STOCK</span>":""

inventoryList.innerHTML+=
p.name+" | K"+p.price+" | stock:"+p.qty+" "+low+
" <button onclick='deleteProduct("+i+")'>Delete</button><br>"

})

}

function deleteProduct(i){

inventory.splice(i,1)

saveData()

loadInventory()
loadProducts()
updateDashboard()

}

function loadProducts(){

productButtons.innerHTML=""

inventory.forEach((p,i)=>{

if(p.qty>0){

let btn=document.createElement("button")

btn.className="productBtn"
btn.innerText=p.name+" K"+p.price

btn.onclick=function(){addToCart(i)}

productButtons.appendChild(btn)

}

})

}

function searchProduct(){

let q=searchProduct.value.toLowerCase()

productButtons.innerHTML=""

inventory.forEach((p,i)=>{

if(p.name.toLowerCase().includes(q) && p.qty>0){

let btn=document.createElement("button")

btn.className="productBtn"
btn.innerText=p.name+" K"+p.price

btn.onclick=function(){addToCart(i)}

productButtons.appendChild(btn)

}

})

}

function addToCart(i){

let item=inventory[i]

let found=cart.find(c=>c.index===i)

if(found){
found.qty++
}else{
cart.push({index:i,name:item.name,price:item.price,qty:1})
}

renderCart()

}

function renderCart(){

cartList.innerHTML=""

let total=0

cart.forEach((c,i)=>{

let subtotal=c.price*c.qty
total+=subtotal

cartList.innerHTML+=
"<div class='cartItem'>"+
c.name+" x"+c.qty+" K"+subtotal+
" <button onclick='removeItem("+i+")'>X</button>"+
"</div>"

})

totalValue.innerText=total

}

function removeItem(i){

cart.splice(i,1)
renderCart()

}

function checkout(){

if(cart.length===0){
alert("Cart empty")
return
}

let total=0

cart.forEach(item=>{

inventory[item.index].qty-=item.qty
total+=item.price*item.qty

})

sales.push("Sale K"+total)

cart=[]

saveData()

renderCart()
loadProducts()
loadSales()
updateDashboard()

alert("Sale completed")

}

function loadSales(){

salesList.innerHTML=""

sales.forEach(s=>{
salesList.innerHTML+=s+"<br>"
})

}

function printReceipt(){

let w=window.open("","Receipt","width=300,height=600")

w.document.write("<h2>Lucky Bee Shop</h2>")
w.document.write("<hr>")

cart.forEach(c=>{
w.document.write("<p>"+c.name+" x"+c.qty+" = K"+(c.price*c.qty)+"</p>")
})

w.document.write("<hr>")
w.document.write("<h3>Total: K"+totalValue.innerText+"</h3>")
w.document.write("<p>Thank you for shopping!</p>")

w.print()

}

</script></body>
</html>
