<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Te amo, mi Luz</title>
<style>
  body { margin: 0; background: #120624; color: #fff; font-family: sans-serif; overflow: hidden; }
  h1 { position: fixed; top: 5%; width: 100%; text-align: center; color: #f3c6ff; z-index: 2; }
  #palabras { position: fixed; inset: 70px 12px 95px; overflow-y: auto; display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; align-content: flex-start; }
  span { padding: 4px 10px; border-radius: 999px; background: rgba(157,78,221,0.28); color: #e0aaff; font-size: 0.9rem; }
  .audio-box { position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%); background: rgba(25,10,50,0.9); padding: 10px 14px; border-radius: 16px; z-index: 3; }
</style>
</head>
<body>
<h1>Te amo, mi Luz</h1>
<div id="palabras"></div>
<div class="audio-box"><audio controls src="cancion.mp3"></audio></div>
<script>
const lista = [
  "Te amo","Mi Luz","Hermosa","Preciosa","Mi vida","Dulce","Única","Mi cielo","Encanto","Radiante",
  "Amor","Ternura","Estrella","Linda","Adorada","Mi paz","Maravilla","Corazón","Brillante","Mi todo",
  "Sueño","Belleza","Infinita","Alegría","Cielito","Tesoro","Cariño","Pura luz","Reina","Princesa",
  "Sol","Destino","Eterna","Divina","Mi lugar","Magia","Calma","Fuerza","Risa","Mirada",
  "Voz","Abrigo","Fiel","Noble","Tierna","Sencilla","Pura","Bella","Ángel","Vida mía",
  "Luz","Pasión","Deseo","Encanto","Fascinante","Suave","Firme","Leal","Dulzura","Encantadora",
  "Gloria","Tesoro mío","Cielo","Aurora","Brillo","Encender","Gracia","Delicia","Suerte","Milagro",
  "Compañía","Hogar","Refugio","Verdad","Sentir","Latido","Alma","Caricia","Nube","Estelar",
  "Aroma","Melodía","Poesía","Ternura mía","Sol de luz","Mi niña","Prenda","Joyita","Chula","Bonita",
  "Encanto puro","Mi amor","Por siempre","Juntos","Felicidad","Eres tú","Mi norte","Amor eterno","Luz mía","Te adoro"
];
document.getElementById("palabras").innerHTML = lista.map(p => `<span>${p}</span>`).join("");
</script>
</body>
</html>


<audio id="audio" preload="metadata" src="audio/cancion.mp3"></audio>
