# Introdução
Está página tem por objetivo definir os modelos e padrões para o código JavaScript utilizado no projeto PrintServer Client. O código será executado através do NodeJS no Orange Pi, para receber as mensagens de impressão enviadas pelo [aplicativo Android](https://github.com/GusAntoniassi/print-server-client/wiki/Documenta%C3%A7%C3%A3o-de-C%C3%B3digo---Android) e fazer a interface com a impressora.

## A linguagem JavaScript e o NodeJS
O JavaScript é uma linguagem de programação interpretada voltada para o desenvolvimento web. Ela surgiu da necessidade de executar scripts do lado do cliente de forma assíncrona, sem a necessidade do script necessariamente passar pelo servidor para ser processado. Atualmente é a principal linguagem de programação client-side em navegadores web.

O NodeJS é um interpretador de código JavaScript desenvolvido com o objetivo de trazer o JavaScript para o lado dos servidores. Seu desenvolvimento é voltado para a criação de aplicações de alta escalabilidade, podendo manipular milhares de conexões simultâneas em uma única máquina física. 

## Documentação de código para NodeJS
Para documentação de código NodeJS, será utilizado o padrão proposto pelo [JSDoc](http://usejsdoc.org/about-getting-started.html), que é uma ferramenta para geração de documentação similar ao Javadoc e phpDocumentor.

### O modelo de documentação seguirá as seguintes regras:

Os arquivos serão iniciados com um cabeçalho com comentários JSDoc informando o autor (`@author`) e uma descrição do que o arquivo deve fazer. Também podem ser adicionados links que auxiliem o desenvolvimento ou compreensão do código-fonte.

> Exemplo 1
```javascript
/** 
 * index.js
 * 
 * @author Gustavo Antoniassi
 *
 * Arquivo principal que gerencia todas as dependências 
 * e funcionalidades do código. Utiliza o protocolo MQTT
 * para receber e sinalizar comandos relacionados à impressão
 * e o Google Drive para buscar os arquivos a serem
 * impressos.
 * 
 * @see http://mqtt.org/documentation
 * @see https://developers.google.com/drive/api/v3/quickstart/js
 */
```

Os métodos criados deverão utilizar comentários JSDoc com uma descrição, todos os parâmetros e retornos explicados, bem como exceções que podem ser lançadas pelo método.

> Exemplo 2

```javascript
/**
 * Represents a book.
 * 
 * @param {boolean} sucesso - Indica se a impressão foi bem sucedida ou não
 * @return {Promise}
 */
function sinalizaImpressaoConcluida(sucesso) { }
```

## Integração com o Google Drive
A integração com o Google Drive será utilizada para baixar o arquivo solicitado e enviá-lo para a impressora. Será utilizado o [Client NodeJS para as APIs do Google](https://github.com/googleapis/google-api-nodejs-client/) e um exemplo de utilização pode ser encontrado [aqui](https://github.com/google/google-api-nodejs-client/blob/master/samples/drive/download.js)

## Ferramentas e recursos
- [NodeJS](https://nodejs.org/en/) - Interpretador de código JavaScript utilizado no projeto
- [NPM](https://www.npmjs.com/) - Gerenciador de dependências
- [PM2](http://pm2.keymetrics.io/) - Gerenciador de processos
- [MQTT](http://mqtt.org/) - Protocolo M2M voltado para Internet das Coisas