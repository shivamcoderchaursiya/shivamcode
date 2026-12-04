<!DOCTYPE html>
<html lang="hi" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Maa Shitla | Medical Store</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="top">
  <div class="bar">
    <div class="brand"><div class="lg"><span data-i="plus"></span></div><div>Maa Shitla Medical<small>Pharmacy • Wellness • Care</small></div></div>
    <div class="hb2">
      <button class="ib" id="thb" onclick="tgTheme()" aria-label="Theme"></button>
      <button class="ib" onclick="go('wish')" aria-label="Wishlist"><span data-i="heart"></span><b id="wc">0</b></button>
      <button class="ib" onclick="go('cart')" aria-label="Cart"><span data-i="cart"></span><b id="cc">0</b></button>
    </div>
  </div>
  <div class="search" id="sbar"><span data-i="search"></span><input id="q" placeholder="दवा, salt या category खोजें" oninput="render()"></div>
</div>

<div class="wrap">

<section class="view on" id="v-home">
  <div class="banner">
    <h1>Care that comes closer to home.</h1>
    <p>Maa Shitla Medical Store में आपका स्वागत है। दवाइयाँ खोजें, तस्वीरें और विवरण देखें, और घर बैठे ऑर्डर करें।</p>
    <span class="pill">Medicines <b id="st1">50+</b></span><span class="pill">₹499+ पर डिलीवरी फ्री</span>
  </div>
  <div id="recent" style="display:none"><div class="sh"><h2>हाल ही में देखे</h2></div><div class="rvl" id="rvl"></div></div>
  <div class="chips" id="chips"></div>
  <div class="sh"><h2>दवाइयों का कलेक्शन</h2><select id="sort" onchange="render()"><option value="">क्रम: सामान्य</option><option value="pl">कीमत: कम से ज़्यादा</option><option value="ph">कीमत: ज़्यादा से कम</option><option value="az">नाम: A–Z</option></select></div>
  <p class="mu" style="margin:-4px 0 10px"><span id="cnt">50</span> items</p>
  <div class="grid" id="grid"></div>
  <div class="warn"><b>मेडिकल सुरक्षा:</b> दवाओं की कीमत, stock और पैक की तस्वीरें सूचक हैं; वास्तविक उत्पाद/बैच/expiry की पुष्टि करें। Rx वाली दवाएँ केवल वैध prescription पर और लागू नियमों के अनुसार ही दी जाती हैं।</div>
</section>

<section class="view" id="v-wish">
  <div class="sh"><h2>पसंदीदा</h2><span>आपकी सेव की हुई दवाइयाँ</span></div>
  <div class="grid" id="wgrid"></div>
</section>

<section class="view" id="v-cart">
  <div class="sh"><h2>आपका कार्ट</h2></div>
  <div class="card" id="cartList"></div>
  <div class="card">
    <div class="chips" style="margin-bottom:8px"><button class="chip" onclick="applyCp('SHITLA10')">SHITLA10 · 10% छूट</button><button class="chip" onclick="applyCp('FIRST50')">FIRST50 · ₹50 (₹299+)</button><button class="chip" onclick="applyCp('FREEDEL')">FREEDEL · फ्री डिलीवरी</button></div>
    <div style="display:flex;gap:8px"><input id="coupon" placeholder="कूपन कोड"><button class="btn s" onclick="applyCp()">Apply</button></div>
    <div class="row" style="margin-top:6px"><span>Subtotal</span><b id="sub">₹0</b></div>
    <div class="row"><span>कूपन छूट</span><b id="dis" style="color:var(--p)">₹0</b></div>
    <div class="row"><span>डिलीवरी</span><b id="del">₹0</b></div>
    <div class="row"><b>Total</b><b id="tot" style="font-size:18px">₹0</b></div>
    <p class="mu" id="fd" style="margin-top:4px"></p>
  </div>
  <button class="btn" onclick="go('checkout')">चेकआउट करें</button>
  <button class="btn o" onclick="go('home')">खरीदारी जारी रखें</button>
</section>

<section class="view" id="v-checkout">
  <div class="sh"><h2>चेकआउट</h2></div>
  <div class="card"><b>प्राप्त करने का तरीका</b><div class="seg" style="margin-top:8px"><button id="dtH" onclick="setDt('home')">होम डिलीवरी</button><button id="dtP" onclick="setDt('pickup')">स्टोर पिकअप</button></div></div>
  <div class="card"><b>आपकी जानकारी</b>
    <div class="two" style="margin-top:8px"><input id="coN" class="f" placeholder="नाम"><input id="coP" class="f" type="tel" inputmode="numeric" maxlength="10" placeholder="मोबाइल नंबर (10 अंक)"><div id="addrbox" class="f"><textarea id="coA" placeholder="पूरा पता"></textarea></div></div></div>
  <div class="card" id="rxbox"><b>Prescription</b><p class="mu" style="margin:4px 0 8px">कार्ट में Rx वाली दवा है। Prescription की फोटो या PDF चुनें।</p><input id="rxf" type="file" accept="image/*,.pdf"></div>
  <div class="card"><b>भुगतान का तरीका</b><div class="seg" style="margin-top:8px"><button id="pmU" onclick="setPm('upi')">UPI / QR</button><button id="pmC" onclick="setPm('cod')">डिलीवरी/पिकअप पर</button></div></div>
  <div class="card">
    <div class="row"><span>Subtotal</span><b id="s1">₹0</b></div><div class="row"><span>कूपन छूट</span><b id="s2">₹0</b></div>
    <div class="row"><span>डिलीवरी</span><b id="s3">₹0</b></div><div class="row"><b>Total</b><b id="s4" style="font-size:18px">₹0</b></div></div>
  <button class="btn" onclick="place()">ऑर्डर कन्फ़र्म करें</button>
  <button class="btn o" onclick="go('cart')">वापस</button>
</section>

<section class="view" id="v-orders">
  <div class="sh"><h2>मेरे ऑर्डर</h2><span>इस डिवाइस के ऑर्डर</span></div>
  <div id="orderList"></div>
</section>

