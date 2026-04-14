<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tarot Espiritual</title>

<style>
body {
  margin:0;
  font-family: 'Georgia', serif;
  background: radial-gradient(circle, #1a0000, #000);
  color:white;
}

header {
  background: linear-gradient(90deg,#8b0000,#ff0000);
  padding:20px;
  text-align:center;
  box-shadow:0 0 20px red;
}

header h1 {font-size:40px;margin:0;}

.hero {
  background:url('tarot.jpg') center/cover;
  padding:120px 20px;
  text-align:center;
}

.hero h2 {
  font-size:42px;
  text-shadow:0 0 10px red;
}

.btn {
  display:inline-block;
  margin-top:20px;
  padding:15px 25px;
  background:#ff0000;
  border-radius:10px;
  color:white;
  text-decoration:none;
  font-weight:bold;
  box-shadow:0 0 10px red;
}

section {
  padding:50px 20px;
  max-width:1100px;
  margin:auto;
}

.cards {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:25px;
}

.card {
  background:#330000;
  padding:25px;
  border-radius:15px;
  text-align:center;
  box-shadow:0 0 20px rgba(255,0,0,0.4);
  transition:0.3s;
}

.card:hover {
  transform:scale(1.05);
  box-shadow:0 0 25px red;
}

.price {
  color:#ff4d4d;
  font-size:26px;
  margin:10px 0;
}

.urgency {
  background:#ff0000;
  text-align:center;
  padding:15px;
  font-weight:bold;
  animation:pulse 1.5s infinite;
}

@keyframes pulse {
  0% {opacity:1}
  50% {opacity:0.5}
  100% {opacity:1}
}

.testimonials {
  display:grid;
  gap:20px;
}

.testimonial {
  background:#220000;
  padding:20px;
  border-radius:10px;
  box-shadow:0 0 10px red;
}

footer {
  background:#000;
  text-align:center;
  padding:20px;
}

.whatsapp-float {
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25D366;
  color:white;
  padding:15px;
  border-radius:50%;
  font-size:20px;
  text-decoration:none;
  box-shadow:0 0 10px #25D366;
}
</style>
</head>

<body>

<header>
  <h1>🔮 Tarot Espiritual 🔮</h1>
  <p>Respostas rápidas e precisas para sua vida</p>
</header>

<div class="urgency">⚠️ ATENDIMENTO LIMITADO HOJE - GARANTA SUA CONSULTA AGORA ⚠️</div>

<div class="hero">
  <h2>Descubra seu destino no amor, dinheiro e espiritualidade</h2>
  <a class="btn" href="https://wa.me/554899396297">Chamar no WhatsApp</a>
</div>

<section>
<h2>Consultas</h2>
<div class="cards">

<div class="card">
<h3>Consulta Completa</h3>
<p>Leitura detalhada da sua vida</p>
<div class="price">R$ 49,90</div>
<a class="btn" href="https://wa.me/554899396297">Quero agora</a>
</div>

<div class="card">
<h3>3 Perguntas</h3>
<p>Respostas diretas</p>
<div class="price">R$ 15,00</div>
<a class="btn" href="https://wa.me/5548996586761">Fazer perguntas</a>
</div>

</div>
</section>

<section>
<h2>Trabalhos Espirituais</h2>
<div class="cards">

<div class="card">
<h3>Adoçamento</h3>
<div class="price">R$ 109,90</div>
</div>

<div class="card">
<h3>Amarração</h3>
<div class="price">R$ 399,90</div>
</div>

<div class="card">
<h3>Abertura de Caminhos</h3>
<div class="price">R$ 299,90</div>
</div>

<div class="card">
<h3>Outros Trabalhos</h3>
<p>Consultar no WhatsApp</p>
</div>

</div>
</section>

<section>
<h2>Depoimentos</h2>
<div class="testimonials">

<div class="testimonial">"Minha vida mudou depois da consulta! Muito certeiro."</div>
<div class="testimonial">"Voltei com meu amor graças ao trabalho espiritual."</div>
<div class="testimonial">"Recomendo demais, atendimento rápido e verdadeiro."</div>

</div>
</section>

<section>
<h2>Contato</h2>
<p>📱 +55 48 9939-6297</p>
<p>📱 +55 48 99658-6761</p>
</section>

<footer>
<p>© 2026 Tarot Espiritual</p>
</footer>

<a class="whatsapp-float" href="https://wa.me/554899396297">💬</a>

</body>
</html>
