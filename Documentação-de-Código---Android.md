# Introdução
Está página tem por objetivo definir os modelos de documentação para códigos utilizados no projeto PrintServer Client.
A documentação de código será separada em: Documentação para código Android e Documentação para código Arduíno; separadas por seções neste documento.

## Linguagem Java e Android Studio

O Android é uma plataforma de software que permite criar aplicativos para dispositivos móveis,
como smartphones e tablets.

O Android foi desenvolvido pela Google, e posteriormente pela OHA (Open Handset Alliance),
uma organização que une várias empresas com o objetivo de criar padrões abertos para dispositivos
móveis. Uma das plataformas de desenvolvimento é o Android Studio.
Android Studio é um ambiente de desenvolvimento integrado (IDE) para desenvolver para a plataforma Android. É um software livre e é disponibilizado gratuitamente sob a Licença Apache 2.0.

Baseado no software IntelliJ IDEA de JetBrains, Android Studio foi feito especificamente para o desenvolvimento para Android. Está disponível para download em Windows, Mac OS X and Linux, e substituiu Eclipse Android Development Tools (ADT) como a IDE primária do Google de desenvolvimento nativo para Android. Ela usa um editor de código inteligente que fornece o preenchimento de código para as linguagens Kotlin, Java e C / C ++. O Aplicativo usa a tecnologia Java que é usada para desenvolver aplicativos para uma ampla variedade de ambientes, de dispositivos consumidores a sistemas corporativos heterogêneos. 

Como qualquer linguagem de programação, a linguagem Java tem sua própria estrutura, regras de sintaxe e paradigma de programação. O paradigma de programação da linguagem Java baseia-se no conceito de OOP, que os recursos da linguagem suportam.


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

### Integração com o Google Drive

A integração com o Google Drive será utilizada para fazer o upload e listagem dos arquivos a serem impressos pelo usuário. Será utilizada a API do Google Drive, que está disponível na [SDK do Google Play Services](http://www.androiddocs.com/google/play-services/setup.html). Exemplos de utilização da API podem ser encontrados [aqui](https://github.com/gsuitedevs/android-samples/tree/master/drive/demos).