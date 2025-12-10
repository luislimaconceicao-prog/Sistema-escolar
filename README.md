<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prática - Sistema Escolar</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #0d0d2e;
        display: flex;
        height: 100vh;
    }

    /* Lado esquerdo */
    .sidebar {
        width: 35%;
        background: linear-gradient(180deg, #003b64, #0b163e);
        color: #b8f2ff;
        display: flex;
        justify-content: center;
        align-items: center;
        border-right: 5px solid #00b5c8;
    }

    .sidebar img {
        width: 180px;
        opacity: 0.8;
    }

    /* Conteúdo principal */
    .content {
        width: 65%;
        background: #ffffff;
        padding: 60px 80px;
        box-sizing: border-box;
    }

    h1 {
        font-size: 28px;
        margin-bottom: 20px;
        color: #1a1a1a;
    }

    p {
        font-size: 18px;
        line-height: 1.5;
    }

    .exemplo {
        margin-top: 40px;
        font-size: 18px;
        color: #555;
        line-height: 1.6;
    }
</style>

</head>
<body>

    <div class="sidebar">
        <!-- Ícone ilustrativo -->
        <img src="https://cdn-icons-png.flaticon.com/512/2920/2920277.png" alt="Computador">
    </div>

    <div class="content">
        <h1>Práticas</h1>

        <p><strong>Atividade 01</strong> – Simulando um sistema escolar, crie um algoritmo em Java que receba do
