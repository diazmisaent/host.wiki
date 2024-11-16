# <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gente Mía Studios</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f9;
            color: #333;
        }
        header {
            background-color: #007BFF;
            color: white;
            padding: 10px 20px;
            text-align: center;
        }
        nav {
            background-color: #333;
            overflow: hidden;
        }
        nav a {
            color: white;
            padding: 14px 20px;
            text-decoration: none;
            float: left;
            display: block;
        }
        nav a:hover {
            background-color: #575757;
        }
        section {
            padding: 20px;
            margin: 10px;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px 0;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        .video-container {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
        }
        .video-container iframe {
            width: 45%;
            height: 300px;
            margin: 10px 0;
        }
    </style>
</head>
<body>

    <!-- Encabezado -->
    <header>
        <h1>Gente Mía Studios</h1>
        <p>El mundo del gaming, tutoriales y transmisiones en vivo</p>
    </header>

    <!-- Barra de navegación -->
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#contactos">Contactos</a>
        <a href="#blog">Blog</a>
        <a href="#videos">Videos</a>
    </nav>

    <!-- Sección de Inicio -->
    <section id="inicio">
        <h2>Bienvenidos a Gente Mía Studios</h2>
        <p>En Gente Mía Studios, compartimos nuestra pasión por los videojuegos, tutoriales, y transmisiones en vivo. ¡Acompáñanos en esta aventura!</p>
    </section>

    <!-- Sección de Contactos -->
    <section id="contactos">
        <h2>Contacto</h2>
        <p>Si tienes alguna pregunta o quieres colaborar con nosotros, no dudes en ponerte en contacto:</p>
        <p><strong>Email:</strong> contacto@gentemiastudios.com</p>
        <p><strong>Redes Sociales:</strong> @gentemiastudios</p>
    </section>

    <!-- Sección de Blog -->
    <section id="blog">
        <h2>Blog</h2>
        <p>En nuestro blog encontrarás artículos sobre videojuegos, análisis, tutoriales y mucho más.</p>
        <ul>
            <li><a href="#">Cómo mejorar en tu juego favorito</a></li>
            <li><a href="#">Trucos y consejos para principiantes</a></li>
            <li><a href="#">Lo mejor de la temporada de videojuegos 2024</a></li>
        </ul>
    </section>

    <!-- Sección de Videos -->
    <section id="videos">
        <h2>Videos</h2>
        <p>Mira nuestras transmisiones en vivo y videos más recientes:</p>
        <div class="video-container">
            <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allowfullscreen></iframe>
            <iframe src="https://www.youtube.com/embed/tgbNymZ7vqY" frameborder="0" allowfullscreen></iframe>
        </div>
    </section>

    <!-- Pie de página -->
    <footer>
        <p>&copy; 2024 Gente Mía Studios. Todos los derechos reservados.</p>
    </footer>

</body>
</html>