<section class="view" id="v-profile">
  <div class="sh"><h2>प्रोफाइल</h2></div>
  <div class="card" style="text-align:center">
    <div class="avatar"><span data-i="user"></span></div><b id="pname">Guest User</b>
    <p class="mu" id="pdesc" style="margin:4px 0 10px">आप बिना लॉगिन के ऐप इस्तेमाल कर सकते हैं।</p>
    <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap">
      <button class="btn s" onclick="login('user')">User Panel Login</button><button class="btn s" onclick="login('admin')">Admin Panel Login</button><button class="btn s o" onclick="logout()">Logout</button>
    </div>
  </div>
  <div class="card"><b>Appearance</b><div class="seg" style="margin-top:8px"><button class="tg" data-m="light" onclick="setTheme('light')">Light</button><button class="tg" data-m="dark" onclick="setTheme('dark')">Dark</button><button class="tg" data-m="auto" onclick="setTheme('auto')">Auto</button></div></div>
  <div class="card" id="userBox" style="display:none"><b>User Dashboard</b><p class="mu" style="margin:4px 0 8px">आपकी सेव की हुई जानकारी</p>
    <div class="two"><input id="uN" class="f" placeholder="नाम"><input id="uP" class="f" type="tel" maxlength="10" placeholder="मोबाइल नंबर"><textarea id="uA" class="f" placeholder="पता"></textarea></div>
    <div class="acts"><button class="btn s" onclick="saveProf()">सेव करें</button><button class="btn s o" onclick="go('orders')">मेरे ऑर्डर देखें</button></div></div>
  <div id="adminBox" style="display:none">
    <div class="card"><b>Admin Dashboard</b>
      <div class="row"><span>Catalog items</span><b id="a1">0</b></div><div class="row"><span>कुल ऑर्डर</span><b id="a2">0</b></div>
      <div class="row"><span>कुल बिक्री</span><b id="a3">₹0</b></div><div class="row"><span>पेंडिंग ऑर्डर</span><b id="a4">0</b></div>
      <div class="row"><span>कम stock (25 से कम)</span><b id="a5">0</b></div></div>
    <div class="card"><b>Catalog Manager</b>
      <div class="two" style="margin:10px 0">
        <input id="an" class="f" placeholder="दवा का नाम"><input id="ac" placeholder="Category"><input id="as" placeholder="Salt / विवरण">
        <input id="ap" type="number" placeholder="कीमत ₹"><input id="am" type="number" placeholder="MRP ₹"><input id="ast" type="number" placeholder="Stock"><input id="ae" type="month">
        <select id="ar" class="f"><option value="0">बिना prescription</option><option value="1">Rx (prescription ज़रूरी)</option></select>
        <input id="ai" class="f" type="file" accept="image/*"></div>
      <button class="btn" onclick="addP()">दवा जोड़ें</button>
      <div class="scr" style="margin-top:12px" id="aList"></div></div>
    <div class="card"><b>सभी ऑर्डर</b><div id="aOrders" style="margin-top:8px"></div></div>
  </div>
  <p class="mu">Admin login: username admin, password shitla123 (कोड में ADMIN_PASS बदलकर अपना पासवर्ड रखें)। वास्तविक सुरक्षित app के लिए server-side authentication/database आवश्यक है।</p>
  <p class="mu" style="text-align:center;margin-top:14px">MAA SHITLA MEDICAL STORE • VERSION 3<br>Single-file HTML • Local device data</p>
</section>

<section class="view" id="v-payment">
  <div class="sh"><h2>Payment</h2><span>QR स्कैन करके भुगतान करें</span></div>
  <div class="card qr"><div id="payInfo" style="text-align:left;margin-bottom:12px"></div>
    <img id="qrImg" alt="Payment QR Code" onerror="this.style.display='none';document.getElementById('qrMiss').style.display='block'">
    <p id="qrMiss" class="mu" style="display:none">QR image लोड नहीं हो पाई।</p>
    <p class="mu" style="margin-top:10px">किसी भी UPI ऐप से स्कैन करके भुगतान करें।</p></div>
</section>

</div>

<div class="cbar" id="cbar"><span><b id="cbn">0 items</b> · <span id="cbt">₹0</span></span><button onclick="go('cart')">कार्ट देखें</button></div>
<div class="modal" id="md" onclick="if(event.target===this)closeM()"><div class="sheet"><button class="x" onclick="closeM()" aria-label="Close"><span data-i="x"></span></button><div id="mdBody"></div></div></div>
<div class="toast" id="toast"></div>
<div id="bill"></div>

<nav>
  <button class="on" data-v="home" onclick="go('home')"><span data-i="home"></span>होम</button>
  <button data-v="cart" onclick="go('cart')"><span data-i="cart"></span>कार्ट</button>
  <button data-v="orders" onclick="go('orders')"><span data-i="orders"></span>ऑर्डर</button>
  <button data-v="profile" onclick="go('profile')"><span data-i="user"></span>प्रोफाइल</button>
  <button data-v="payment" onclick="go('payment')"><span data-i="card"></span>Payment</button>
</nav>

