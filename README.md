<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ZAIRO WEB UC</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #0A0A0F;
      color: #fff;
    }
    .container {
      max-width: 500px;
      width: 95%;
      margin: 10px auto;
      padding: 20px;
      background: rgba(0,0,0,0.7);
      border-radius: 14px;
      box-shadow: 0 0 20px #00E5FF, 0 0 40px #9B00FF;
    }
    h1 {
      color: #00E5FF;
      text-align: center;
      font-size: 1.8rem;
    }
    label {
      display: block;
      margin: 15px 0 5px;
      font-size: 1rem;
    }
    input, select {
      width: 100%;
      padding: 12px;
      border-radius: 8px;
      border: none;
      font-size: 16px;
      box-sizing: border-box;
    }
    button {
      margin-top: 20px;
      width: 100%;
      padding: 15px;
      font-size: 18px;
      background: linear-gradient(90deg, #00E5FF, #9B00FF);
      border: none;
      border-radius: 12px;
      cursor: pointer;
      color: #000;
      font-weight: bold;
      box-shadow: 0 0 10px #00E5FF, 0 0 20px #9B00FF;
      transition: all 0.2s ease-in-out;
    }
    button:hover {
      transform: scale(1.05);
    }
    .info {
      margin-top: 10px;
      color: #FFC300;
      text-align: center;
      font-size: 14px;
    }
    .warning {
      color: #FF3333;
      font-weight: bold;
    }
  </style>
</head>
<body>

<div class="container">
  <h1>ZAIRO WEB ⚡️</h1>
  <p class="info">Tez va ishonchli UC yetkazib berish. Chekni Telegramda yuborishingiz kerak.</p>

  <h2>📝 Buyurtma Formasi</h2>
  <label for="pubgid">PUBG ID:</label>
  <input type="text" id="pubgid" placeholder="123456789" required>

  <label for="nick">Nick:</label>
  <input type="text" id="nick" placeholder="ZairoKing" required>

  <label for="uc">UC Paket:</label>
  <select id="uc" required>
    <option value="60">60 UC — 12.000 UZS</option>
    <option value="120">120 UC — 24.000 UZS</option>
    <option value="180">180 UC — 35.000 UZS</option>
  </select>

  <button id="sendOrder">Buyurtma berish</button>
  <p class="info">Bot sizga screenshot yuborish uchun tugma yuboradi.</p>
</div>

<script>
  const tg = window.Telegram.WebApp;
  tg.expand();

  document.getElementById('sendOrder').addEventListener('click', async () => {
    const pubgid = document.getElementById('pubgid').value.trim();
    const nick = document.getElementById('nick').value.trim();
    const uc = document.getElementById('uc').value;

    if (!pubgid || !nick || !uc) {
      alert("Iltimos barcha maydonlarni to‘ldiring!");
      return;
    }

    const message = `🎮 Yangi buyurtma!\n\nPUBG ID: ${pubgid}\nNick: ${nick}\nPaket: ${uc} UC`;

    try {
      await tg.sendData(message);
      alert("✅ Buyurtma yuborildi! Bot sizga screenshot yuborish tugmasini beradi.");
    } catch (err) {
      alert("❌ Telegramga yuborib bo‘lmadi. WebApp ichida ochganingizga ishonch hosil qiling.");
      console.error(err);
    }
  });
</script>

</body>
</html>
