<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Générateur Rose de Nuit</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      background: linear-gradient(to bottom, #0f0f0f, #1a1a1a);
      font-family: 'Segoe UI', sans-serif;
      color: #f8f8f8;
      margin: 0;
      padding: 2em;
      text-align: center;
    }
    h1 {
      color: #ff3c8d;
      text-shadow: 0 0 8px #ff3c8d;
    }
    textarea, select, button {
      width: 100%;
      max-width: 600px;
      margin: 1em auto;
      padding: 1em;
      font-size: 1em;
      border-radius: 8px;
      border: none;
      display: block;
    }
    textarea {
      resize: vertical;
      min-height: 100px;
    }
    select {
      background: #292929;
      color: #fff;
    }
    button {
      background: #ff3c8d;
      color: white;
      font-weight: bold;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #d82d73;
    }
    .result {
      background: #191919;
      border-left: 5px solid #ff3c8d;
      padding: 1em;
      margin-top: 2em;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
      white-space: pre-wrap;
    }
    footer {
      margin-top: 3em;
      color: #666;
      font-size: 0.9em;
    }
  </style>
</head>
<body>

  <h1>🌒 Générateur "Rose de Nuit"</h1>
  <p>Transforme ton message en langage codé mystique façon Fortnite.</p>

  <textarea id="inputMessage" placeholder="Ex : Rejoins-moi à 22h dans la cachette."></textarea>

  <select id="messageType">
    <option value="rendezvous">🔐 Rendez-vous</option>
    <option value="danger">⚠️ Danger</option>
    <option value="amour">💗 Attachement</option>
    <option value="attaque">🗡️ Attaque</option>
    <option value="fuite">🌫️ Fuite</option>
  </select>

  <button onclick="generateMessage()">Générer le message codé</button>

  <div class="result" id="codedMessage"></div>

  <footer>Créé avec 🌹 par ton générateur "Rose de Nuit"</footer>

  <script>
    function generateMessage() {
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
        "allié": "la lame jumelle",
        "aide": "le chuchote

