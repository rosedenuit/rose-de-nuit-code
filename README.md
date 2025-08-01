<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Générateur Rose de Nuit</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: #0a0a0a;
      color: #f5f5f5;
      padding: 2em;
    }
    h1 {
      color: #ff3c8d;
      text-shadow: 0 0 10px #ff3c8d;
    }
    textarea, select, button {
      width: 100%;
      margin-top: 1em;
      padding: 1em;
      border-radius: 8px;
      border: none;
      font-size: 1em;
    }
    button {
      background: #ff3c8d;
      color: white;
      cursor: pointer;
      transition: 0.2s;
    }
    button:hover {
      background: #c82e70;
    }
    .result {
      margin-top: 2em;
      background: #1a1a1a;
      padding: 1em;
      border-left: 4px solid #ff3c8d;
    }
  </style>
</head>
<body>
  <h1>🌒 Générateur "Rose de Nuit"</h1>
  <p>Écris ton message et choisis un style. Le générateur le transforme en langage codé mystérieux.</p>

  <textarea id="inputMessage" rows="5" placeholder="Ex : Rejoins-moi à 21h, j'ai une cachette."></textarea>

  <select id="messageType">
    <option value="rendezvous">🔐 Rendez-vous</option>
    <option value="danger">⚠️ Alerte / Danger</option>
    <option value="amour">💗 Amitié / Attachement</option>
    <option value="attaque">🗡️ Plan d'attaque</option>
    <option value="fuite">🌫️ Fuite / Repli</option>
  </select>

  <button onclick="generateCode()">Générer le message codé</button>

  <div class="result" id="codedMessage"></div>

  <script>
    function generateCode() {
      const input = document.getElementById("inputMessage").value.toLowerCase();
      const type = document.getElementById("messageType").value;
      let code = input;

      const dictionnaire = {
        "rejoins-moi": "la lueur dans le dojo",
        "rendez-vous": "le jardin silencieux",
        "cachette": "le sanctuaire d’ombre",
        "danger": "l’œil du masque",
        "ennemi": "l’ombre sans pétales",
        "attaque": "la fleur écarlate",
        "fuite": "la danse des brumes",
        "ami": "la lame jumelle",
        "aide": "le chuchotement d’encre",
        "succès": "la fleur éclose",
        "échec": "l’épine fanée",
        "amour": "le lien des roses",
        "cœur": "le feu sous la neige",
        "nuit": "le voile d’obsidienne"
      };

      for (let mot in dictionnaire) {
        const regex = new RegExp(`\\b${mot}\\b`, 'gi');
        code = code.replace(regex, dictionnaire[mot]);
      }

      const styles = {
        rendezvous: "🌙 Le silence guidera nos pas. ",
        danger: "👁️ L’œil du masque est éveillé. ",
        amour: "🌹 Mon âme danse dans l’ombre. ",
        attaque: "🗡️ Prépare la lame d’argent. ",
        fuite: "🌫️ Le vent cache nos traces. "
      };

      document.getElementById("codedMessage").innerText = styles[type] + code;
    }
  </script>
</body>
</html>
