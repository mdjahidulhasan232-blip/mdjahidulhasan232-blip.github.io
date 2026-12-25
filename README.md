<!-- ===== Result Check Section Start ===== -->
<section id="result" style="max-width:600px;margin:40px auto;padding:25px;background:#ffffff;border-radius:15px;box-shadow:0 4px 20px rgba(0,0,0,0.15);font-family:sans-serif;text-align:center;color:#222;">
  <h2 style="margin:0 0 5px;color:#0d6efd;">📄 রেজাল্ট দেখুন</h2>
  <p style="margin:0 0 20px;color:#555;font-size:14px;">SSC / Diploma / BTEB Result</p>

  <select id="examType" style="width:100%;padding:12px;margin-bottom:12px;border:1px solid #ccc;border-radius:8px;font-size:16px;">
    <option value="diploma">Diploma (BTEB)</option>
    <option value="ssc">SSC</option>
    <option value="hsc">HSC</option>
  </select>

  <input id="roll" type="number" placeholder="রোল নম্বর লিখুন" style="width:100%;padding:12px;margin-bottom:12px;border:1px solid #ccc;border-radius:8px;font-size:16px;box-sizing:border-box;">
  
  <input id="reg" type="number" placeholder="রেজিস্ট্রেশন নম্বর লিখুন" style="width:100%;padding:12px;margin-bottom:15px;border:1px solid #ccc;border-radius:8px;font-size:16px;box-sizing:border-box;">

  <button onclick="checkResult()" style="width:100%;padding:14px;background:#0d6efd;color:white;border:none;border-radius:8px;font-size:17px;font-weight:bold;cursor:pointer;">
    রেজাল্ট দেখুন
  </button>

  <p id="msg" style="margin-top:15px;font-size:14px;color:#d9534f;"></p>
</section>

<script>
function checkResult() {
  let type = document.getElementById('examType').value;
  let roll = document.getElementById('roll').value.trim();
  let reg = document.getElementById('reg').value.trim();
  let msg = document.getElementById('msg');

  if (!roll || !reg) {
    msg.innerText = "⚠️ রোল এবং রেজিস্ট্রেশন দুটোই লিখুন";
    return;
  }
  msg.innerText = "";

  if (type === 'diploma') {
    // BTEB Result Zone
    window.open('https://result.bteb.gov.bd/', '_blank');
    alert('BTEB সাইটে গিয়ে Roll: ' + roll + ' এবং Reg: ' + reg + ' বসান');
  } else {
    // SSC / HSC Education Board
    window.open('https://www.educationboardresults.gov.bd/', '_blank');
    alert('Board সাইটে গিয়ে Roll: ' + roll + ' এবং Reg: ' + reg + ' বসান');
  }
}
</script>
<!-- ===== Result Check Section End ===== -->
