<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Purple Tech</title>
    <style>
        /* Estilização CSS */
        :root {
            --bg-dark: #0f0c29;
            --accent-purple: #a445ed;
            --deep-purple: #6a3093;
            --text-light: #e0e0e0;
            --glass: rgba(255, 255, 255, 0.05);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #000000, #1a0a2e, #000000);
            background-attachment: fixed;
            color: var(--text-light);
            overflow-x: hidden;
        }

        /* Navbar */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            z-index: 1000;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            background: linear-gradient(to right, #a445ed, #d4145a);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .nav-links {
            list-style: none;
            display: flex;
        }

        .nav-links li {
            margin-left: 30px;
            cursor: pointer;
            transition: 0.3s;
        }

        .nav-links li:hover {
            color: var(--accent-purple);
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 20px;
            animation: fadeIn 1.5s ease-out;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
            margin-bottom: 30px;
            color: #bbb;
        }

        .btn {
            padding: 12px 30px;
            background: var(--accent-purple);
            color: white;
            border: none;
            border-radius: 25px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            text-transform: uppercase;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(164, 69, 237, 0.4);
        }

        /* Grid de Cards */
        .container {
            padding: 100px 10%;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .card {
            background: var(--glass);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(5px);
            transition: 0.4s;
            text-align: center;
        }

        .card:hover {
            border-color: var(--accent-purple);
            background: rgba(164, 69, 237, 0.1);
            transform: scale(1.05);
        }

        .card h3 {
            margin-bottom: 15px;
            color: var(--accent-purple);
        }

        /* Animações */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 40px;
            font-size: 0.9rem;
            border-top: 1px solid var(--glass);
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">PURPLE.IO</div>
        <ul class="nav-links">
            <li>Início</li>
            <li>Recursos</li>
            <li>Sobre</li>
            <li>Contato</li>
        </ul>
    </nav>

    <section class="hero">
        <h1>O Futuro é <span style="color: var(--accent-purple);">Roxo</span></h1>
        <p>Desenvolvemos interfaces modernas, rápidas e elegantes para elevar sua presença digital.</p>
        <button class="btn" onclick="mostrarAlerta()">Saiba Mais</button>
    </section>

    <div class="container">
        <div class="card">
            <h3>Design Moderno</h3>
            <p>Layouts baseados em tendências de Dark Mode e Glassmorphism.</p>
        </div>
        <div class="card">
            <h3>Performance</h3>
            <p>Otimizado para carregar instantaneamente em qualquer dispositivo.</p>
        </div>
        <div class="card">
            <h3>Interatividade</h3>
            <p>Experiência do usuário fluida com animações suaves.</p>
        </div>
    </div>

    <footer>
        &copy; 2024 Purple.IO - Todos os direitos reservados.
    </footer>

    <script>
        function mostrarAlerta() {
            alert('Bem-vindo ao tema Dark Purple! Este é um exemplo de interatividade básica.');
        }

        // Efeito de mudança de cor no scroll
        window.onscroll = function() {
            let nav = document.querySelector('nav');
            if (window.pageYOffset > 50) {
                nav.style.background = 'rgba(10, 5, 20, 0.95)';
                nav.style.boxShadow = '0 5px 20px rgba(0,0,0,0.5)';
            } else {
                nav.style.background = 'rgba(0, 0, 0, 0.8)';
                nav.style.boxShadow = 'none';
            }
        };
    </script>
</body>
</html>
