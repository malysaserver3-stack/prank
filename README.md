<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Selamat! Anda Menang Hadiah 500.000</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
      color: white;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      overflow-x: hidden;
    }
    .container { 
      padding: 20px; 
      max-width: 480px; 
      width: 100%; 
      position: relative;
    }
    .confetti { 
      font-size: 4rem; 
      margin-bottom: 10px; 
    }
    h1 { 
      font-size: 2.8rem; 
      margin-bottom: 15px; 
      text-shadow: 0 0 15px rgba(255,255,255,0.5); 
    }
    .prize-text { 
      font-size: 1.4rem; 
      margin: 10px 0; 
      opacity: 0.9; 
    }
    .amount { 
      font-size: 4rem; 
      font-weight: bold; 
      color: #00ff9d; 
      margin: 20px 0 10px; 
      text-shadow: 0 0 25px #00ff9d80; 
      line-height: 1; 
    }
    .desc { 
      font-size: 1.3rem; 
      margin: 15px 0 30px; 
    }
    .btn { 
      display: block; 
      width: 100%; 
      max-width: 350px; 
      margin: 0 auto 20px; 
      padding: 18px; 
      font-size: 1.6rem; 
      font-weight: bold; 
      background: linear-gradient(45deg, #ff3366, #ff6699); 
      color: white; 
      border: none; 
      border-radius: 50px; 
      cursor: pointer; 
      box-shadow: 0 8px 25px rgba(255,51,102,0.6); 
      transition: all 0.3s; 
    }
    .btn:hover { 
      transform: scale(1.05); 
      box-shadow: 0 12px 35px rgba(255,51,102,0.8); 
    }
    .small-text { 
      font-size: 1rem; 
      opacity: 0.7; 
      margin-top: 20px; 
    }
    #prankScreen { 
      display: none; 
    }
    .prank { 
      font-size: 3.5rem; 
      font-weight: bold; 
      color: #ffeb3b; 
      text-shadow: 0 0 30px #ffeb3b; 
      animation: shake 0.8s infinite; 
      margin: 20px 0; 
    }
    .volume-fake { 
      font-size: 2.2rem; 
      color: #ff0000; 
      font-weight: bold; 
      margin: 15px 0; 
      animation: blink 1s infinite; 
    }
    .pesan-marah {
      font-size: 1.4rem;
      color: #ffcc00;
      font-weight: bold;
      margin: 25px 0 15px;
      line-height: 1.4;
      padding: 0 10px;
    }
    .credit {
      position: absolute;
      bottom: 15px;
      right: 20px;
      font-size: 1rem;
      opacity: 0.6;
      font-style: italic;
      color: #ffffff;
      pointer-events: none;
    }
    @keyframes shake { 
      0%,100% { transform: translateX(0); } 
      25% { transform: translateX(-5px); } 
      75% { transform: translateX(5px); } 
    }
    @keyframes blink { 
      50% { opacity: 0.3; } 
    }
  </style>
</head>
<body>

  <div class="container" id="main">
    <div class="confetti">🎉🎊</div>
    <h1>SELAMAT!</h1>
    <p class="prize-text">Anda terpilih sebagai pemenang hari ini!</p>
    <div class="amount">Rp 500.000</div>
    <p class="desc">Uang akan dikirim langsung ke rekening Anda!</p>
    <button class="btn" onclick="kenaPrank()">KLAIM SEKARANG</button>
    <p class="small-text">Penawaran terbatas • Hanya untuk pengguna terpilih</p>
  </div>

  <div class="container" id="prankScreen">
    <div class="prank">ANDA KENA PRANKKKK!!! 😂😂😂</div>
    <div class="volume-fake">VOLUME HP ANDA SEDANG DINAIIKKAN OTOMATIS!!! 🔊🔊</div>
    <p style="font-size: 2rem; margin: 20px 0;">500 ribu? Mimpi kali yaaa~</p>
    
    <p class="pesan-marah">
      udah yah stop ngirim gwe link fake<br>
      udah muak gwe dapet duit kagak<br>
      yang ada data Lo GK aman
    </p>

    <p style="font-size: 1.4rem;">mending main ml Ama gwe dari pada ketipu mending stress bersama</p>

    <div class="credit">by liffa</div>
    
    <!-- Sound loop selamanya -->
    <audio id="prankSound" loop crossorigin="anonymous">
      <source src="https://files.catbox.moe/bf6rpl.m4a" type="audio/mp4">
    </audio>
  </div>

  <script>
    let audioContext;
    let source;
    let gainNode;

    function kenaPrank() {
      document.getElementById('main').style.display = 'none';
      document.getElementById('prankScreen').style.display = 'block';

      const audio = document.getElementById('prankSound');
      
      // Maksimalkan volume + boost kalau bisa
      try {
        audioContext = new (window.AudioContext || window.webkitAudioContext)();
        source = audioContext.createMediaElementSource(audio);
        gainNode = audioContext.createGain();
        gainNode.gain.value = 2.0;
        source.connect(gainNode);
        gainNode.connect(audioContext.destination);
      } catch (e) {
        console.log("Web Audio API gagal, pakai normal");
      }

      audio.volume = 1.0;
      audio.play().catch(() => console.log("Play blocked, tapi harusnya jalan setelah klik"));
    }
  </script>

</body>
</html>
