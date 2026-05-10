<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CRM WhatsApp Web PRO</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: #e2e8f0;
    }

    .center {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .box {
      background: #111827;
      padding: 20px;
      border-radius: 12px;
      width: 90%;
      max-width: 360px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.4);
    }

    input, textarea {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 8px;
      border: none;
      outline: none;
      background: #0b1220;
      color: white;
    }

    button {
      width: 100%;
      margin-top: 10px;
      padding: 10px;
      border: none;
      border-radius: 8px;
      background: #22c55e;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover { background:#16a34a; }

    .dashboard {
      display: none;
      flex-direction: column;
      height: 100vh;
    }

    .topbar {
      background: #111827;
      padding: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .content {
      display: flex;
      flex: 1;
      overflow: hidden;
    }

    .sidebar {
      width: 220px;
      background: #0b1220;
      padding: 10px;
    }

    .main {
      flex: 1;
      padding: 10px;
      overflow-y: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }

    td, th {
      border: 1px solid #1f2937;
      padding: 6px;
      font-size: 12px;
    }

    iframe {
      width: 100%;
      height: 80vh;
      border: none;
      border-radius: 10px;
    }

    .hidden { display:none; }

    .small {
      font-size: 12px;
      color: #94a3b8;
      margin-top: 8px;
    }
  </style>
</head>
<body>

<!-- LOGIN -->
<div class="center" id="login">
  <div class="box">
    <h3>CRM WhatsApp Login</h3>
    <input id="user" placeholder="Username" />
    <input id="pass" type="password" placeholder="Password" />
    <button onclick="login()">Login</button>
    <div class="small">Default: admin / 1234</div>
  </div>
</div>

<!-- DASHBOARD -->
<div class="dashboard" id="dashboard">

  <div class="topbar">
    <div>📊 WhatsApp CRM PRO</div>
    <button onclick="logout()">Logout</button>
  </div>

  <div class="content">

    <div class="sidebar">
      <button onclick="show('crm')">📋 CRM</button>
      <button onclick="show('wa')">💬 WhatsApp Web</button>
      <button onclick="exportCSV()">⬇ Export CSV</button>
    </div>

    <div class="main">

      <!-- CRM -->
      <div id="crm">
        <h3>Database Kontak</h3>

        <textarea id="data" placeholder="Nama,Nomor\nBudi,08123456789\nAni,62812345678"></textarea>
        <button onclick="saveData()">Simpan CRM</button>

        <table>
          <thead><tr><th>Nama</th><th>Nomor</th></tr></thead>
          <tbody id="list"></tbody>
        </table>
      </div>

      <!-- WA WEB -->
      <div id="wa" class="hidden">
        <h3>WhatsApp Web (Scan QR)</h3>
        <iframe src="https://web.whatsapp.com"></iframe>
      </div>

    </div>
  </div>
</div>

<script>
function login(){
  let u=document.getElementById('user').value;
  let p=document.getElementById('pass').value;

  if(u==='admin' && p==='1234'){
    document.getElementById('login').style.display='none';
    document.getElementById('dashboard').style.display='flex';
    load();
  } else alert('Login gagal');
}

function logout(){ location.reload(); }

function show(id){
  document.getElementById('crm').classList.add('hidden');
  document.getElementById('wa').classList.add('hidden');
  document.getElementById(id).classList.remove('hidden');
}

function saveData(){
  localStorage.setItem('crm_data', document.getElementById('data').value);
  load();
}

function load(){
  let d = localStorage.getItem('crm_data') || '';
  document.getElementById('data').value = d;

  let rows = d.trim().split('\n');
  let html='';

  rows.forEach(r=>{
    if(!r.includes(',')) return;
    let [n, nm] = r.split(',');
    html += `<tr><td>${n}</td><td>${nm}</td></tr>`;
  });

  document.getElementById('list').innerHTML = html;
}

function exportCSV(){
  let data = localStorage.getItem('crm_data') || '';
  let blob = new Blob([data], {type:'text/csv'});
  let a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'crm_whatsapp.csv';
  a.click();
}
</script>

</body>
</html>
