<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chá Rifa dos Noivos 💍</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #fff0f3;
  margin: 0;
  padding: 20px;
  text-align: center;
}

h1 {
  color: #b11226;
}

.frase {
  font-size: 18px;
  margin-bottom: 20px;
}

.info {
  background: #ffe1e6;
  padding: 15px;
  border-radius: 10px;
  margin-bottom: 20px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 10px;
}

.numero {
  padding: 15px;
  border-radius: 8px;
  background: #ffffff;
  border: 2px solid #b11226;
  cursor: pointer;
  font-weight: bold;
}

.numero.pago {
  background: #b11226;
  color: white;
  cursor: not-allowed;
}

footer {
  margin-top: 30px;
  font-size: 14px;
  color: #555;
}
</style>
</head>

<body>

<h1>💍 Chá Rifa dos Noivos 💍</h1>

<div class="frase">
  Faça parte da nossa história de amor 💕<br>
  Escolha seu número por <strong>R$ 25,00</strong>
</div>

<div class="info">
  📱 Pix: <strong>31999207388</strong><br>
  ⚠️ Sem reserva — número só é válido após pagamento
</div>

<div class="grid" id="numeros"></div>

<footer>
  Obrigado por apoiar nosso começo juntos ❤️
</footer>

<script>
const totalNumeros = 100;
const numerosDiv = document.getElementById("numeros");

let pagos = JSON.parse(localStorage.getItem("numerosPagos")) || [];

for (let i = 1; i <= totalNumeros; i++) {
  const btn = document.createElement("div");
  btn.className = "numero";
  btn.innerText = i;

  if (pagos.includes(i)) {
    btn.classList.add("pago");
    btn.innerText = i + " ❤️";
  }

  btn.onclick = () => {
    if (pagos.includes(i)) return;

    const confirmar = confirm(
      `Você escolheu o número ${i}.\n\nFaça o Pix de R$25 para 31999207388.\n\nDeseja marcar como pago?`
    );

    if (confirmar) {
      pagos.push(i);
      localStorage.setItem("numerosPagos", JSON.stringify(pagos));
      btn.classList.add("pago");
      btn.innerText = i + " ❤️";
    }
  };

  numerosDiv.appendChild(btn);
}
</script>

</body>
</html>
