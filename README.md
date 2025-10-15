# Meu-primeiro-site
A plataforma será um sistema web completo que oferece às ONGs uma presença digital profissional e funcional.
O sistema deve contemplar diferentes tipos de usuários e funcionalidades específicas para cada perfil.

<!DOCTYPE html>
<html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Admin - ONG Esperança Viva</title>
        <link rel="stylesheet" href="style.css">
        </head>
    <body>
        <header>
            <h1>Painel de administrador</h1>
            <nav>
                <button onclick="mostrar('institucional')">Institucional</button>
                <button onclick="mostrar('projetos')">Projetos</button>
                <button onclick="mostrar('metricas')">Métricas</button>
                <button onclick="mostrar('voluntarios')">Voluntários</button>
                <button onclick="mostrar('doacoes')">Doações</button>
                </nav>
        </header>
       
       
        <main>
            <section id="institucional" class="conteudo ativo">
                <h2>Informações Institucionais</h2>
                <textarea placeholder="Missão, visão, valores..."></textarea>
                <button>Salvar</button>
                </section>
           
           
            <section id="projetos" class="conteudo">
                <h2>Projetos</h2>
                <input type="text" placeholder="Nome do projeto">
                <textarea placeholder="Descrição"></textarea>
                <button>Cadastrar Projeto</button>
                <ul id="listaProjetos"></ul>
                </section>
           
           
            <section id="metricas" class="conteudo">
                <h2>Métricas de Engajamento</h2>
                <p>Visitas ao site: <span id="visitas">1200</span></p>
                <p>Novos voluntários: <span id="voluntariosNovos">25</span></p>
                </section>
           
           
            <section id="voluntarios" class="conteudo">
                <h2>Gerenciar Voluntários</h2>
                <input type="text" placeholder="Nome do voluntário">
                <input type="email" placeholder="Email">
                <button>Cadastrar Voluntário</button>
                <ul id="listaVoluntarios"></ul>
                </section>
           
           
            <section id="doacoes" class="conteudo">
                <h2>Doações</h2>
                <input type="text" placeholder="Nome do doador">
                <input type="number" placeholder="Valor (R$)">
                <button>Registrar Doação</button>
                <ul id="listaDoacoes"></ul>
                </section>
        </main>

        <script>
            function mostrar(secao) {
                document.querySelectorAll('.conteudo').forEach(c => c.classList.remove('ativo'));
                document.getElementById(secao).classList.add('ativo');
                }
        </script>

        <style>
            body {
                font-family: Arial, sans-serif;
                margin: 0;
                padding: 0;
                background-color: #f4f4f4;
                }
           
            header {
                background-color: #456a46;
                color: white;
                padding: 10px 0;
                text-align: center;
                }
           
            nav button {
                background-color: #7ad37d;
                border: none;
                color: white;
                padding: 10px 20px;
                cursor: pointer;
                }
           
            nav button:hover {
                background-color: #26692a;
                }
           
            main {
                padding: 20px;
                }
           
            .conteudo {
                display: none;
                }
           
            .conteudo.ativo {
                display: block;
                }
           
            textarea, input[type="text"], input[type="email"], input[type="number"] {
                width: 100%;
                padding: 10px;
                margin: 10px 0;
                box-sizing: border-box;
                }
           
            button {
                background-color: #4CAF50;
                color: white;
                border: none;
                padding: 10px 20px;
                cursor: pointer;
                }
           
            button:hover {
                background-color: #143d16;
