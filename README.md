# site_moda
Site moda
📂 site-moda/
│
├── index.html
├── sobre.html
└── style.css


========================
index.html
========================
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Página Inicial - Moda Local</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>MODA LOCAL</h1>
    <nav>
      <a href="index.html">Home</a> |
      <a href="sobre.html">Sobre</a>
    </nav>
  </header>

  <main>
    <h2>Bem-vindo à Moda Local</h2>
    <p>Descubra nossas coleções exclusivas e editoriais de moda.</p>
  </main>

  <footer>
    <p>&copy; 2026 Moda Local</p>
  </footer>
</body>
</html>


========================
sobre.html
========================
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sobre Nós - Moda Local</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>MODA LOCAL</h1>
    <nav>
      <a href="index.html">Home</a> |
      <a href="sobre.html">Sobre</a>
    </nav>
  </header>

  <main>
    <h2>Sobre a Empresa</h2>
    <p>Somos apaixonados por moda e estilo. Definindo a silhueta de amanhã: preciso, ousado e inesquecível.</p>
  </main>

  <footer>
    <p>&copy; 2026 Moda Local</p>
  </footer>
</body>
</html>


========================
style.css
========================
/* Estilos globais */
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f9f9f9;
  color: #333;
}

header {
  background-color: #8B0000; /* darkred */
  color: white;
  padding: 15px;
  text-align: center;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 0 10px;
}

nav a:hover {
  text-decoration: underline;
}

h1 {
  color: darkred;
  text-align: center;
  font-family: Arial, sans-serif;
}

h2 {
  font-family: 'Playfair Display', serif;
  text-align: center;
  margin-top: 20px;
}

p {
  font-size: 18px;
  text-align: center;
  margin: 20px;
}

footer {
  background-color: #222;
  color: white;
  text-align: center;
  padding: 10px;
  margin-top: 30px;
}
