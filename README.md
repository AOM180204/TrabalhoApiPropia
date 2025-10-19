Para usar, vá no console, use cd *path do diretório backend*

e use npm start

no diretório do front, use ng serve

Este reposítório eu entreguei por falta de tempo, o link a seguir é do Full Stack funcionando totalmente, upload feito poucas horas depois: https://github.com/AOM180204/ApiCompleta

O link anterior só foi front por algum motivo, esse é o back, só baixa ambos e bota tudo em uma pasta, o front coloca em uma pasta chamada Frontend:https://github.com/AOM180204/FullStackTrue
Leia esse parte a seguir no modo código, não no modo preview
Assim:
|__Fullstack
|  |_Frontend
|  |_backend
|  |_.idea(rep do backend)
|
|
|
|
|
link do vídeo no youtube: https://youtu.be/dNb3ztREyFA

A lógica do projeto é basicamente:
Ele pega todos os itens da tabela ao iniciar
Ao clicar em inserir: ele pega todos os itens dos forms e manda uma requisição, exceto do id, que é apenas pra busca e exclusão, o item no banco é um auto increment, os outros são utilizados para criar um body para a requisição post
Ao clicar em buscar: ele pega o id e procura, se o id for nulo, ele pega tudo, se for um não existente a tabela fica vazia e se tiver um id já existente, ele retorna esse item
Ao clicar em deletar: ele pega o id através do element da linha e procura um item no banco, se ele acha o item, ele deleta ele do banco
Ao clicar em editar: ele pega o id da mesma foram que o botão de deletar, mas ele pega os items dos forms de nome, sexo, idade e espécie, esses são utilizados para criar um body para a requisição put

Todos esses são feitos através de services e controllers

# Frontend

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 20.3.6.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
