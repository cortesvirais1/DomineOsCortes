<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cortes Virais - Oferta Limitada</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #000;
            color: white;
            font-family: Arial, sans-serif;
        }

        .hero {
            background-image: url('https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d');
            background-size: cover;
            background-position: center;
            padding: 80px 20px;
            text-align: center;
            position: relative;
        }

        .hero::before {
            content: "";
            position: absolute;
            inset: 0;
            background: rgba(0,0,0,0.8);
        }

        .hero .container {
            position: relative;
            z-index: 2;
        }

        h1 {
            font-weight: bold;
            text-shadow: 0 0 15px gold;
        }

        .price {
            font-size: 2.2em;
            color: gold;
            font-weight: bold;
        }

        .strikethrough {
            text-decoration: line-through;
            color: #aaa;
            font-size: 0.7em;
        }

        .cta-button {
            background: gold;
            color: black;
            padding: 15px;
            font-weight: bold;
            border: none;
            width: 100%;
            margin-top: 10px;
            box-shadow: 0 0 20px gold;
            cursor: pointer;
        }

        .cta-button:hover {
            background: black;
            color: gold;
        }

        .limited-offer {
            border: 1px solid gold;
            padding: 10px;
            margin-bottom: 20px;
            font-weight: bold;
            text-shadow: 0 0 10px gold;
        }

        #countdown {
            color: white;
        }
    </style>
</head>

<body>

<section class="hero">
    <div class="container">

        <div class="limited-offer">
            ⚡ OFERTA FLASH: 50% OFF — Expira em <span id="countdown">10:00</span>
        </div>

        <h1>Domine Cortes e Exploda no TikTok 🔥</h1>
        <p>Tudo que você precisa para viralizar</p>

        <p class="price">
            De <span class="strikethrough">R$ 20,99</span> por apenas R$ 10,99
        </p>

        <a href="https://t.me/+d5tJXa7fOj45YzUx" target="_blank">
            <button class="cta-button">Entrar no Grupo do Telegram 🚀</button>
        </a>

        <button class="cta-button"
            onclick="window.open('https://nubank.com.br/cobrar/35erh9/697954b1-2076-469e-871b-2537e5757ac1','_blank')">
            Comprar Agora 🔥
        </button>

    </div>
</section>

<script>
    const countdownElement = document.getElementById("countdown");

    const STORAGE_KEY = "ofertaTempoFinal";
    const DURACAO = 10 * 60 * 1000; // 10 minutos em ms

    let tempoFinal = localStorage.getItem(STORAGE_KEY);

    if (!tempoFinal) {
        tempoFinal = Date.now() + DURACAO;
        localStorage.setItem(STORAGE_KEY, tempoFinal);
    } else {
        tempoFinal = parseInt(tempoFinal);
    }

    function updateCountdown() {
        const agora = Date.now();
        const restante = tempoFinal - agora;

        if (restante <= 0) {
            countdownElement.innerHTML = "OFERTA ENCERRADA ❌";
            return;
        }

        const totalSegundos = Math.floor(restante / 1000);
        const minutos = Math.floor(totalSegundos / 60);
        const segundos = totalSegundos % 60;

        countdownElement.innerHTML =
            (minutos < 10 ? "0" : "") + minutos + ":" +
            (segundos < 10 ? "0" : "") + segundos;
    }

    updateCountdown();
    setInterval(updateCountdown, 1000);
</script>

</body>
</html>
# DomineOsCortes
