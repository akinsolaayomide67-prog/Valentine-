# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine 💖</title>
  <style>
    body {
      background: linear-gradient(135deg, #ffe6f0, #fff);
      font-family: Arial, sans-serif;
      text-align: center;
      overflow: hidden;
      padding-top: 50px;
    }

    h1 {
      color: #ff3366;
      font-size: 32px;
    }

    p {
      font-size: 18px;
    }

    img {
      width: 180px;
      border-radius: 15px;
      margin: 20px 0;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    }

    button {
      padding: 12px 25px;
      font-size: 18px;
      margin: 15px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }

    .yes {
      background-color: #ff3366;
      color: white;
    }

    .no {
      background-color: #ccc;
      position: absolute;
    }

    .heart, .butterfly {
      position: absolute;
      font-size: 24px;
      animation: float 6s infinite ease-in-out;
    }

    @keyframes float {
      0% { transform: translateY(0); opacity: 1; }
      100% { transform: translateY(-800px); opacity: 0; }
    }
  </style>
</head>
<body>

  <h1>Nengi 💖</h1>
  <p>
    Will you be my Valentine? 💘 <br>
    My short dark-skinned goddess 🥹✨
  </p>

  <img src="goddess.jpg" alt="My Goddess">

  <br>

  <button class="yes" onclick="alert('YAYYYY 😭💖 I knew it!')">
    Yes 💍
  </button>

  <button class="no" id="noBtn">
    No 😭
  </button>

  <script>
    // No button runs away
    const noBtn = document.getElementById("noBtn");
    noBtn.addEventListener("mouseover", () => {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    });

    // Hearts & butterflies
    setInterval(() => {
      const el = document.createElement("div");
      el.className = Math.random() > 0.5 ? "heart" : "butterfly";
      el.innerText = Math.random() > 0.5 ? "❤️" : "🦋";
      el.style.left = Math.random() * window.innerWidth + "px";
      el.style.bottom = "0px";
      document.body.appendChild(el);

      setTimeout(() => {
        el.remove();
      }, 6000);
    }, 400);
  </script>

</body>
</html>-
