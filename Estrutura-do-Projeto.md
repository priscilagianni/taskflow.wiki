## Organização das pastas

O TaskFlow possui uma estrutura organizada para separar a aplicação, a API, os testes e a documentação.

```text
TaskFlow/
│
├── backend/
│   ├── src/
│   │   ├── app.js
│   │   └── database.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── cypress/
│   └── e2e/
│       └── tasks.cy.js
│
├── postman/
│   └── TaskFlow.postman_collection.json
│
├── evidencias/
│
├── cypress.config.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## Descrição dos diretórios

### backend

Contém a API REST desenvolvida com Node.js e Express, responsável pelas operações de gerenciamento das tarefas e comunicação com o banco SQLite.

### frontend

Contém a interface da aplicação, desenvolvida com HTML, CSS e JavaScript.

### cypress

Armazena os testes automatizados de interface (E2E), responsáveis por validar os principais comportamentos do sistema.

### postman

Contém a coleção de requisições utilizada para testar os endpoints da API.

### evidencias

Diretório destinado à organização das evidências dos testes realizados.

## Arquivos de configuração

- `package.json`: define as dependências e os comandos de execução.
- `package-lock.json`: registra as versões das dependências instaladas.
- `.gitignore`: define os arquivos e diretórios que não devem ser enviados ao GitHub.
- `cypress.config.js`: configura a execução dos testes Cypress.
- `README.md`: apresenta o projeto e suas principais informações.

## Organização e qualidade

A separação entre frontend, backend e testes facilita a manutenção, a organização e a evolução do projeto.