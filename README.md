[index.html](https://github.com/user-attachments/files/23836618/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Workshape Coworking</title>
  <style>
    * { box-sizing: border-box; }

    html, body {
      height: 100%;
      margin: 0;
      display: flex;
      flex-direction: column;
      font-family: 'Segoe UI', Arial, sans-serif;
      background-color: #95ABC2;
      overflow-x: hidden;
    }

    /* Pantalla de bienvenida */
    .container {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      text-align: center;
      position: absolute;
      width: 100%;
      top: 0;
      left: 0;
      z-index: 10;
      background-color: #95ABC2;
      transition: opacity 1s ease, transform 1s ease;
      animation: fadeIn 1s ease-in;
    }

    .container h1 {
      font-size: 3em;
      color: #223952;
      animation: slideInDown 1s ease-out;
    }

    .container p {
      font-size: 1.2em;
      color: #ffffff;
      animation: fadeIn 2s ease-in 1s forwards;
      opacity: 0;
    }

    .fade-out {
      opacity: 0;
      transform: translateY(-50px);
      pointer-events: none;
    }

    .bubbles {
      position: absolute;
      bottom: 0;
      width: 100%;
      display: flex;
      justify-content: space-around;
      pointer-events: none;
      z-index: 5;
    }

    .bubble {
      width: 60px;
      height: 60px;
      background-color: #223952;
      border-radius: 50%;
      opacity: 0.8;
      animation: floatUp 8s infinite ease-in;
    }

    .bubble:nth-child(2) { animation-delay: 2s; background-color: #334F6B; }
    .bubble:nth-child(3) { animation-delay: 4s; background-color: #2A3E5B; }

    @keyframes slideInDown {
      from { transform: translateY(-50px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    @keyframes fadeIn { to { opacity: 1; } }
    @keyframes floatUp {
      0% { transform: translateY(0); opacity: 0.7; }
      50% { transform: translateY(-300px); opacity: 1; }
      100% { transform: translateY(-600px); opacity: 0; }
    }

    /* Contenido principal */
    .main-content {
      flex: 1;
      opacity: 0;
      transform: translateY(50px);
      transition: opacity 1s ease, transform 1s ease;
      padding-bottom: 100px;
    }

    .main-content.show {
      opacity: 1;
      transform: translateY(0);
    }

    header {
      background-color: #223952;
      color: white;
      padding: 20px;
      text-align: center;
    }
    
    .logo-header {
      max-width: 250px;
      height: auto;
      margin-bottom: 10px;
    }

    .visually-hidden {
      position: absolute;
      width: 1px;
      height: 1px;
      padding: 0;
      margin: -1px;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
      white-space: nowrap;
      border-width: 0;
    }

    nav {
      background-color: #334F6B;
      padding: 10px;
      text-align: center;
    }

    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s;
      cursor: pointer;
    }

    nav a:hover {
      color: #BFCFE0;
    }

    section {
      padding: 40px;
      max-width: 900px;
      margin: 0 auto;
      background-color: #BFCFE0;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.05);
    }

    section h2 {
      color: #223952;
      margin-bottom: 20px;
      text-align: center;
    }

    section p {
      font-size: 1.05em;
      color: #223952;
      line-height: 1.6;
      text-align: justify;
    }

    section ul {
      list-style: none;
      padding: 0;
      font-size: 1.05em;
      color: #223952;
    }

    section ul li {
      margin: 10px 0;
    }

    .btn-volver {
      display: inline-block;
      margin-top: 30px;
      background-color: #223952;
      color: white;
      padding: 10px 20px;
      border-radius: 5px;
      text-decoration: none;
      cursor: pointer;
      border: none;
    }

    .btn-volver:hover {
      background-color: #334F6B;
    }

    footer {
      background-color: #223952;
      text-align: center;
      padding: 20px;
      font-size: 14px;
      color: white;
      position: fixed;
      bottom: 0;
      left: 0;
      width: 100%;
      z-index: 100;
    }

    .hidden { display: none; }

    /* Equipo */
    #equipo {
      background-color: #BFCFE0;
      text-align: center;
    }

    .team-container {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 30px;
      max-width: 900px;
      margin: 0 auto;
    }

    .team-member {
      background: white;
      border-radius: 10px;
      padding: 20px;
      width: 180px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s ease;
    }

    .team-member:hover {
      transform: translateY(-10px);
      box-shadow: 0 8px 16px rgba(0,0,0,0.2);
    }

    .team-member img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      margin-bottom: 15px;
      border: 3px solid #223952;
    }

    .video-container {
      position: relative;
      padding-bottom: 56.25%;
      height: 0;
      overflow: hidden;
      margin-top: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .video-container iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }
  </style>
</head>
<body>

  <div class="container" id="welcome">
    <h1>¡Bienvenido a Workshape!</h1>
    <p>El espacio donde tus ideas toman forma.</p>
  </div>

  <div class="bubbles" id="bubbles">
    <div class="bubble"></div>
    <div class="bubble"></div>
    <div class="bubble"></div>
  </div>

  <div class="main-content" id="mainContent" aria-live="polite">
    <header>
            <h1 class="visually-hidden">Workshape Coworking</h1>
      <p>Tu espacio para crear, conectar y crecer</p>
    </header>

    <nav>
      <a href="#" data-section="nosotros">Nosotros</a>
      <a href="#" data-section="informacion-servicio">Información de Servicio</a>
      <a href="#" data-section="precios">Precios</a>
      <a href="#" data-section="contacto">Contacto</a>
      <a href="#" data-section="equipo">Equipo</a>
    </nav>

    <section id="inicio">
      <h2>Bienvenido a Workshape</h2>
      <p>
        El espacio donde tus ideas toman forma.<br>
        En <strong>Workshape</strong> creemos que el trabajo es más inspirador cuando se comparte.
        Diseñamos un entorno flexible, moderno y colaborativo donde profesionales, emprendedores y equipos pueden desarrollar sus ideas con total libertad.
      </p>

      <div style="display: flex; justify-content: center; margin: 30px 0;">
        <video controls style="width: 80%; max-width: 900px; height: 500px; object-fit: cover; border-radius: 10px;">
          <source src="video.mp4" type="video/mp4">
          Tu navegador no soporta el elemento de video.
        </video>
      </div>
    </section>

    <!-- ========================= -->
    <!--   APARTADO NOSOTROS       -->
    <!-- ========================= -->

    <section id="nosotros" class="hidden">
      <h2>Sobre Nosotros</h2>

      <p><strong>Workshape</strong><br>
      El espacio donde tus ideas toman forma.</p>

      <p>En Workshape te ofrecemos un entorno moderno y profesional con todo lo que necesitas para trabajar al máximo: internet de alta velocidad, equipos listos para usar, mobiliario cómodo y salas de reuniones que puedes reservar con anticipación según tus necesidades.</p>

      <p>¿Vienes con tu propio equipo? Conéctate sin complicaciones y disfruta de un ambiente colaborativo, flexible y enfocado en la productividad.<br>
      Tu espacio de trabajo, cuando lo necesites.</p>

 <!-- DOS IMÁGENES LADO A LADO -->
      <div style="
        display: flex;
        justify-content: center;
        gap: 20px;
        margin-bottom: 30px;
        flex-wrap: wrap;
      ">
        <img src="imagen1.png" alt="Imagen 1 Workshape" style="width: 45%; min-width: 250px; border-radius: 10px;">
        <img src="imagen2.png" alt="Imagen 2 Workshape" style="width: 45%; min-width: 250px; border-radius: 10px;">
      </div>
      <h3>Sobre Nosotros</h3>

      <p>Somos un grupo unidos por la pasión, la creatividad y las ganas de dejar huella. Nos motiva trabajar juntos, aprender unos de otros y apoyarnos para enfrentar cualquier desafío.</p>

      <p>Cada uno de nosotros aporta algo único: ideas frescas, energía, entusiasmo y compromiso. Pero lo que realmente nos define es la unión y la colaboración.</p>

      <button class="btn-volver" onclick="volverInicio()">Volver al inicio</button>
    </section>

    <section id="informacion-servicio" class="hidden">
      <h2>Información de Servicio</h2>
      <p>¡Descubre tu nuevo espacio de trabajo ideal!</p>

      <ul>
        <li><strong>Flexibilidad total</strong> - Renta por horas, día o semana según tus necesidades.</li>
        <li><strong>Ambiente inspirador</strong> - Espacios modernos que estimulan tu creatividad.</li>
        <li><strong>Soporte técnico</strong> - Asesoramiento en hardware incluido.</li>
        <li><strong>Horarios amplios</strong> - Abierto de 8 AM a 8 PM.</li>
        <br>
        <li><strong>Puestos de trabajo compartidos</strong> - Espacios cómodos y flexibles donde podés trabajar a tu ritmo, con buena conexión, ambiente moderno y una comunidad activa que impulsa la creatividad.</li>
        <li><strong>Oficinas privadas</strong> - Espacios exclusivos y totalmente equipados que ofrecen privacidad, comodidad y un ambiente profesional ideal para equipos o profesionales que necesitan trabajar sin distracciones.</li>
        <li><strong>Salas de reuniones</strong> - Ambientes equipados y profesionales, ideales para presentar proyectos, realizar reuniones con clientes o trabajar en equipo con total comodidad y privacidad.</li>
        <li><strong>Internet de alta velocidad</strong> - Conexión estable y rápida para trabajar sin interrupciones, ideal para videollamadas, carga de archivos y tareas que requieren máximo rendimiento.</li>
      </ul>

      <button class="btn-volver" onclick="volverInicio()">Volver al inicio</button>
    </section>

    <section id="precios" class="hidden">
      <h2>Planes y Precios</h2>
      <p><strong>Plan Mínimo:</strong> $15.000 / 4 horas</p>
      <p><strong>Plan Diario:</strong> $30.000 / día</p>
      <p><strong>Plan Mensual:</strong> desde $120.000 / mes</p>
      <button class="btn-volver" onclick="volverInicio()">Volver al inicio</button>
    </section>

    <section id="contacto" class="hidden">
      <h2>Contacto</h2>
      <p>📞 <strong>3574-432983</strong></p>
      <p>📧 <a href="mailto:Workshape2025@gmail.com" style="color:#223952;">Workshape2025@gmail.com</a></p>
      <p>📸 <strong>Instagram:</strong> <a href="https://www.instagram.com/Workshape.ok" target="_blank" style="color:#223952;">@Workshape.ok</a></p>
      <p>📅 <strong>Reservas:</strong> <a href="https://calendar.app.google/HkZ6tCgE3s4vhwCQ6" target="_blank" style="color:#223952;">Reserva tu espacio aquí</a></p>
      <button class="btn-volver" onclick="volverInicio()">Volver al inicio</button>
    </section>

    <section id="equipo" class="hidden">
      <h2>Conoce a Nuestro Equipo</h2>
      <div class="team-container">
        <div class="team-member">
          <img src="Foto-Pasaporte-1.png" alt="Zoe Victoria Pérez Botta">
          <h3>Zoe Victoria Pérez Botta</h3>
          <p>Marketing Contenido Digital Cofundadora</p>
        </div>
        <div class="team-member">
          <img src="Foto-Pasaporte-2.png" alt="Pablo Ezequiel Navarro Rojas">
          <h3>Pablo Ezequiel Navarro Rojas</h3>
          <p>Atención al cliente Inspector Cofundador</p>
        </div>
        <div class="team-member">
          <img src="Foto-Pasaporte-3.png" alt="Ángel Antorio Jacobo Arrieta">
          <h3>Ángel Antorio Jacobo Arrieta</h3>
          <p>Gerente General Asesoramiento Gestión Contable Cofundador</p>
        </div>
        <div class="team-member">
          <img src="Foto-Pasaporte-4.png" alt="Leonardo S. Ficetti">
          <h3>Leonardo S. Ficetti</h3>
          <p>Técnico de soporte Mantenimiento Informático Diseñador Cofundador</p>
        </div>
      </div>
      <button class="btn-volver" onclick="volverInicio()">Volver al inicio</button>
    </section>

    <footer>
      &copy; 2025 Workshape - Todos los derechos reservados
    </footer>
  </div>

  <script>
    const welcome = document.getElementById('welcome');
    const bubbles = document.getElementById('bubbles');
    const mainContent = document.getElementById('mainContent');

    setTimeout(() => {
      welcome.classList.add('fade-out');
      bubbles.style.display = 'none';
      mainContent.classList.add('show');
    }, 4000);

    document.querySelectorAll('nav a').forEach(link => {
      link.addEventListener('click', e => {
        e.preventDefault();
        const sectionId = e.target.getAttribute('data-section');
        mostrarSeccion(sectionId);
      });
    });

    function mostrarSeccion(id) {
      document.querySelectorAll('section').forEach(sec => sec.classList.add('hidden'));
      document.getElementById(id).classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function volverInicio() {
      mostrarSeccion('inicio');
    }
  </script>

</body>
</html>

