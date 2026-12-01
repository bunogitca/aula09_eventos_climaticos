# Gestão de Eventos Climáticos

API RESTful em Node.js, Express e MariaDB para registrar eventos climáticos: CRUD de usuários e eventos, resumo com média de temperaturas e login.

## Tecnologias utilizadas
- Node.js
- Express.js
- MariaDB (XAMPP)
- VsCode

## Instruções para testar
1. Clonar o repositório
2. Instalar as dependências com `npm install`
3. Iniciar o MySQL no XAMPP, abrir o **Shell** e acessar o MariaDB com `mysql -u root`
4. Copiar e colar o conteúdo de `db/script.sql` e depois de `db/dml.sql` para criar e popular o banco
5. Iniciar o servidor com `npm run dev`
6. Testar as rotas com Thunder Client, Insomnia ou Postman

## Rotas

| Método | Rota | Função |
|---|---|---|
| POST | `/usuarios` | Cadastrar usuário |
| GET | `/usuarios` | Listar usuários |
| PUT | `/usuarios/:id` | Atualizar usuário |
| DELETE | `/usuarios/:id` | Excluir usuário |
| POST | `/login` | Login com `{ email, senha }` (404 se inválido) |
| POST | `/eventos` | Cadastrar evento |
| GET | `/eventos` | Listar eventos |
| PUT | `/eventos/:id` | Atualizar evento |
| DELETE | `/eventos/:id` | Excluir evento |
| GET | `/resumo` | Lista eventos e retorna a média das temperaturas |

## Testes com Thunder Client

<details><summary>Atualizar Usuário (PUT /usuarios/1)</summary>

Body: `{ "nome": "Maria Oliveira Santos", "email": "maria.oliveira@email.com", "senha": "novaSenha123" }`

<img alt="Atualizar usuário" src="./docs/testes/screenshot01.png"></details>
<details><summary>Excluir Usuário (DELETE /usuarios/3)</summary><img alt="Excluir usuário" src="./docs/testes/screenshot02.png"></details>
<details><summary>Atualizar Evento (PUT /eventos/1)</summary>

Body: `{ "usuarioId": 1, "cidade": "Campinas", "tipoEvento": "Onda de calor", "temperaturaMaxima": 39.5, "data": "2026-09-23", "nivelImpacto": "Alto" }`

<img alt="Atualizar evento" src="./docs/testes/screenshot03.png"></details>
<details><summary>Excluir Evento (DELETE /eventos/5)</summary><img alt="Excluir evento" src="./docs/testes/screenshot04.png"></details>
<details><summary>Resumo (GET /resumo)</summary><img alt="Resumo" src="./docs/testes/screenshot05.png"></details>
<details><summary>Login com sucesso (POST /login)</summary>

Body: `{ "email": "joao.silva@email.com", "senha": "senha123" }`

<img alt="Login válido" src="./docs/testes/screenshot06.png"></details>
<details><summary>Login inválido, retorna 404 (POST /login)</summary>

Body: `{ "email": "joao.silva@email.com", "senha": "errada" }`

<img alt="Login inválido" src="./docs/testes/screenshot07.png"></details>
