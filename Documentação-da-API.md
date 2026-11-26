<html>
<body>
<!--StartFragment--><h1><span>Documentação da API</span></h1><h2><span>Visão geral</span></h2><p><span>A API do TaskFlow foi desenvolvida utilizando Node.js e Express, permitindo o gerenciamento de tarefas por meio de requisições HTTP.</span></p><p><strong><span>URL base:</span></strong></p><pre><code><span>http://localhost:3000</span></code></pre><p><strong><span>Endpoint principal:</span></strong></p><pre><code><span>/tasks</span></code></pre><h2><span>Endpoints disponíveis</span></h2>
Método | Endpoint | Descrição
-- | -- | --
POST | /tasks | Cadastrar uma tarefa
GET | /tasks | Listar todas as tarefas
GET | /tasks/:id | Consultar uma tarefa pelo ID
PUT | /tasks/:id | Atualizar uma tarefa
DELETE | /tasks/:id | Excluir uma tarefa

<h2><span>Ferramentas utilizadas</span></h2><ul><li><p><span>Postman: criação e execução das requisições.</span></p></li><li><p><span>Newman: execução automatizada da coleção Postman.</span></p></li><li><p><span>SQLite: persistência dos dados.</span></p></li></ul><!--EndFragment-->
</body>
</html>