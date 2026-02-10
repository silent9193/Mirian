# Mirian
Para mi uvita 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para Ti ❤️</title>

<style>
body {
  margin: 0;
  background: #fff0f5;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

/* CORAZÓN PRINCIPAL */
#heart {
  width: 60px;
  height: 60px;
  background: red;
  position: relative;
  transform: rotate(-45deg);
  animation: grow 12s forwards;
  z-index: 2;
}

#heart::before,
#heart::after {
  content: "";
  width: 60px;
  height: 60px;
  background: red;
  border-radius: 50%;
  position: absolute;
}

#heart::before {
  top: -30px;
  left: 0;
}

#heart::after {
  left: 30px;
  top: 0;
}

@keyframes grow {
  to {
    transform: rotate(-45deg) scale(3);
  }
}

/* TEXTO */
.text {
  margin-top: 25px;
  font-size: 1.3rem;
  color: #8b0000;
  opacity: 0;
  transition: opacity 1s;
  text-align: center;
  z-index: 2;
}

/* ÁRBOL */
.tree {
  display: none;
  font-size: 2rem;
  margin-top: 20px;
  z-index: 2;
}

/* CORAZONES CAYENDO */
.falling-heart {
  position: absolute;
  color: rgba(255,0,0,0.6);
  font-size: 20px;
  animation: fall linear infinite;
}

@keyframes fall {
  0% {
    transform: translateY(-10vh);
    opacity: 1;
  }
  100% {
    transform: translateY(110vh);
    opacity: 0;
  }
}
</style>
</head>

<body>

<script>
const nombre = "Mirian";
</script>

<div id="heart"></div>

<div id="text1" class="text">Primero que nada, buenas tardes</div>
<div id="text2" class="text">Segundo, ¿a qué Caracas?</div>
<div id="text3" class="text">Tercero, como ta muchachos, yo a ustedes los veo muy bien</div>

<div id="text4" class="text">
<span id="nombre"></span>, te conocí hace <b>365 días</b><br>
y sigo contando hasta el día de hoy ❤️
</div>

<div id="text5" class="text">
Desde que llegaste, todo floreció,<br>
como este corazón que creció por ti 💖
</div>

<div id="tree" class="tree">
🌳❤️❤️❤️<br>
❤️❤️❤️❤️❤️<br>
❤️❤️❤️❤️❤️❤️<br>
&nbsp;&nbsp;&nbsp;❤️❤️❤️<br>
&nbsp;&nbsp;&nbsp;&nbsp;🌳
</div>

<script>
document.getElementById("nombre").innerText = nombre;

setTimeout(() => text1.style.opacity = 1, 2000);
setTimeout(() => text2.style.opacity = 1, 4500);
setTimeout(() => text3.style.opacity = 1, 7000);
setTimeout(() => text4.style.opacity = 1, 10000);
setTimeout(() => text5.style.opacity = 1, 12500);
setTimeout(() => tree.style.display = "block", 15000);

// Corazones cayendo
function crearCorazon() {
  const heart = document.createElement("div");
  heart.classList.add("falling-heart");
  heart.innerHTML = "❤️";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.animationDuration = (3 + Math.random() * 4) + "s";
  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 7000);
}

setInterval(crearCorazon, 300);
</script>

</body>
</html>
