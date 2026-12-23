
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FIXRIG PNG LIMITED | Maintenance Management</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',Arial,sans-serif}
:root{--navy:#0A2540;--navy2:#12365E;--orange:#FF6B00;--orange2:#FF8A2A;--light:#F4F7FA;--green:#12B76A;--red:#F04438;--yellow:#F79009;--grey:#667085}
body{background:#fff;color:#101828}
a{text-decoration:none}
/* TOP NAV */
.topbar{background:var(--navy);color:#fff;padding:14px 5%;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:99}
.logo{font-size:28px;font-weight:900;letter-spacing:.5px}.logo span{color:var(--orange)}
.logo small{display:block;font-size:10px;letter-spacing:4px;color:#C7D2E0;font-weight:700}
.topbar nav{display:flex;gap:22px}
.topbar nav a{color:#E6EDF5;font-size:14px;font-weight:600}
.btn{padding:11px 18px;border-radius:10px;font-weight:800;border:none;cursor:pointer;font-size:14px}
.btn-orange{background:var(--orange);color:#fff}.btn-white{background:#fff;color:var(--navy)}
.btn-outline{background:transparent;border:1.5px solid #D0D5DD;color:#101828}
/* HERO */
.hero{background:var(--navy);color:#fff;padding:55px 5% 70px;display:grid;grid-template-columns:1.05fr .95fr;gap:40px;align-items:center}
.hero h1{font-size:52px;line-height:1.05;letter-spacing:-1px}
.hero h1 em{color:var(--orange);font-style:normal}
.hero p{color:#C7D2E0;margin:18px 0 24px;font-size:17px;line-height:1.6}
.hero-btns{display:flex;gap:12px;flex-wrap:wrap}
.trust{margin-top:22px;font-size:13px;color:#98A2B3}
.dash-card{background:#fff;color:#101828;border-radius:18px;padding:18px;box-shadow:0 20px 50px rgba(0,0,0,.35)}
.dash-top{display:flex;justify-content:space-between;align-items:center}
.dash-top b{font-size:18px}.pill{background:#FEF0C7;color:#B54708;padding:5px 10px;border-radius:20px;font-size:12px;font-weight:800}
.stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;margin:14px 0}
.stat{background:var(--light);border-radius:12px;padding:14px;text-align:center}
.stat h3{font-size:26px}.stat.open h3{color:var(--orange)}.stat.prog h3{color:#2E90FA}.stat.done h3{color:var(--green)}
.stat span{font-size:12px;color:var(--grey);font-weight:700}
.wo{border:1px solid #EAECF0;border-radius:12px;padding:12px;margin-bottom:10px;display:flex;justify-content:space-between;align-items:center}
.wo small{color:var(--grey)} .badge{font-size:11px;font-weight:800;padding:4px 8px;border-radius:20px}
.high{background:#FEF3F2;color:var(--red)} .med{background:#FFFAEB;color:var(--yellow)} .low{background:#ECFDF3;color:var(--green)}
/* STRIP */
.strip{background:var(--orange);color:#fff;display:grid;grid-template-columns:1fr 1fr 1fr;text-align:center;padding:20px 5%;font-weight:800}
.strip small{display:block;font-weight:600;opacity:.9}
/* SECTIONS */
.section{padding:55px 5%}
.section h2{font-size:36px;letter-spacing:-.5px;margin-bottom:8px}
.section>p{color:var(--grey);margin-bottom:28px}
.grid4{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.card{border:1px solid #EAECF0;border-radius:16px;padding:20px;background:#fff}
.card h3{margin:10px 0 6px}.card p{color:var(--grey);font-size:14px;line-height:1.5}
.icon{width:48px;height:48px;border-radius:12px;background:#FFF1E6;display:grid;place-items:center;font-size:22px}
/* APP TABS */
.tabs{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:20px}
.tab{padding:10px 16px;border-radius:20px;border:1px solid #D0D5DD;background:#fff;cursor:pointer;font-weight:700}
.tab.active{background:var(--navy);color:#fff;border-color:var(--navy)}
.app{display:none}.app.active{display:block}
.phone-wrap{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.phone{border:6px solid #101828;border-radius:28px;overflow:hidden;background:#F9FAFB;min-height:560px}
.phone-head{background:var(--navy);color:#fff;padding:18px}
.phone-head h4{font-size:19px}.phone-head small{color:#C7D2E0}
.phone-body{padding:14px}
.mini{background:#fff;border:1px solid #EAECF0;border-radius:12px;padding:12px;margin-bottom:10px}
.mini b{font-size:14px}.mini small{color:var(--grey)}
input,select,textarea{width:100%;padding:12px;border:1.5px solid #D0D5DD;border-radius:10px;margin:7px 0;font-size:14px}
label{font-size:12px;font-weight:800;color:#344054}
.chip{display:inline-block;padding:7px 12px;border-radius:20px;border:1px solid #D0D5DD;font-size:12px;font-weight:700;margin:3px;cursor:pointer}
.chip.sel{background:var(--orange);color:#fff;border-color:var(--orange)}
/* TECHNICIANS / ASSETS */
.table{width:100%;border-collapse:collapse;background:#fff;border:1px solid #EAECF0;border-radius:14px;overflow:hidden}
.table th{background:var(--navy);color:#fff;text-align:left;padding:13px;font-size:13px}
.table td{padding:13px;border-top:1px solid #EAECF0;font-size:14px}
.avatar{width:36px;height:36px;border-radius:50%;background:var(--orange);color:#fff;display:inline-grid;place-items:center;font-weight:900;margin-right:8px}
.status-dot{width:10px;height:10px;border-radius:50%;display:inline-block;margin-right:6px}
.on{background:var(--green)}.en{background:var(--yellow)}.av{background:#2E90FA}
/* CTA */
.cta{background:var(--navy);color:#fff;text-align:center;padding:55px 5%;border-radius:20px;margin:0 5% 55px}
.cta h2{font-size:38px}.cta p{color:#C7D2E0;margin:14px 0 22px}
footer{background:#071A2E;color:#98A2B3;text-align:center;padding:26px;font-size:13px}
footer b{color:#fff}
/* AUTH MODAL */
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:999;place-items:center;padding:16px}
.modal.open{display:grid}
.auth{background:#fff;width:100%;max-width:440px;border-radius:20px;padding:26px;position:relative}
.auth h2{font-size:26px}.auth p{color:var(--grey);font-size:14px;margin:8px 0 16px}
.close{position:absolute;right:16px;top:14px;font-size:22px;cursor:pointer}
.auth-tabs{display:flex;background:var(--light);border-radius:10px;padding:4px;margin-bottom:16px}
.auth-tabs button{flex:1;padding:10px;border:none;border-radius:8px;font-weight:800;cursor:pointer;background:transparent}
.auth-tabs button.active{background:var(--navy);color:#fff}
@media(max-width:900px){.hero,.phone-wrap,.grid4,.strip{grid-template-columns:1fr}.hero h1{font-size:38px}.topbar nav{display:none}}
</style>
</head>
<body>

<!-- NAV -->
<div class="topbar">
  <div class="logo">FIX<span>RIG</span><small>PNG LIMITED</small></div>
  <nav><a href="#home">Home</a><a href="#features">Features</a><a href="#app">App</a><a href="#techs">Technicians</a><a href="#assets">Assets</a></nav>
  <div><button class="btn btn-white" onclick="openAuth('login')">Login</button> <button class="btn btn-orange" onclick="openAuth('signup')">Sign Up Free</button></div>
</div>

<!-- HERO -->
<header class="hero" id="home">
  <div>
    <span style="background:#1A3A5A;padding:7px 12px;border-radius:20px;font-size:12px;font-weight:800">⚙️ ENGINEERING • MAINTENANCE • FABRICATION</span>
    <h1 style="margin-top:16px">Manage Maintenance.<br><em>Fix Faster.</em><br>Work Smarter.</h1>
    <p>FIXRIG is the maintenance platform for PNG. Create work orders, track assets, schedule preventive maintenance and manage your technicians — from Kokopo to Port Moresby.</p>
    <div class="hero-btns"><button class="btn btn-orange" onclick="showApp('create')">Request Service →</button><button class="btn btn-white" onclick="showApp('dashboard')">Book a Technician</button></div>
    <div class="trust">✓ Trusted by workshops, mines, hotels & logistics in PNG &nbsp; • &nbsp; Works offline & on mobile</div>
  </div>

  <!-- DASHBOARD PREVIEW -->
  <div class="dash-card">
    <div class="dash-top"><b>📊 FIXRIG Dashboard</b><span class="pill">● Live • Port Moresby • Site 04</span></div>
    <div class="stats">
      <div class="stat open"><h3>24</h3><span>OPEN WORK ORDERS</span></div>
      <div class="stat prog"><h3>12</h3><span>IN PROGRESS</span></div>
      <div class="stat done"><h3>18</h3><span>COMPLETED</span></div>
    </div>
    <b style="font-size:13px">WORK ORDERS</b>
    <div class="wo"><div><b>Generator Overhaul</b><br><small>WO-1048 • CAT 3512B • John Kila</small></div><span class="badge high">HIGH</span></div>
    <div class="wo"><div><b>Hydraulic Pump Leak</b><br><small>WO-1049 • Excavator • Peter Namu</small></div><span class="badge med">MEDIUM</span></div>
    <div class="wo"><div><b>AC Service - Office</b><br><small>WO-1050 • Building • Mary Aua</small></div><span class="badge low">LOW</span></div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px">
      <div style="background:#F9FAFB;border-radius:12px;padding:12px"><b style="font-size:13px">📅 Preventive Maintenance</b><br><small>Mon: Genset Service<br>Tue: Crane Inspection<br>Wed: Compressor Check</small></div>
      <div style="background:#F9FAFB;border-radius:12px;padding:12px"><b style="font-size:13px">👷 Technicians</b><br><small>🟢 John - On Job<br>🟡 Peter - En Route<br>🔵 Mary - Available</small></div>
    </div>
  </div>
</header>

<div class="strip"><div>📉 Reduce Downtime<small>Fix before it breaks</small></div><div>💰 Cut Costs by 30%<small>Less breakdown, less waste</small></div><div>📱 Work From Anywhere<small>Phone, tablet & laptop</small></div></div>

<!-- FEATURES -->
<section class="section" id="features">
  <h2>Everything your maintenance team needs</h2><p>One system for your whole workshop, site and fleet.</p>
  <div class="grid4">
    <div class="card"><div class="icon">🧾</div><h3>Work Order Management</h3><p>Create, assign, track and close work orders in minutes. Photos, checklists and status updates built in.</p></div>
    <div class="card"><div class="icon">📅</div><h3>Preventive Maintenance</h3><p>Auto-schedule services for generators, vehicles, cranes and compressors. Never miss a service again.</p></div>
    <div class="card"><div class="icon">🏭</div><h3>Asset Tracking</h3><p>Every asset with history, location, service log, parts used and next due date.</p></div>
    <div class="card"><div class="icon">👷</div><h3>Technician Management</h3><p>See who is on job, en route or available. Assign by skill, location and workload.</p></div>
  </div>
</section>

<!-- APP -->
<section class="section" id="app" style="background:var(--light)">
  <h2>FIXRIG App — Try it now</h2><p>Click the tabs below. This is a working demo.</p>
  <div class="tabs">
    <button class="tab active" onclick="showApp('dashboard',this)">📊 Dashboard</button>
    <button class="tab" onclick="showApp('detail',this)">🧾 Work Order Detail</button>
    <button class="tab" onclick="showApp('create',this)">➕ Create Work Order</button>
    <button class="tab" onclick="showApp('techs',this)">👷 Technicians</button>
    <button class="tab" onclick="showApp('assets',this)">🏭 Assets</button>
  </div>

  <!-- DASHBOARD -->
  <div id="app-dashboard" class="app active">
    <div class="phone-wrap">
      <div class="phone"><div class="phone-head"><small>Good morning</small><h4>Operations Manager</h4><small>Port Moresby • Site 04</small></div><div class="phone-body">
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px"><div class="mini" style="text-align:center"><b style="font-size:22px;color:var(--orange)">24</b><br><small>Open</small></div><div class="mini" style="text-align:center"><b style="font-size:22px;color:#2E90FA">12</b><br><small>In Progress</small></div><div class="mini" style="text-align:center"><b style="font-size:22px;color:var(--green)">18</b><br><small>Completed</small></div></div>
        <b>Work Orders</b>
        <div class="mini"><b>Generator Overhaul</b><br><small>WO-1048 • HIGH • John Kila</small></div>
        <div class="mini"><b>Hydraulic Pump Service</b><br><small>WO-1049 • MEDIUM • Peter Namu</small></div>
        <div class="mini"><b>Safety Inspection - Crane</b><br><small>WO-1050 • HIGH • Mary Aua</small></div>
        <div class="mini"><b>📈 Work Order Trend — Last 7 Days</b><br><small>Mon ████ 8 &nbsp; Tue █████ 10 &nbsp; Wed ███ 6<br>Thu ██████ 12 &nbsp; Fri ████ 9 &nbsp; Sat ██ 4 &nbsp; Sun █ 2</small></div>
      </div></div>
      <div class="phone"><div class="phone-head"><h4>📅 Preventive Maintenance</h4><small>This Week • Kokopo Workshop</small></div><div class="phone-body">
        <div class="mini"><b>Mon 24 Dec — Genset Service</b><br><small>CAT 3512B • Due 9:00 AM • John Kila</small></div>
        <div class="mini"><b>Tue 25 Dec — Crane Inspection</b><br><small>50T Crane • Safety Check • Mary Aua</small></div>
        <div class="mini"><b>Wed 26 Dec — Compressor Check</b><br><small>Atlas Copco • Filter + Oil • Peter Namu</small></div>
        <div class="mini"><b>Thu 27 Dec — Hilux Fleet Service</b><br><small>3x Hilux • 10,000km Service</small></div>
        <button class="btn btn-orange" style="width:100%">+ Schedule Maintenance</button>
      </div></div>
      <div class="phone"><div class="phone-head"><h4>👷 Technician Status</h4><small>Live — 6 Technicians</small></div><div class="phone-body">
        <div class="mini"><span class="status-dot on"></span><b>John Kila</b> — On Job<br><small>Generator Overhaul • Kokopo</small></div>
        <div class="mini"><span class="status-dot en"></span><b>Peter Namu</b> — En Route<br><small>To Rabaul Site • ETA 25 min</small></div>
        <div class="mini"><span class="status-dot av"></span><b>Mary Aua</b> — Available<br><small>Electrician • Ready</small></div>
        <div class="mini"><span class="status-dot on"></span><b>Samson Savakuma</b> — On Job<br><small>Supervisor • Site 04</small></div>
        <button class="btn btn-outline" style="width:100%">View All Technicians</button>
      </div></div>
    </div>
  </div>

  <!-- DETAIL -->
  <div id="app-detail" class="app">
    <div class="phone-wrap"><div class="phone"><div class="phone-head"><small>WO-1048 • HIGH PRIORITY</small><h4>Generator Overhaul</h4><small>CAT 3512B - Genset 02 • Kokopo</small></div><div class="phone-body">
      <div class="mini"><b>Status</b><br>○ Open → <b>● In Progress</b> → ○ On Hold → ○ Completed</div>
      <div class="mini"><b>Assigned Technician</b><br>👷 <b>John Kila</b> — Senior Diesel Mechanic<br><small>📞 7000 0000 • Started 8:30 AM</small></div>
      <div class="mini"><b>Checklist</b><br>✅ Drain oil & replace filter<br>✅ Inspect pistons<br>⬜ Replace gaskets<br>⬜ Test run — 30 mins</div>
      <div class="mini"><b>Photos</b><br>📷 [ Engine ] &nbsp; 📷 [ Filter ] &nbsp; 📷 [ + Add ]</div>
      <button class="btn btn-orange" style="width:100%" onclick="alert('Status updated to: In Progress ✓')">Update Status</button>
    </div></div></div>
  </div>

  <!-- CREATE -->
  <div id="app-create" class="app">
    <div style="max-width:560px;background:#fff;border-radius:18px;padding:22px;margin:auto">
      <h3>➕ Create Work Order</h3>
      <label>Title</label><input id="woTitle" placeholder="e.g. Generator Overhaul">
      <label>Asset</label><select><option>CAT 3512B - Genset 02</option><option>Excavator - PC200</option><option>Compressor - Atlas Copco</option><option>Hilux - CAA 123</option></select>
      <label>Priority</label><br><span class="chip" onclick="selChip(this)">Low</span><span class="chip" onclick="selChip(this)">Medium</span><span class="chip sel" onclick="selChip(this)">High</span><span class="chip" onclick="selChip(this)">Critical</span><br><br>
      <label>Assign Technician</label><select><option>John Kila - Diesel Mechanic</option><option>Peter Namu - Hydraulic Tech</option><option>Mary Aua - Electrician</option></select>
      <label>Due Date</label><input type="date">
      <label>Description</label><textarea rows="3" placeholder="Describe the problem..."></textarea>
      <button class="btn btn-orange" style="width:100%" onclick="alert('Work Order Created! WO-'+Math.floor(1000+Math.random()*9000)+' ✓')">Create Work Order</button>
    </div>
  </div>

  <!-- TECHS MINI -->
  <div id="app-techs" class="app"><p style="text-align:center;color:var(--grey)">See full Technicians table below ↓</p></div>
  <div id="app-assets" class="app"><p style="text-align:center;color:var(--grey)">See full Assets table below ↓</p></div>
</section>

<!-- TECHNICIANS -->
<section class="section" id="techs">
  <h2>👷 Technicians</h2><p>Manage your team, skills and availability.</p>
  <table class="table"><tr><th>Technician</th><th>Role / Skill</th><th>Location</th><th>Status</th><th>Active Jobs</th></tr>
  <tr><td><span class="avatar">JK</span><b>John Kila</b></td><td>Senior Diesel Mechanic</td><td>Kokopo</td><td><span class="status-dot on"></span>On Job</td><td>3</td></tr>
  <tr><td><span class="avatar" style="background:#2E90FA">PN</span><b>Peter Namu</b></td><td>Hydraulic Technician</td><td>Rabaul</td><td><span class="status-dot en"></span>En Route</td><td>2</td></tr>
  <tr><td><span class="avatar" style="background:#12B76A">MA</span><b>Mary Aua</b></td><td>Electrician</td><td>Kokopo</td><td><span class="status-dot av"></span>Available</td><td>0</td></tr>
  <tr><td><span class="avatar" style="background:#7A5AF8">SS</span><b>Samson Savakuma</b></td><td>Supervisor / Manager</td><td>Port Moresby</td><td><span class="status-dot on"></span>On Job</td><td>5</td></tr>
  </table>
</section>

<!-- ASSETS -->
<section class="section" id="assets" style="background:var(--light)">
  <h2>🏭 Assets</h2><p>Track every asset, service history and next due date.</p>
  <table class="table"><tr><th>Asset</th><th>Type</th><th>Location</th><th>Last Service</th><th>Next Due</th><th>Condition</th></tr>
  <tr><td><b>CAT 3512B - Genset 02</b><br><small>SN: CAT-8842</small></td><td>Generator</td><td>Kokopo Workshop</td><td>10 Dec 2026</td><td>24 Dec 2026</td><td><span class="badge med">DUE SOON</span></td></tr>
  <tr><td><b>Excavator - PC200</b></td><td>Heavy Equipment</td><td>Rabaul Site</td><td>02 Dec 2026</td><td>02 Jan 2027</td><td><span class="badge low">GOOD</span></td></tr>
  <tr><td><b>Compressor - Atlas Copco</b></td><td>Compressor</td><td>Kokopo</td><td>15 Dec 2026</td><td>15 Jan 2027</td><td><span class="badge low">GOOD</span></td></tr>
  <tr><td><b>Hilux - CAA 123</b></td><td>Vehicle</td><td>Port Moresby</td><td>01 Dec 2026</td><td>28 Dec 2026</td><td><span class="badge high">OVERDUE</span></td></tr>
  </table>
</section>

<!-- CTA -->
<div class="cta"><h2>Ready to fix faster and work smarter?</h2><p>Start with FIXRIG today. Free for your first team in Kokopo, East New Britain.</p><button class="btn btn-orange" onclick="openAuth('signup')">Get Started Free →</button> <button class="btn btn-white" onclick="openAuth('login')">Login to Dashboard</button></div>
<footer><b>FIXRIG PNG LIMITED</b><br>ENGINEERING • MAINTENANCE • FABRICATION<br>Kokopo, East New Britain, Papua New Guinea<br>© 2026 FIXRIG PNG LIMITED. All rights reserved.</footer>

<!-- AUTH MODAL -->
<div class="modal" id="authModal">
  <div class="auth"><span class="close" onclick="closeAuth()">×</span>
    <div class="logo" style="color:var(--navy)">FIX<span>RIG</span><small>PNG LIMITED</small></div>
    <h2 id="authTitle">Welcome back</h2><p id="authSub">Login to your FIXRIG dashboard.</p>
    <div class="auth-tabs"><button id="btnLogin" class="active" onclick="setAuth('login')">Login</button><button id="btnSignup" onclick="setAuth('signup')">Sign Up</button></div>
    <div id="signupName" style="display:none"><label>Full Name</label><input placeholder="Samson Savakuma"></div>
    <label>Company / Email</label><input placeholder="you@company.com.pg">
    <label>Password</label><input type="password" placeholder="••••••••">
    <div id="signupExtra" style="display:none"><label>Company Name</label><input placeholder="FIXRIG PNG LIMITED"><label>Location</label><select><option>Kokopo</option><option>Port Moresby</option><option>Lae</option><option>Rabaul</option></select></div>
    <button class="btn btn-orange" style="width:100%;margin-top:8px" onclick="alert('Welcome to FIXRIG! Login successful ✓')">Continue →</button>
    <p style="text-align:center;margin-top:12px;font-size:12px">By continuing you agree to FIXRIG Terms & Privacy.</p>
  </div>
</div>

<script>
function showApp(id,btn){
  document.querySelectorAll('.app').forEach(e=>e.classList.remove('active'));
  document.getElementById('app-'+id).classList.add('active');
  if(btn){document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));btn.classList.add('active');}
  document.getElementById('app').scrollIntoView({behavior:'smooth'});
}
function selChip(el){document.querySelectorAll('.chip').forEach(c=>c.classList.remove('sel'));el.classList.add('sel')}
function openAuth(mode){setAuth(mode);document.getElementById('authModal').classList.add('open')}
function closeAuth(){document.getElementById('authModal').classList.remove('open')}
function setAuth(mode){
  document.getElementById('btnLogin').classList.toggle('active',mode==='login');
  document.getElementById('btnSignup').classList.toggle('active',mode==='signup');
  document.getElementById('authTitle').innerText = mode==='login'?'Welcome back':'Create your account';
  document.getElementById('authSub').innerText = mode==='login'?'Login to your FIXRIG dashboard.':'Start managing maintenance for your team.';
  document.getElementById('signupName').style.display = mode==='signup'?'block':'none';
  document.getElementById('signupExtra').style.display = mode==='signup'?'block':'none';
}
document.getElementById('authModal').addEventListener('click',e=>{if(e.target.id==='authModal')closeAuth()});
</script>
</body>
</html>
