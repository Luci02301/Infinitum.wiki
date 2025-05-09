<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Infinitum - Internet de Alta Velocidad</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Roboto', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
      color: #333;
    }
    header {
      background-color: #0061a8;
      color: #fff;
      padding: 2rem;
      text-align: center;
    }
    nav {
      background-color: #004d80;
      text-align: center;
      padding: 1rem;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    section {
      max-width: 1000px;
      margin: 2rem auto;
      background-color: #fff;
      padding: 2rem;
      border-radius: 10px;
      box-shadow: 0 0 15px rgba(0, 0, 0, 0.1);
    }
    h2 {
      color: #0061a8;
    }
    .cta {
      background-color: #d0ebff;
      padding: 1rem;
      text-align: center;
      font-size: 1.2rem;
      margin-top: 2rem;
      border-left: 6px solid #0061a8;
    }
    img {
      width: 100%;
      border-radius: 10px;
      margin: 1rem 0;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 1rem;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 12px;
      text-align: center;
    }
    th {
      background-color: #0061a8;
      color: white;
    }
    footer {
      background-color: #004d80;
      color: white;
      text-align: center;
      padding: 1rem;
    }
    .contacto label {
      display: block;
      margin-top: 1rem;
    }
    .contacto input, .contacto textarea {
      width: 100%;
      padding: 0.5rem;
      margin-top: 0.5rem;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    .contacto button {
      margin-top: 1rem;
      padding: 0.7rem 1.5rem;
      background-color: #0061a8;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    ul.ciudades {
      list-style: square;
      margin-top: 1rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>Infinitum</h1>
    <p>El Internet de alta velocidad que conecta tu mundo.</p>
  </header>

  <nav>
    <a href="#descripcion">Descripción</a>
    <a href="#precios">Planes</a>
    <a href="#contacto">Contacto</a>
  </nav>

  <section id="descripcion">
    <h2>¿Qué es Infinitum?</h2>
    <p><strong>Infinitum</strong> es el servicio de internet de Telmex que ofrece conexión rápida, segura y confiable a millones de hogares y negocios en México. Gracias a su cobertura nacional y tecnología avanzada, Infinitum se adapta a tus necesidades, ya sea para trabajar, estudiar o disfrutar del entretenimiento digital.</p>
    <img src="https://www.telmex.com/mx/personas/images/planes/infinitum.png" alt="Infinitum Telmex">
    <h3>Beneficios principales:</h3>
    <ul>
      <li>Velocidades desde 50 hasta 1000 Mbps.</li>
      <li>Incluye Claro Video y antivirus sin costo adicional.</li>
      <li>Soporte técnico las 24 horas.</li>
      <li>Instalación rápida y atención profesional.</li>
      <li>Excelente relación calidad-precio.</li>
    </ul>
  </section>

  <section class="cta">
    <strong>¡Contrata hoy Infinitum y experimenta la velocidad que tu vida digital necesita!</strong>
  </section>

  <section id="precios">
    <h2>Planes y Precios</h2>
    <table>
      <thead>
        <tr>
          <th>Velocidad</th>
          <th>Precio mensual</th>
          <th>Incluye</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>50 Mbps</td>
          <td>$349 MXN</td>
          <td>Claro Video, llamadas ilimitadas, módem incluido</td>
        </tr>
        <tr>
          <td>100 Mbps</td>
          <td>$449 MXN</td>
          <td>Todo lo anterior + Antivirus McAfee</td>
        </tr>
        <tr>
          <td>200 Mbps</td>
          <td>$579 MXN</td>
          <td>Soporte prioritario + Módem WiFi 6</td>
        </tr>
        <tr>
          <td>500 Mbps</td>
          <td>$799 MXN</td>
          <td>Conexión estable para múltiples dispositivos</td>
        </tr>
        <tr>
          <td>1000 Mbps</td>
          <td>$999 MXN</td>
          <td>Ideal para gamers y streaming en 4K</td>
        </tr>
      </tbody>
    </table>
  </section>

  <section id="contacto">
    <h2>Contacto</h2>
    <div class="contacto">
      <p>¿Tienes dudas o deseas contratar el servicio? Escríbenos:</p>
      <p><strong>Correo:</strong> contacto@infinitum.com.mx</p>
      <form>
        <label>Nombre:<input type="text" name="nombre" required></label>
        <label>Correo electrónico:<input type="email" name="correo" required></label>
        <label>Mensaje:<textarea name="mensaje" rows="4" required></textarea></label>
        <button type="submit">Enviar</button>
      </form>
    </div>
    <h3>Centros de Atención en Baja California</h3>
    <ul class="ciudades">
      <li><strong>Tijuana:</strong> Blvd. Agua Caliente 12345, Col. Centro</li>
      <li><strong>Mexicali:</strong> Av. Reforma 234, Col. Nueva</li>
      <li><strong>Ensenada:</strong> Calle Primera #456, Zona Centro</li>
      <li><strong>Rosarito:</strong> Carretera Libre Tijuana-Ensenada Km 28.5</li>
      <li><strong>Tecate:</strong> Av. Juárez #89, Col. Benito Juárez</li>
    </ul>
  </section>

  <footer>
    <p>&copy; 2025 Infinitum - Telmex. Todos los derechos reservados.</p>
    <p>Visita <a href="https://www.telmex.com" style="color: #fff; text-decoration: underline;">www.telmex.com</a> para más información.</p>
  </footer>
</body>
</html>
