# Node.js

O [Node.js é um runtime de JavaScript](https://nodejs.org/en/about/), ou seja, interpreta e executa códigos que estão em JavaScript.

É uma das frameworks mais utilizadas atualmente no mundo, nascida há cerca de 10 anos atrás, em 2009.

## Introdução

O Node.js é um runtime de JavaScript baseado em eventos assíncronos
Foi projetado para construir aplicações de rede escaláveis, mas de maneira fácil e eficiente.

Praticamente não existem funções que se utilizem de bloqueio de E/S, além de que os desenvolvedores não precisam se preocupar com o manuseio de Threads (estrutura de SO).

Ele utiliza o HTTP como seu protocolo de streaming de dados, e promete tirar proveito de todo o hardware da máquina com sua arquitetura eficiente.

### Exemplo de códigos e sintaxe

Observe, a seguir, um exemplo de código para criação de um servidor web usando apenas as bibliotecas padrões do Node.js.

```js
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

A sintaxe do JavaScript no Node.js é baseada na versão do [motor V8, o motor em que o Chromium (e o Google Chrome) operam](https://v8.dev/). A versão do motor V8 varia de acordo com a sua versão do Node.js, incluindo alterações como a versão do ECMAScript, que indica a versão do JavaScript a ser utilizada.

É importante que você esteja bem fundamentado a linguagem JavaScript.
No final do artigo, existem dois links:
[Mozilla's Introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
e, também,
[Mozilla's Re-introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript);
que apontam para outros artigos voltados a introdução (ou reintrodução) dessa linguagem, mostrando as diferenças do JavaScript de alguns anos atrás para a versão mais moderna que é utilizada atualmente.

## Começando

Para começar, **precisamos instalar o Node.js**. [Você pode obtê-lo clicando aqui](https://nodejs.org/en/).
Recomenda-se utilizar a versão LTS, pois é a mais estável e promete longa vida de suporte, ideal para projetos com um ciclo de vida de software mediano (pelo menos 5 anos).

**Neste artigo, suporemos que você seja capaz de operar o terminal do seu sistema ao menos razoavelmente.**

Após a instalação no seu sistema operacional, verifique no seu **Terminal (macOS / Linux)** ou **Windows Powershell (Windows)** se é capaz de executar o comando `npm --version`.
Caso não consiga, reveja sua instalação do **Node.js** para inclusão do **NPM** na instalação, que já vem por padrão.

O **NPM**, também conhecido como *Node.js Package Manager*, é responsável por baixar pacotes que contém as bibliotecas do **Node.js** e controlar projetos da plataforma.

Se for capaz, navegue até sua pasta de trabalho desejada, e execute o comando:

```bash
cd <workfolder>
npm init <ProjectFolder>
```

Serão feitas algumas perguntas para descrição do projeto, que estará contida no arquivo `<ProjectFolder>/package.json`.

A partir daí, navegue para a pasta do seu projeto. Todo pacote instalado pelo **NPM** usando o comando
`npm install <package-name-1> ... <package-name-Y>`
será gravado no arquivo
`package.json`,
por padrão.
Existe como diferenciar os diferentes tipos de ambientes (desenvolvimento, produção e testes).

Você pode criar agora arquivos
`.js`
(JavaScript) dentro da pasta e começar a desenvolver suas aplicações usando Node.js.

Para executar uma aplicação, execute o comando:
`node <filepath>`.
Você pode configurar também para que o **NPM** execute scripts de inicialização de projeto,
modificando o arquivo
`package.json`.
Ao adicionar um script de inicialização, basta iniciar o servidor usando
`npm start`.

## Backend de aplicações com Node.js

As aplicações de Node.js no desenvolvimento de backends de sistemas geralmente utilizam **APIs HTTP**.

Para facilitar a vida do desenvolvedor, surgiram várias bibliotecas, e dentre elas, se destacou a [**Express.js**, uma framework JavaScript de desenvolvimento web](https://expressjs.com/).
Se você já utilizou a biblioteca [**Flask**](https://flask.palletsprojects.com/) na linguagem **Python**, deve reconhecer as similaridades ao utilizar essa.

Para comunicação com o banco de dados, recomendamos procurar o driver oficial dele.
Um banco de dados muito utilizado é o **MongoDB** ou **Postgree**.
Focando apenas no *MongoDB* - um banco de dados NoSQL - o driver oficial é o [Mongoose](https://mongoosejs.com/docs/index.html).

Você pode instalá-los utilizando o **NPM**, através do comando:
```bash
npm install --save express mongoose
```

## Variáveis de Ambiente

O programa utiliza variáveis de ambiente para armazenar certas variáveis do programa. Para os usuários do Windows, é necessário instalar o o seguinte pacote:

```bash
npm install -g win-node-env
```

## Observações

É fundamental que você tenha ao menos folheado a documentação de cada uma dessas bibliotecas.
A programação em JavaScript se torna \*estressante\* por ter que conhecer diferentes bibliotecas e suas formas de utilização.

A comunidade vem trabalhado bastante para padronizar maneiras de fornecer códigos limpos e fáceis de utilizar,
mas mesmo assim, a descentralização de bibliotecas pode levar a morte de um projeto inteiro caso ela venha a ser descontinuada.

Por serem, em grande maioria, bibliotecas *open-source*, é um cenário improvável, pois sempre há a possibilidade de membros capacitados da comunidade retomar o desenvolvimento da biblioteca em questão.

É possível utilizar um outro sistema de controle de projetos e pacotes, o [**Yarn Package Manager**](https://yarnpkg.com/).
Ele é recomendado por bastante usuários e desenvolvedores de aplicações em **Node.js**. Leia o artigo referenciado caso deseje saber mais informações.

## Referências e leituras recomendadas

[Node.js official website: landing and download page](https://nodejs.org/en/)

[Node.js official website: About Node.js](https://nodejs.org/en/about/)

[What is V8?](https://v8.dev/)

[Mozilla's Introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[Mozilla's Re-introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)

[Node.js - Best Practices](https://github.com/goldbergyoni/nodebestpractices)

[Express.js Framework: Landing Page](https://expressjs.com/)

[Mongoose: Getting Started](https://mongoosejs.com/docs/index.html)

[Yarn - Package Manager](https://yarnpkg.com/)