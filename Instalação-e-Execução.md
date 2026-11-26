

## Pré-requisitos

Para executar o TaskFlow localmente, é necessário ter instalado:

- Node.js
- npm
- Git
- Visual Studio Code (recomendado)

## Clonar o repositório

```bash
git clone https://github.com/priscilagianni/TaskFlow.git
```

Entre na pasta do projeto:

```bash
cd TaskFlow
```

## Instalar as dependências

Na pasta raiz, execute:

```bash
npm install
```

Depois, entre na pasta backend:

```bash
cd backend
npm install
```

## Iniciar o backend

Dentro da pasta backend, execute:

```bash
npm start
```

A API estará disponível em:

```text
http://localhost:3000
```

## Iniciar o frontend

Abra outro terminal na pasta raiz do projeto e execute:

```bash
npm run frontend
```

A interface estará disponível em:

```text
http://localhost:5500
```

## Executar os testes Cypress

Na pasta raiz:

```bash
npm run cypress:open
```

Para executar os testes pelo terminal:

```bash
npm run cypress:run
```

## Executar os testes de API

Na pasta raiz:

```bash
npm run test:api
```

Esse comando utiliza Newman para executar a coleção Postman do projeto.

## Observações

- O backend e o frontend precisam permanecer em execução durante os testes automatizados.
- O banco de dados SQLite é utilizado para persistir as tarefas.
- As dependências devem ser instaladas antes da execução do projeto.