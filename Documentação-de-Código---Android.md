# Introdução
Está página tem por objetivo definir os modelos de documentação para códigos utilizados no projeto PrintServer Client.
A documentação de código será separada em: Documentação para código Android e Documentação para código Arduíno; separadas por seções neste documento.

## Código para Android
Para documentação de código Android, será utilizado o Javadoc que já é integrado ao Android Studio.


### O modelo de documentação seguirá as seguintes regras:

* A Activity deverá conter um cabeçalho, com comentários javadoc(/** */), informando o autor (@author) e uma descrição da tela, os frameworks ou bibliotecas utilizadas e os links de modelos. Exemplo 1;
* Os métodos utilizados deverão seguir comentários javadoc informando uma descrição, todos os parâmetros e retornos explicados. Na descrição, Explicar a lógica do método.

> Exemplo 1
```
/**
* @author Danielle Faria
*
* Classe principal que vai estanciar os Fragments
* e gerenciar o NavigationDrawer
*/
```