<script src="script.js"></script>
</body>
</html>
:root{--p:#0b8a6a;--pd:#066b52;--pl:#e6f5f0;--bg:#f5f6f8;--c:#fff;--t:#1d2b27;--m:#6b7a75;--b:#e3e8e6;--r:#d6453d;--o:#f59e0b;--on:#fff;--g1:#0b8a6a;--g2:#17b38a;color-scheme:light}
[data-theme=dark]{--p:#2cc59a;--pd:#7fe3c4;--pl:#14332b;--bg:#0e1614;--c:#17211e;--t:#e8f1ee;--m:#9bb0a8;--b:#2a3834;--r:#ff7a70;--on:#05211a;--g1:#0a5a45;--g2:#0f7a5c;color-scheme:dark}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--t);padding-bottom:calc(72px + env(safe-area-inset-bottom,0px));font-size:14px;transition:background .2s,color .2s}
button{font-family:inherit;cursor:pointer;color:inherit}
.i{width:20px;height:20px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;vertical-align:middle}
.top{position:sticky;top:0;z-index:20;background:var(--c);box-shadow:0 1px 0 var(--b);padding:10px 14px}
.bar{display:flex;align-items:center;justify-content:space-between;gap:8px}
.brand{display:flex;align-items:center;gap:8px;font-weight:800;font-size:15px;color:var(--pd)}
.brand .lg{width:34px;height:34px;border-radius:10px;background:var(--p);color:var(--on);display:flex;align-items:center;justify-content:center}
.brand small{display:block;font-size:10.5px;font-weight:500;color:var(--m)}
.hb2{display:flex;gap:6px}
.ib{position:relative;border:0;background:var(--pl);color:var(--pd);width:38px;height:38px;border-radius:50%;display:inline-flex;align-items:center;justify-content:center}
.ib b{position:absolute;top:-3px;right:-3px;background:var(--r);color:#fff;font-size:10px;min-width:17px;height:17px;border-radius:9px;display:none;align-items:center;justify-content:center;padding:0 4px}
.search{display:flex;align-items:center;gap:8px;background:var(--bg);border:1px solid var(--b);border-radius:12px;padding:0 12px;margin-top:10px;color:var(--m)}
.search input{flex:1;border:0;background:none;padding:12px 0;outline:none;color:var(--t)}
.wrap{max-width:820px;margin:auto;padding:12px 14px}
.view{display:none}.view.on{display:block}
.banner{background:linear-gradient(120deg,var(--g1),var(--g2));color:#fff;border-radius:16px;padding:18px;margin-bottom:14px}
.banner h1{font-size:21px;line-height:1.25;margin-bottom:6px}.banner p{font-size:13px;line-height:1.5;opacity:.95}
.pill{display:inline-block;background:rgba(255,255,255,.22);border-radius:20px;padding:4px 10px;font-size:11px;margin:10px 6px 0 0}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:6px;scrollbar-width:none}.chips::-webkit-scrollbar{display:none}
.chip{flex:0 0 auto;border:1px solid var(--b);background:var(--c);border-radius:20px;padding:8px 14px;font-size:13px}
.chip.on{background:var(--p);border-color:var(--p);color:var(--on)}
.sh{display:flex;justify-content:space-between;align-items:center;gap:8px;margin:12px 0 10px}.sh h2{font-size:17px}.sh span{color:var(--m);font-size:12px}
.sh select{width:auto;padding:8px;font-size:12.5px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}@media(min-width:600px){.grid{grid-template-columns:repeat(3,1fr)}}
.pc{background:var(--c);border:1px solid var(--b);border-radius:14px;padding:10px;display:flex;flex-direction:column}
.pi{height:110px;border-radius:10px;position:relative;cursor:pointer;overflow:hidden}
.art{position:relative;overflow:hidden;width:100%;height:100%;border-radius:10px}.art svg{width:100%;height:100%;display:block}
.ph{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.tag{position:absolute;top:6px;left:6px;background:var(--o);color:#fff;font-size:10px;font-weight:700;padding:2px 6px;border-radius:6px;z-index:2}
.rx,.rxb{background:var(--r);color:#fff;font-size:10px;font-weight:700;padding:2px 6px;border-radius:6px}.rx{position:absolute;left:6px;bottom:6px;z-index:2}
.hb{position:absolute;top:6px;right:6px;z-index:2;width:28px;height:28px;border-radius:50%;border:0;background:var(--c);color:var(--m);display:flex;align-items:center;justify-content:center}
.hb.on{color:var(--r)}.hb .i{width:16px;height:16px}
.pc h3{font-size:13.5px;margin:8px 0 2px;line-height:1.3;cursor:pointer}.pc .s{font-size:11.5px;color:var(--m);min-height:28px}
.pr{display:flex;align-items:center;justify-content:space-between;margin-top:8px;gap:6px}.pr b{font-size:16px}s{font-size:12px}
.add{border:1.5px solid var(--p);color:var(--p);background:var(--c);border-radius:8px;padding:6px 14px;font-weight:700;font-size:13px}
.step{display:flex;align-items:center;background:var(--p);border-radius:8px;color:var(--on)}
.step button{border:0;background:none;color:var(--on);width:28px;height:30px;font-size:17px}.step span{min-width:18px;text-align:center;font-weight:700}
.card{background:var(--c);border:1px solid var(--b);border-radius:14px;padding:14px;margin-bottom:12px}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--b)}.row:last-child{border:0}
.mu{color:var(--m);font-size:12px}
.btn{width:100%;border:0;border-radius:12px;padding:14px;background:var(--p);color:var(--on);font-weight:700;font-size:15px;margin-top:8px}
.btn.o{background:transparent;color:var(--p);border:1.5px solid var(--p)}.btn.s{width:auto;padding:9px 14px;margin:0;font-size:13px}.btn:disabled{opacity:.5}
input,select,textarea{width:100%;padding:12px;border:1px solid var(--b);border-radius:10px;font-size:14px;background:var(--c);color:var(--t);font-family:inherit}
textarea{min-height:70px;resize:vertical}
.two{display:grid;grid-template-columns:1fr 1fr;gap:8px}.two .f{grid-column:1/-1}
.seg{display:flex;border:1px solid var(--b);border-radius:10px;overflow:hidden}.seg button{flex:1;border:0;background:none;padding:11px 6px;font-size:13px}.seg button.on{background:var(--p);color:var(--on);font-weight:700}
.warn{background:rgba(245,158,11,.12);border:1px solid rgba(245,158,11,.45);border-radius:12px;padding:12px;font-size:12px;line-height:1.55;margin-top:14px}
.empty{grid-column:1/-1;text-align:center;color:var(--m);padding:34px 10px}.big .i{width:44px;height:44px;margin-bottom:6px}
.rvl{display:flex;gap:10px;overflow-x:auto;padding-bottom:6px;scrollbar-width:none}.rv{flex:0 0 78px;font-size:11px;text-align:center;cursor:pointer}.rvi{height:70px;margin-bottom:4px}.rv span{display:block;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
.th{width:46px;height:46px;flex:0 0 46px}
.cbar{position:fixed;left:12px;right:12px;bottom:calc(70px + env(safe-area-inset-bottom,0px));z-index:25;background:var(--p);color:var(--on);border-radius:14px;padding:12px 16px;display:none;justify-content:space-between;align-items:center;max-width:796px;margin:auto;box-shadow:0 6px 18px rgba(0,0,0,.25)}
.cbar.on{display:flex}.cbar button{border:0;background:var(--c);color:var(--pd);font-weight:700;border-radius:8px;padding:8px 14px}
nav{position:fixed;bottom:0;left:0;right:0;z-index:30;background:var(--c);border-top:1px solid var(--b);display:flex;padding:6px 2px calc(6px + env(safe-area-inset-bottom,0px))}
nav button{flex:1;border:0;background:none;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:11px;color:var(--m);padding:4px 0}
nav .i{width:22px;height:22px}nav button.on{color:var(--p);font-weight:700}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:50;display:none;align-items:flex-end;justify-content:center}.modal.on{display:flex}
.sheet{background:var(--c);width:100%;max-width:560px;max-height:92vh;overflow:auto;border-radius:20px 20px 0 0;padding:16px}
.x{float:right;border:0;background:var(--bg);border-radius:50%;width:32px;height:32px;display:flex;align-items:center;justify-content:center}
.car{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;gap:8px;margin:12px 0 6px;scrollbar-width:none}.car::-webkit-scrollbar{display:none}
.sl{flex:0 0 100%;height:210px;scroll-snap-align:center}
.dots{display:flex;justify-content:center;gap:5px;margin-bottom:10px}.dots i{width:7px;height:7px;border-radius:50%;background:var(--b)}.dots i.on{background:var(--p)}
.qr{text-align:center}.qr img{width:100%;max-width:340px;border-radius:14px;border:1px solid var(--b)}
.avatar{width:64px;height:64px;border-radius:50%;background:var(--pl);color:var(--p);display:flex;align-items:center;justify-content:center;margin:0 auto 8px}.avatar .i{width:30px;height:30px}
.tl{display:flex;margin:12px 0}.tl div{flex:1;text-align:center;font-size:10.5px;color:var(--m);position:relative}
.tl i{display:block;width:14px;height:14px;border-radius:50%;background:var(--b);margin:0 auto 4px;position:relative;z-index:1}
.tl div:not(:first-child)::before{content:"";position:absolute;top:6px;left:-50%;width:100%;height:2px;background:var(--b)}
.tl div.on i,.tl div.on::before{background:var(--p)}.tl div.on{color:var(--t)}
.acts{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
.scr{max-height:300px;overflow:auto}
.toast{position:fixed;left:50%;bottom:135px;transform:translateX(-50%);background:#1d2b27;color:#fff;padding:10px 16px;border-radius:22px;font-size:13px;z-index:60;display:none;max-width:90%;text-align:center}
#bill{display:none}
@media print{body>*{display:none!important}body>#bill{display:block!important;background:#fff;color:#000;padding:24px;font-family:sans-serif}#bill table{width:100%;border-collapse:collapse;margin:12px 0}#bill td,#bill th{border-bottom:1px solid #999;padding:6px;text-align:left;font-size:13px}}
:focus-visible{outline:2px solid var(--p);outline-offset:2px}
var QR_SRC="payment-qr.png";
var ADMIN_PASS="shitla123";
var IP={home:"M3 11l9-8 9 8v10a1 1 0 0 1-1 1h-5v-7H9v7H4a1 1 0 0 1-1-1z",cart:"M3 4h2l2.4 11.2a1 1 0 0 0 1 .8h9.2a1 1 0 0 0 1-.8L21 8H6M9 20.5h.01M18 20.5h.01",orders:"M21 8l-9-5-9 5v8l9 5 9-5zM3 8l9 5 9-5M12 13v8",user:"M20 21v-1a5 5 0 0 0-5-5H9a5 5 0 0 0-5 5v1M12 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8",card:"M2 6h20v12H2zM2 10h20",heart:"M20.8 5.6a5 5 0 0 0-7.1 0L12 7.3l-1.7-1.7a5 5 0 0 0-7.1 7.1L12 21.5l8.8-8.8a5 5 0 0 0 0-7.1z",sun:"M12 17a5 5 0 1 0 0-10 5 5 0 0 0 0 10M12 1v2M12 21v2M4.2 4.2l1.4 1.4M18.4 18.4l1.4 1.4M1 12h2M21 12h2M4.2 19.8l1.4-1.4M18.4 5.6l1.4-1.4",moon:"M21 12.8A9 9 0 1 1 11.2 3a7 7 0 0 0 9.8 9.8z",search:"M11 19a8 8 0 1 0 0-16 8 8 0 0 0 0 16M21 21l-4.3-4.3",plus:"M12 5v14M5 12h14",x:"M18 6L6 18M6 6l12 12",trash:"M3 6h18M8 6V4h8v2M6 6l1 14h10l1-14",truck:"M1 4h14v12H1zM15 8h4l4 4v4h-8zM5.5 19.5h.01M18.5 19.5h.01",store:"M3 9l2-5h14l2 5M3 9v11h18V9M9 20v-6h6v6",share:"M4 12v8h16v-8M12 3v13M7 8l5-5 5 5",print:"M6 9V2h12v7M6 18H4v-7h16v7h-2M6 14h12v8H6z",upload:"M12 16V4M7 9l5-5 5 5M4 20h16",edit:"M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4z",repeat:"M17 1l4 4-4 4M3 11V9a4 4 0 0 1 4-4h14M7 23l-4-4 4-4M21 13v2a4 4 0 0 1-4 4H3"};
function I(n,f){return'<svg class="i" viewBox="0 0 24 24"'+(f?' style="fill:currentColor"':'')+'><path d="'+IP[n]+'"/></svg>'}
function icons(){document.querySelectorAll("[data-i]").forEach(function(e){e.innerHTML=I(e.dataset.i)})}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
var $=function(i){return document.getElementById(i)};
function ld(k,d){try{var v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}}
function sv(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
function toast(m){var t=$("toast");t.textContent=m;t.style.display="block";clearTimeout(t._t);t._t=setTimeout(function(){t.style.display="none"},1900)}

var B=[["Paracetamol 500mg","Fever & Pain","Paracetamol",25],["Cetirizine 10mg","Allergy","Cetirizine",30],["Azithromycin 500mg","Antibiotic","Azithromycin",120],["Amoxicillin 500mg","Antibiotic","Amoxicillin",95],["Pantoprazole 40mg","Acidity","Pantoprazole",70],["Omeprazole 20mg","Acidity","Omeprazole",55],["ORS Powder","Hydration","Oral Rehydration Salts",22],["Vitamin C 500mg","Vitamins","Ascorbic Acid",60],["Vitamin D3 60K","Vitamins","Cholecalciferol",85],["Calcium + D3","Vitamins","Calcium Carbonate",110],["Multivitamin Tablets","Vitamins","Multivitamin",140],["Iron + Folic Acid","Vitamins","Ferrous Fumarate",65],["Cough Syrup","Cold & Cough","Dextromethorphan",90],["Benadryl Syrup","Cold & Cough","Diphenhydramine",98],["Vicks Vaporub","Cold & Cough","Menthol",78],["Strepsils Lozenges","Cold & Cough","Amylmetacresol",45],["Nasal Drops","Cold & Cough","Xylometazoline",58],["Ibuprofen 400mg","Fever & Pain","Ibuprofen",35],["Diclofenac Gel","Pain Relief","Diclofenac",88],["Volini Spray","Pain Relief","Diclofenac",165],["Moov Ointment","Pain Relief","Menthol",95],["Dolo 650","Fever & Pain","Paracetamol",32],["Digene Tablets","Acidity","Antacid",30],["Eno Powder","Acidity","Sodium Bicarbonate",12],["Gelusil Syrup","Acidity","Antacid",85],["Loperamide 2mg","Stomach","Loperamide",28],["Metronidazole 400mg","Stomach","Metronidazole",40],["Dettol Antiseptic","First Aid","Chloroxylenol",110],["Betadine Ointment","First Aid","Povidone Iodine",75],["Band-Aid (10 pcs)","First Aid","Adhesive Bandage",40],["Cotton Roll 100g","First Aid","Cotton",48],["Crepe Bandage","First Aid","Elastic Bandage",65],["Digital Thermometer","Devices","Thermometer",150],["BP Monitor","Devices","Blood Pressure",1450],["Glucometer Strips","Devices","Test Strips",650],["Pulse Oximeter","Devices","SpO2",899],["Face Mask (10 pcs)","Hygiene","3-Ply Mask",50],["Hand Sanitizer 200ml","Hygiene","Alcohol",95],["Savlon Liquid","Hygiene","Antiseptic",105],["Glucose Powder","Hydration","Glucose",60],["Chyawanprash 500g","Ayurveda","Herbal",190],["Tulsi Drops","Ayurveda","Tulsi",85],["Giloy Juice","Ayurveda","Giloy",160],["Honey 250g","Ayurveda","Honey",120],["Eye Drops","Eye & Ear","Carboxymethylcellulose",70],["Ear Drops","Eye & Ear","Ciprofloxacin",65],["Antifungal Cream","Skin","Clotrimazole",72],["Moisturising Lotion","Skin","Glycerin",180],["Burn Cream","Skin","Silver Sulfadiazine",98],["Baby Gripe Water","Baby Care","Herbal",68]];
var products=ld("ms_products",null)||B.map(function(b,i){return{id:i+1,name:b[0],cat:b[1],salt:b[2],price:b[3],mrp:Math.ceil(b[3]*1.18/5)*5,stock:20+(i*7)%60,exp:"2027-"+("0"+((i%12)+1)).slice(-2),rx:b[1]==="Antibiotic"||/Metronidazole/.test(b[0]),img:""}});
var nextId=products.reduce(function(a,p){return Math.max(a,p.id)},0)+1;
var cart=ld("ms_cart",{}),wish=ld("ms_wish",[]),recent=ld("ms_recent",[]),prof=ld("ms_prof",{name:"",phone:"",addr:""}),orders=ld("ms_orders",[]),theme=ld("ms_theme","auto");
var cat="",cp="",dt="home",pm="upi",role="guest",cur="home",payId="",curM=0;
function P(id){return products.find(function(x){return x.id==id})}

/* ---------- product pack drawings ---------- */
var COL=["#0b8a6a","#2b7bb9","#8e5bb5","#d9822b","#c0392b","#16a085","#c0702b","#455a64"];
function cc(c){var h=0;for(var i=0;i<c.length;i++)h+=c.charCodeAt(i);return COL[h%COL.length]}
function ty(p){var n=p.name.toLowerCase();
 if(/syrup|juice|liquid|gripe|lotion/.test(n))return"syrup";if(/gel|cream|ointment|vaporub/.test(n))return"tube";
 if(/drops|spray/.test(n))return"drops";if(/powder|\bors\b|\beno\b/.test(n))return"sachet";
 if(/thermo|monitor|oximeter|glucometer/.test(n))return"device";if(/honey|chyawanprash/.test(n))return"jar";
 if(/mask|bandage|band-aid|cotton|sanitizer|dettol|lozenge/.test(n))return"box";if(p.cat==="Vitamins")return"bottle";return"strip"}
function G(p){var c=cc(p.cat),d="rgba(0,0,0,.2)",t=ty(p);
 var lab=function(x,y,w,h){return'<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="3" fill="#fff"/><path d="M60 '+(y+4)+'v8M56 '+(y+8)+'h8" stroke="'+c+'" stroke-width="2.4" stroke-linecap="round"/><text x="60" y="'+(y+h-5)+'" text-anchor="middle" font-size="6.5" font-weight="700" fill="#1d2b27" font-family="sans-serif">'+esc(p.name.split(" ")[0].slice(0,11))+'</text>'};
 var R=function(x,y,w,h,f,r){return'<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="'+(r||0)+'" fill="'+f+'"/>'};
 if(t==="syrup")return R(50,8,20,10,"#333",2)+R(53,18,14,10,d)+R(36,28,48,82,c,10)+lab(40,52,40,40)+R(41,32,4,70,"#fff",2).replace('fill="#fff"','fill="#fff" opacity=".25"');
 if(t==="tube")return'<path d="M38 18h44l-4 76H42z" fill="'+c+'"/>'+R(42,94,36,14,"#eee",3)+R(38,16,44,6,d)+lab(44,40,32,38);
 if(t==="drops")return R(52,6,16,22,"#333",4)+R(44,28,32,12,"#eee",3)+R(40,40,40,68,c,8)+lab(43,60,34,36);
 if(t==="sachet")return R(34,18,52,88,c,3)+'<path d="M34 28h52" stroke="rgba(255,255,255,.6)" stroke-dasharray="3 3"/>'+lab(40,46,40,40);
 if(t==="device")return R(26,26,68,70,"#2d3a37",12)+R(34,34,52,26,c,4)+'<text x="60" y="53" text-anchor="middle" font-size="13" fill="#fff" font-weight="700" font-family="sans-serif">98</text><circle cx="60" cy="78" r="9" fill="#44524f"/><circle cx="60" cy="78" r="4" fill="'+c+'"/>';
 if(t==="jar")return R(30,22,60,16,"#5a3b1e",4)+R(32,38,56,68,c,10)+lab(36,56,48,42);
 if(t==="box")return R(24,30,72,66,c,6)+R(24,30,72,14,d,6)+lab(32,52,56,38);
 if(t==="bottle")return R(40,12,40,16,"#fff",3)+R(36,28,48,76,c,8)+lab(40,48,40,44);
 return R(44,8,44,34,"#dfe6e4",4)+'<circle cx="54" cy="20" r="5" fill="#fff"/><circle cx="68" cy="20" r="5" fill="#fff"/><circle cx="82" cy="20" r="5" fill="#fff"/><circle cx="54" cy="32" r="5" fill="#fff"/><circle cx="68" cy="32" r="5" fill="#fff"/>'+R(28,34,64,68,c,5)+lab(34,50,52,40)}
function artBox(p,v){v=v||0;var c=cc(p.cat),g=G(p),w=[
 '<svg viewBox="0 0 120 120">'+g+'</svg>',
 '<svg viewBox="0 0 120 120"><g transform="rotate(-14 60 60)">'+g+'</g></svg>',
 '<svg viewBox="0 0 120 120"><g transform="translate(-4 14) scale(.62)">'+g+'</g><g transform="translate(34 -2) scale(.9)">'+g+'</g></svg>',
 '<svg viewBox="26 30 68 68">'+g+'</svg>',
 '<svg viewBox="0 0 120 120"><g transform="translate(14 -6) scale(.78)">'+g+'</g><text x="60" y="113" text-anchor="middle" font-size="7.5" fill="'+c+'" font-weight="700" font-family="sans-serif">'+esc(p.salt.slice(0,28))+'</text></svg>'][v];
 var z=["1","1.2","1.4","1.2","1.7"][v];
 return'<div class="art" style="background:'+c+'22">'+w+'<img class="ph" src="'+(p.img||"images/"+p.id+".jpg")+'" style="transform:scale('+z+')" onerror="this.remove()" alt=""></div>'}

/* ---------- theme ---------- */
function applyTheme(){var m=theme||"auto",d=m==="dark"||(m==="auto"&&window.matchMedia&&matchMedia("(prefers-color-scheme: dark)").matches);
 document.documentElement.dataset.theme=d?"dark":"light";$("thb").innerHTML=I(d?"sun":"moon");
 document.querySelectorAll(".tg").forEach(function(b){b.classList.toggle("on",b.dataset.m===m)})}
function setTheme(m){theme=m;sv("ms_theme",m);applyTheme()}
function tgTheme(){setTheme(document.documentElement.dataset.theme==="dark"?"light":"dark")}

/* ---------- navigation ---------- */
function go(v){
 if(v==="checkout"&&!calc().n){toast("कार्ट खाली है");return}
 cur=v;document.querySelectorAll(".view").forEach(function(s){s.classList.remove("on")});$("v-"+v).classList.add("on");
 document.querySelectorAll("nav button").forEach(function(b){b.classList.toggle("on",b.dataset.v===(v==="checkout"?"cart":v))});
 $("sbar").style.display=v==="home"?"flex":"none";
 if(v==="cart")renderCart();if(v==="checkout")openCo();if(v==="orders")renderOrders();if(v==="profile")renderProfile();if(v==="wish")renderWish();if(v==="payment")renderPay();
 upd();window.scrollTo(0,0)}
function empty(i,t){return'<div class="empty"><span class="big">'+I(i)+'</span><br>'+t+'</div>'}

/* ---------- catalog ---------- */
function mkChips(){var s=[];products.forEach(function(p){if(s.indexOf(p.cat)<0)s.push(p.cat)});
 $("chips").innerHTML=["सभी"].concat(s).map(function(c,i){var v=i?c:"";return'<button class="chip'+(cat===v?" on":"")+'" data-c="'+esc(v)+'" onclick="setCat(this.dataset.c)">'+esc(c)+'</button>'}).join("")}
function setCat(c){cat=c;mkChips();render()}
function disc(p){return p.mrp>p.price?Math.round((1-p.price/p.mrp)*100):0}
function ctl(p){var n=cart[p.id]||0;if(p.stock<=0)return'<span class="mu">स्टॉक खत्म</span>';
 return n?'<div class="step"><button onclick="chg('+p.id+',-1)">−</button><span>'+n+'</span><button onclick="chg('+p.id+',1)">+</button></div>':'<button class="add" onclick="chg('+p.id+',1)">ADD</button>'}
function card(p){var d=disc(p),w=wish.indexOf(p.id)>-1;
 return'<div class="pc"><div class="pi" onclick="openM('+p.id+')">'+artBox(p)+(d?'<span class="tag">'+d+'% OFF</span>':'')+(p.rx?'<span class="rx">Rx</span>':'')+'<button class="hb'+(w?" on":"")+'" onclick="event.stopPropagation();tw('+p.id+')" aria-label="Wishlist">'+I("heart",w)+'</button></div><h3 onclick="openM('+p.id+')">'+esc(p.name)+'</h3><div class="s">'+esc(p.salt)+'</div><div class="pr"><div><b>₹'+p.price+'</b>'+(p.mrp>p.price?' <s class="mu">₹'+p.mrp+'</s>':'')+'</div>'+ctl(p)+'</div></div>'}
function render(){
 var q=$("q").value.toLowerCase(),s=$("sort").value;
 var l=products.filter(function(p){return(!cat||p.cat===cat)&&(p.name+" "+p.salt+" "+p.cat).toLowerCase().indexOf(q)>-1});
 if(s==="pl")l.sort(function(a,b){return a.price-b.price});if(s==="ph")l.sort(function(a,b){return b.price-a.price});if(s==="az")l.sort(function(a,b){return a.name.localeCompare(b.name)});
 $("cnt").textContent=l.length;$("st1").textContent=products.length+"+";
 $("grid").innerHTML=l.map(card).join("")||empty("search","कोई दवा नहीं मिली");renderRecent()}
function renderRecent(){var l=recent.map(P).filter(Boolean);$("recent").style.display=l.length?"block":"none";
 $("rvl").innerHTML=l.map(function(p){return'<div class="rv" onclick="openM('+p.id+')"><div class="rvi">'+artBox(p)+'</div><span>'+esc(p.name)+'</span></div>'}).join("")}
function renderWish(){var l=wish.map(P).filter(Boolean);$("wgrid").innerHTML=l.map(card).join("")||empty("heart","पसंदीदा सूची खाली है। दवा पर दिल का निशान दबाएँ।")}
function tw(id){var i=wish.indexOf(id);if(i>-1)wish.splice(i,1);else wish.push(id);sv("ms_wish",wish);upd();render();if(cur==="wish")renderWish();if($("md").classList.contains("on"))openM(id,1)}
function openM(id,skip){var p=P(id);if(!p)return;curM=id;
 if(!skip){recent=[id].concat(recent.filter(function(x){return x!==id})).slice(0,8);sv("ms_recent",recent);renderRecent()}
 var n5=[0,1,2,3,4],w=wish.indexOf(id)>-1;
 $("mdBody").innerHTML='<b style="font-size:18px">'+esc(p.name)+'</b> '+(p.rx?'<span class="rxb">Rx</span>':'')+'<div class="mu">'+esc(p.cat)+' · '+esc(p.salt)+'</div><div class="car" id="car" onscroll="dot()">'+n5.map(function(i){return'<div class="sl">'+artBox(p,i)+'</div>'}).join("")+'</div><div class="dots" id="dots">'+n5.map(function(i){return'<i'+(i?'':' class="on"')+'></i>'}).join("")+'</div>'
 +'<div class="row"><span>कीमत</span><span><b>₹'+p.price+'</b>'+(p.mrp>p.price?' <s class="mu">₹'+p.mrp+'</s> <span style="color:var(--p)">'+disc(p)+'% OFF</span>':'')+'</span></div><div class="row"><span>Stock</span><b>'+p.stock+'</b></div><div class="row"><span>Expiry</span><b>'+esc(p.exp)+'</b></div>'
 +(p.rx?'<p class="mu" style="margin:8px 0">यह दवा केवल वैध prescription पर मिलती है। ऑर्डर करते समय prescription अपलोड करें।</p>':'')
 +'<div style="display:flex;gap:8px;margin-top:10px"><button class="btn o" style="width:52px;margin:0;padding:0" onclick="tw('+id+')" aria-label="Wishlist">'+I("heart",w)+'</button><button class="btn" style="margin:0" '+(p.stock<=0?"disabled":"")+' onclick="chg('+id+',1);closeM()">कार्ट में जोड़ें</button></div>';
 $("md").classList.add("on")}
function dot(){var c=$("car"),i=Math.round(c.scrollLeft/c.clientWidth);document.querySelectorAll("#dots i").forEach(function(d,k){d.classList.toggle("on",k===i)})}
function closeM(){$("md").classList.remove("on")}

/* ---------- cart ---------- */
function chg(id,d){var p=P(id),n=(cart[id]||0)+d;if(d>0&&n>p.stock){toast("इतना stock उपलब्ध नहीं");return}
 if(n<=0)delete cart[id];else cart[id]=n;sv("ms_cart",cart);upd();render();if(cur==="cart")renderCart();if(cur==="wish")renderWish();if(d>0)toast("कार्ट में जोड़ा")}
function calc(){var s=0,n=0;Object.keys(cart).forEach(function(k){var p=P(k);if(p){s+=p.price*cart[k];n+=cart[k]}});
 var d=0;if(cp==="SHITLA10")d=Math.round(s*.1);else if(cp==="FIRST50"&&s>=299)d=50;
 var f=(dt==="home"&&s>0&&s<499&&cp!=="FREEDEL")?30:0;return{s:s,n:n,d:d,f:f,t:s-d+f}}
function upd(){var m=calc();$("cc").textContent=m.n;$("cc").style.display=m.n?"flex":"none";$("wc").textContent=wish.length;$("wc").style.display=wish.length?"flex":"none";
 $("cbn").textContent=m.n+" items";$("cbt").textContent="₹"+(m.s-m.d);$("cbar").classList.toggle("on",m.n>0&&(cur==="home"||cur==="wish"))}
function renderCart(){var ks=Object.keys(cart).filter(P);
 $("cartList").innerHTML=ks.length?ks.map(function(k){var p=P(k);return'<div class="row"><div class="th">'+artBox(p)+'</div><span style="flex:1">'+esc(p.name)+'<br><span class="mu">₹'+p.price+'</span></span><div class="step"><button onclick="chg('+k+',-1)">−</button><span>'+cart[k]+'</span><button onclick="chg('+k+',1)">+</button></div></div>'}).join(""):empty("cart","कार्ट खाली है। होम से दवाइयाँ जोड़ें।");
 var m=calc();$("sub").textContent="₹"+m.s;$("dis").textContent="−₹"+m.d;$("del").textContent=m.f?"₹"+m.f:"Free";$("tot").textContent="₹"+m.t;
 $("fd").textContent=m.s&&m.s<499&&cp!=="FREEDEL"?"₹"+(499-m.s)+" और जोड़ें, डिलीवरी फ्री":(m.s?"आपकी डिलीवरी फ्री है":"")}
function applyCp(c){c=(c||$("coupon").value).trim().toUpperCase();var m=calc();
 if(c==="SHITLA10"||c==="FREEDEL"){cp=c;toast("कूपन लग गया")}else if(c==="FIRST50"){if(m.s<299){toast("यह कूपन ₹299 से ऊपर के ऑर्डर पर चलता है");return}cp=c;toast("₹50 की छूट मिली")}else{cp="";toast("कूपन गलत है")}
 $("coupon").value=cp;renderCart();if(cur==="checkout")renderCo()}

/* ---------- checkout ---------- */
function openCo(){if(!$("coN").value)$("coN").value=prof.name||"";if(!$("coP").value)$("coP").value=prof.phone||"";if(!$("coA").value)$("coA").value=prof.addr||"";renderCo()}
function setDt(x){dt=x;renderCo()}function setPm(x){pm=x;renderCo()}
function renderCo(){var m=calc(),rx=Object.keys(cart).some(function(k){var p=P(k);return p&&p.rx});
 $("rxbox").style.display=rx?"block":"none";$("addrbox").style.display=dt==="home"?"block":"none";
 $("dtH").classList.toggle("on",dt==="home");$("dtP").classList.toggle("on",dt==="pickup");$("pmU").classList.toggle("on",pm==="upi");$("pmC").classList.toggle("on",pm==="cod");
 $("s1").textContent="₹"+m.s;$("s2").textContent="−₹"+m.d;$("s3").textContent=m.f?"₹"+m.f:"Free";$("s4").textContent="₹"+m.t}
function place(){var m=calc();if(!m.n){toast("कार्ट खाली है");return}
 var nm=$("coN").value.trim(),ph=$("coP").value.trim(),ad=$("coA").value.trim();
 if(!nm||!/^\d{10}$/.test(ph)){toast("नाम और 10 अंक का मोबाइल नंबर लिखें");return}
 if(dt==="home"&&!ad){toast("डिलीवरी का पता लिखें");return}
 var rxn="",need=Object.keys(cart).some(function(k){var p=P(k);return p&&p.rx});
 if(need){var f=$("rxf").files[0];if(!f){toast("Prescription अपलोड करें");return}rxn=f.name}
 var items=Object.keys(cart).filter(P).map(function(k){var p=P(k);p.stock-=cart[k];return{id:p.id,name:p.name,qty:cart[k],price:p.price}});
 var o={id:"MS"+Date.now().toString().slice(-7),items:items,s:m.s,d:m.d,f:m.f,t:m.t,dt:dt,pm:pm,nm:nm,ph:ph,ad:dt==="home"?ad:"",rx:rxn,st:0,pay:pm==="upi"?"pending":"cod",date:new Date().toLocaleString("en-IN")};
 orders.unshift(o);prof={name:nm,phone:ph,addr:ad};sv("ms_prof",prof);cart={};cp="";$("coupon").value="";$("rxf").value="";
 sv("ms_cart",cart);sv("ms_orders",orders);sv("ms_products",products);upd();render();
 if(pm==="upi"){payId=o.id;go("payment")}else{toast("ऑर्डर हो गया");go("orders")}}

/* ---------- payment ---------- */
function PL(o){return{pending:"भुगतान बाकी",claimed:"भुगतान किया (पुष्टि बाकी)",paid:"भुगतान पूरा",cod:o.dt==="home"?"डिलीवरी पर भुगतान":"पिकअप पर भुगतान"}[o.pay]}
function renderPay(){var o=orders.find(function(x){return x.id===payId});
 $("payInfo").innerHTML=o&&o.pay==="pending"?'<div class="row"><span>ऑर्डर #'+o.id+'</span><b>₹'+o.t+'</b></div><p class="mu">नीचे का QR स्कैन करके ₹'+o.t+' का भुगतान करें, फिर यह बटन दबाएँ।</p><button class="btn" onclick="paid(\''+o.id+'\')">मैंने भुगतान कर दिया</button>':''}
function paid(id){var o=orders.find(function(x){return x.id===id});o.pay="claimed";sv("ms_orders",orders);payId="";toast("धन्यवाद! भुगतान की पुष्टि जल्द होगी");go("orders")}

/* ---------- orders ---------- */
function ST(o){return o.dt==="home"?["ऑर्डर मिला","पैक हुआ","रास्ते में","डिलीवर हुआ"]:["ऑर्डर मिला","पैक हुआ","पिकअप के लिए तैयार","पूरा हुआ"]}
function oc(o,a){return'<div class="card"><div class="row" style="padding-top:0"><b>#'+o.id+'</b><span class="mu">'+o.date+'</span></div><p class="mu" style="margin:6px 0">'+o.items.map(function(i){return esc(i.name)+" × "+i.qty}).join(", ")+'</p>'
 +'<div class="tl">'+ST(o).map(function(x,i){return'<div class="'+(i<=o.st?"on":"")+'"><i></i><span>'+x+'</span></div>'}).join("")+'</div>'
 +'<div class="row"><span>'+(o.dt==="home"?I("truck")+" होम डिलीवरी":I("store")+" स्टोर पिकअप")+'</span><b>₹'+o.t+'</b></div><div class="mu">'+PL(o)+(o.rx?" · Rx: "+esc(o.rx):"")+'</div>'
 +(a?'<div class="mu" style="margin-top:6px">'+esc(o.nm)+' · '+esc(o.ph)+(o.ad?' · '+esc(o.ad):'')+'</div>':'')
 +'<div class="acts">'+(a?(o.st<3?'<button class="btn s" onclick="nxt(\''+o.id+'\')">अगला स्टेज</button>':'')+(o.pay!=="paid"?'<button class="btn s o" onclick="mkPaid(\''+o.id+'\')">भुगतान पक्का</button>':''):'<button class="btn s o" onclick="reorder(\''+o.id+'\')">'+I("repeat")+' दोबारा मँगाएँ</button>')
 +'<button class="btn s o" onclick="bill(\''+o.id+'\')">'+I("print")+' Bill</button><button class="btn s o" onclick="wa(\''+o.id+'\')">'+I("share")+' Share</button></div></div>'}
function OD(id){return orders.find(function(x){return x.id===id})}
function renderOrders(){$("orderList").innerHTML=orders.length?orders.map(function(o){return oc(o,false)}).join(""):empty("orders","अभी कोई ऑर्डर नहीं है।")}
function nxt(id){var o=OD(id);o.st=Math.min(3,o.st+1);sv("ms_orders",orders);renderProfile()}
function mkPaid(id){OD(id).pay="paid";sv("ms_orders",orders);renderProfile()}
function reorder(id){OD(id).items.forEach(function(i){var p=P(i.id);if(p&&p.stock>0)cart[i.id]=Math.min(i.qty,p.stock)});sv("ms_cart",cart);toast("आइटम कार्ट में जोड़ दिए");go("cart")}
function bill(id){var o=OD(id);
 $("bill").innerHTML='<h2>Maa Shitla Medical Store</h2><p>Bill #'+o.id+' · '+o.date+'</p><p>'+esc(o.nm)+' · '+esc(o.ph)+(o.ad?'<br>'+esc(o.ad):'')+'</p><table><tr><th>दवा</th><th>Qty</th><th>दर</th><th>राशि</th></tr>'+o.items.map(function(i){return'<tr><td>'+esc(i.name)+'</td><td>'+i.qty+'</td><td>₹'+i.price+'</td><td>₹'+i.price*i.qty+'</td></tr>'}).join("")+'</table><p>Subtotal: ₹'+o.s+'<br>छूट: −₹'+o.d+'<br>डिलीवरी: ₹'+o.f+'<br><b>कुल: ₹'+o.t+'</b></p><p>'+PL(o)+'</p>';
 setTimeout(function(){window.print()},60)}
function wa(id){var o=OD(id),t="Maa Shitla Medical Store\nऑर्डर #"+o.id+"\n"+o.items.map(function(i){return i.name+" × "+i.qty}).join("\n")+"\nकुल: ₹"+o.t+"\n"+PL(o);
 window.open("https://wa.me/?text="+encodeURIComponent(t),"_blank")}

/* ---------- profile & admin ---------- */
function login(r){
 if(r==="admin"){var u=prompt("Admin username");if(u===null)return;var p=prompt("Password");if(u!=="admin"||p!==ADMIN_PASS){toast("गलत login");return}}
 role=r;renderProfile();toast(r==="admin"?"Admin login":"User login")}
function logout(){role="guest";renderProfile()}
function saveProf(){prof={name:$("uN").value.trim(),phone:$("uP").value.trim(),addr:$("uA").value.trim()};sv("ms_prof",prof);toast("जानकारी सेव हो गई")}
function renderProfile(){
 $("pname").textContent=role==="admin"?"Admin":role==="user"?(prof.name||"User"):"Guest User";
 $("pdesc").textContent=role==="guest"?"आप बिना लॉगिन के ऐप इस्तेमाल कर सकते हैं।":"आप logged in हैं।";
 $("userBox").style.display=role==="user"?"block":"none";$("adminBox").style.display=role==="admin"?"block":"none";
 if(role==="user"){$("uN").value=prof.name||"";$("uP").value=prof.phone||"";$("uA").value=prof.addr||""}
 if(role==="admin"){
  $("a1").textContent=products.length;$("a2").textContent=orders.length;$("a3").textContent="₹"+orders.reduce(function(a,o){return a+o.t},0);
  $("a4").textContent=orders.filter(function(o){return o.st<3}).length;$("a5").textContent=products.filter(function(p){return p.stock<25}).length;
  $("aList").innerHTML=products.map(function(p){return'<div class="row"><span style="flex:1;min-width:0">'+esc(p.name)+'<br><span class="mu">₹'+p.price+' · stock '+p.stock+'</span></span><button class="ib" onclick="editP('+p.id+')" aria-label="Edit">'+I("edit")+'</button><label class="ib" style="cursor:pointer">'+I("upload")+'<input type="file" accept="image/*" hidden onchange="setImg('+p.id+',this)"></label><button class="ib" onclick="delP('+p.id+')" aria-label="Delete">'+I("trash")+'</button></div>'}).join("");
  $("aOrders").innerHTML=orders.map(function(o){return oc(o,true)}).join("")||'<p class="mu">कोई ऑर्डर नहीं।</p>'}}
function saveP(){sv("ms_products",products);mkChips();render();renderProfile()}
function editP(id){var p=P(id),a=prompt("नई कीमत ₹",p.price);if(a===null)return;var b=prompt("नया stock",p.stock);if(b===null)return;
 if(!isNaN(+a))p.price=+a;if(!isNaN(+b))p.stock=+b;if(p.mrp<p.price)p.mrp=p.price;saveP()}
function delP(id){if(!confirm("यह दवा हटाएँ?"))return;products=products.filter(function(p){return p.id!==id});delete cart[id];sv("ms_cart",cart);saveP();upd()}
function shrink(f,cb){var r=new FileReader();r.onload=function(){var im=new Image();im.onload=function(){var s=Math.min(1,420/Math.max(im.width,im.height)),c=document.createElement("canvas");c.width=im.width*s;c.height=im.height*s;c.getContext("2d").drawImage(im,0,0,c.width,c.height);cb(c.toDataURL("image/jpeg",.8))};im.src=r.result};r.readAsDataURL(f)}
function setImg(id,inp){var f=inp.files[0];if(!f)return;shrink(f,function(d){P(id).img=d;saveP();toast("फोटो लग गई")})}
function addP(){var n=$("an").value.trim();if(!n){toast("नाम लिखें");return}
 var pr=+$("ap").value||0,mr=+$("am").value||0;
 var p={id:nextId++,name:n,cat:$("ac").value.trim()||"Other",salt:$("as").value.trim()||"—",price:pr,mrp:mr>pr?mr:pr,stock:+$("ast").value||0,exp:$("ae").value||"—",rx:$("ar").value==="1",img:""};
 var fin=function(img){p.img=img||"";products.unshift(p);["an","ac","as","ap","am","ast","ae","ai"].forEach(function(i){$(i).value=""});saveP();toast("दवा जुड़ गई")};
 var f=$("ai").files[0];f?shrink(f,fin):fin()}

/* ---------- start ---------- */
icons();applyTheme();try{matchMedia("(prefers-color-scheme: dark)").addEventListener("change",applyTheme)}catch(e){}
$("qrImg").src=QR_SRC;mkChips();render();upd();

