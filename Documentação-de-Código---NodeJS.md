# Introdução
Está página tem por objetivo definir os modelos e padrões para o código NodeJS utilizado no projeto PrintServer Client.

## Documentação de código para NodeJS
Para documentação de código NodeJS, será utilizado o padrão proposto pelo [JSDoc](http://usejsdoc.org/about-getting-started.html), que é uma ferramenta para geração de documentação similar ao Javadoc e phpDocumentor.

### O modelo de documentação seguirá as seguintes regras:

Os arquivos serão iniciados com um cabeçalho com comentários JSDoc informando o autor (`@author`) e uma descrição do que o arquivo deve fazer. Podem ser incluídos também links que podem auxiliar o desenvolvimento ou compreensão do código-fonte.

> Exemplo 1
```javascript
/** 
 * index.js
 * 
 * Arquivo principal que gerencia todas as dependências 
 * e funcionalidades do código. Utiliza o protocolo MQTT
 * para receber e sinalizar comandos relacionados à impressão
 * e o Google Drive para buscar os arquivos a serem
 * impressos.
 * 
 * @author Gustavo Antoniassi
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