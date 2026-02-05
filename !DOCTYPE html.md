<!DOCTYPE html>  
<html lang="ne">  
<head>  
  <meta charset="UTF-8">  
  <title>Baby 💖</title>  
  <style>  
    body {  
      margin: 0;  
      height: 100vh;  
      overflow: hidden;  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      background: linear-gradient(135deg, #ff758c, #ff7eb3);  
      font-family: 'Segoe UI', sans-serif;  
    }  
  
    /* Floating hearts */  
    .heart {  
      position: absolute;  
      color: rgba(255, 255, 255, 0.7);  
      font-size: 20px;  
      animation: float 6s linear infinite;  
    }  
  
    @keyframes float {  
      0% {  
        transform: translateY(100vh) scale(1);  
        opacity: 1;  
      }  
      100% {  
        transform: translateY(-10vh) scale(1.5);  
        opacity: 0;  
      }  
    }  
  
    .card {  
      background: white;  
      padding: 32px;  
      border-radius: 20px;  
      text-align: center;  
      box-shadow: 0 15px 30px rgba(0,0,0,0.3);  
      max-width: 360px;  
      z-index: 10;  
    }  
  
    h1 {  
      color: #d62828;  
      margin-bottom: 5px;  
    }  
  
    .date {  
      font-size: 14px;  
      color: #777;  
      margin-bottom: 15px;  
    }  
  
    p {  
      font-size: 17px;  
      color: #333;  
      line-height: 1.6;  
    }  
  
    button {  
      margin: 10px;  
      padding: 10px 24px;  
      font-size: 16px;  
      border: none;  
      border-radius: 25px;  
      cursor: pointer;  
    }  
  
    #yes {  
      background-color: #d62828;  
      color: white;  
    }  
  
    #no {  
      background-color: #ccc;  
      cursor: not-allowed;  
    }  
  
    #message {  
      margin-top: 20px;  
      font-size: 20px;  
      color: #d62828;  
      display: none;  
    }  
  </style>  
</head>  
<body>  
  
  <!-- Hearts container -->  
  <div id="hearts"></div>  
  
  <div class="card">  
    <h1>Baby ❤️</h1>  
    <div class="date">February 14 💘</div>  
  
    <p>  
      Baby,<br>  
      तिमी आएपछि मेरो संसार अझै सुन्दर भयो।<br>  
      तिम्रो हाँसो नै मेरो सबैभन्दा ठूलो खुशी हो 😊  
    </p>  
  
    <p><strong>के तिमी मेरो Valentine बन्छौ? 💌</strong></p>  
  
    <button id="yes" onclick="sayYes()">हो 💖</button>  
    <button id="no" disabled>होइन 🙈</button>  
  
    <div id="message">  
      Yay Baby 😍🌹<br>  
      अब तिमी मेरो Valentine हौ ❤️<br>  
      सधैं मसँगै रहनु 💞  
    </div>  
  </div>  
  
  <script>  
    // Yes button  
    function sayYes() {  
      document.getElementById("message").style.display = "block";  
    }  
  
    // Floating hearts generator  
    function createHeart() {  
      const heart = document.createElement("div");  
      heart.classList.add("heart");  
      heart.innerHTML = "❤️";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.fontSize = (Math.random() * 20 + 10) + "px";  
      heart.style.animationDuration = (Math.random() * 3 + 4) + "s";  
  
      document.body.appendChild(heart);  
  
      setTimeout(() => {  
        heart.remove();  
      }, 6000);  
    }  
  
    setInterval(createHeart, 300);  
  </script>  
  
</body>  
</html>  
