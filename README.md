<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Purple Tech - Animado</title>
    <style>
        /* Estilização CSS */
        :root {
            --bg-dark: #0f0c29;
            --accent-purple: #a445ed;
            --deep-purple: #6a3093;
            --text-light: #e0e0e0;
            --glass: rgba(255, 255, 255, 0.05);
            --glass-hover: rgba(164, 69, 237, 0.1);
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
            position: relative; /* Necessário para as partículas */
            cursor: none; /* Esconde o cursor padrão */
        }

        /* Cursor Personalizado */
        .custom-cursor {
            width: 25px;
            height: 25px;
            border-radius: 50%;
            border: 2px solid var(--accent-purple);
            position: fixed;
            pointer-events: none; /* Garante que o cursor não interfira com cliques */
            transform: translate(-50%, -50%);
            transition: transform 0.1s ease-out, background-color 0.1s ease-out;
            z-index: 9999;
            mix-blend-mode: difference; /* Para que seja visível em qualquer fundo */
        }

        /* Partículas de Fundo */
        .particles-js {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: -1; /* Fica atrás do conteúdo */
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
            opacity: 0; /* Começa invisível para animação */
            transform: translateY(-50px); /* Começa acima para animação */
            animation: slideInFromTop 1s forwards;
            animation-delay: 0.5s;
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

        .nav-links li a {
            color: var(--text-light);
            text-decoration: none;
            position: relative;
        }

        .nav-links li a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--accent-purple);
            transition: width 0.3s ease-out;
        }

        .nav-links li a:hover::after {
            width: 100%;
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
            opacity: 0;
            transform: translateY(20px);
            animation: fadeIn 1.5s forwards;
            animation-delay: 1.5s;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
            margin-bottom: 30px;
            color: #bbb;
            opacity: 0;
            transform: translateY(20px);
            animation: fadeIn 1.5s forwards;
            animation-delay: 2s;
        }

        .btn {
            padding: 15px 40px;
            background: linear-gradient(to right, var(--accent-purple), #d4145a);
            color: white;
            border: none;
            border-radius: 30px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.4s, box-shadow 0.4s, background 0.4s
