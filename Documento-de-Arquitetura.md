# Introdução  

Esse documento tem por objetivo detalhar o funcionamento completo do sistema, além de reunir diagrama e explicações das principais tecnologias usadas.  

## Sobre   

Este sistema foi desenvolvido com a ideia de facilitar o gerenciamento de impressões, visualização de status de documentos e controle de ordem de produção de cópias. Tem por conceito, enviar documentos a servidores de armazenagem remotos (nuvem), fazer o envio até uma plataforma Orange Pi e por ultimo transformar a informação em arquivo físico por meio da impressão. Mas seu principal objetivo é fornecer aos desenvolvedores a aprovação na 4a série de Sistemas de Informação.

## Diagrama  

![](https://i.imgur.com/Eu1qZUG.png)

## Principais Tecnologias  

- Nuvem: Funciona como mantedora do arquivo digital até a disponibilidade da impressão. Utilizada no projeto pela facilidade e eficiência.  
- Orange Pi: Funciona como receptor dos arquivos da nuvem e indicador de sucesso da impressão. Compõe o projeto peçla simplicidade em face a outros equipamentos com mesma função.  

## Documentações Auxiliares  

- [Documentação de Código - Android](https://github.com/GusAntoniassi/print-server-client/wiki/Documenta%C3%A7%C3%A3o-de-C%C3%B3digo---Android) 
- [Documentação de Código - NodeJS](https://github.com/GusAntoniassi/print-server-client/wiki/Documenta%C3%A7%C3%A3o-de-C%C3%B3digo---NodeJS)
- [Documentação de Hardware](https://github.com/GusAntoniassi/print-server-client/wiki/Documenta%C3%A7%C3%A3o-de-hardware) 
- [Documentação de integração com a impressora](https://github.com/GusAntoniassi/print-server-client/wiki/Documenta%C3%A7%C3%A3o-de-integra%C3%A7%C3%A3o-com-a-impressora)