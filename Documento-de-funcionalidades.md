
# Envio de arquivos para a nuvem

**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** enviar arquivos á nuvem   
**PARA**  fazer o controle de impressão

## Cenário 1: atuar com sucesso (enviar)

**DADO QUE** o smartphone está ligado  
**E** o usuário está na tela de visualização dos arquivos   
**E** seleciona a opção de envio  
**ENTÃO** o aplicativo o encaminha para a nuvem  
**E** retorna a mensagem de sucesso.
  
# Exclusão de arquivos enviados

**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** excluir os arquivos enviados  
**PARA** limpar as informações da tela  

## Cenário 1: atuar com sucesso (excluir)

**DADO QUE** o smartphone está ligado  
**E** o usuário está na tela dos arquivos enviados  
**E** seleciona a opção de exclusão   
**ENTÃO** o arquivo é excluído  
**E** retorna mensagem de sucesso  

# Listagem de todos os arquivos enviados

**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** visualizar uma lista de arquivos que foram para nuvem  
**PARA** saber quais arquivos foram enviados  

## Cenário 1: atuar com sucesso (ver a lista)

**DADO QUE** o smartphone está ligado  
**E** o usuário acessa a tela dos arquivos enviados  
**ENTÃO** exibir uma listagem dos arquivos    

# Visualização de um arquivo enviado

**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** visualizar um arquivo previamente enviado  
**PARA** verificar suas informações
  
## Cenário 1: atuar com sucesso (visualizar um arquivo)  

**DADO QUE** o smartphone está ligado  
**E** o usuário está na tela dos arquivos enviados  
**E** seleciona determinado arquivo  
**ENTÃO** exibir suas informações     

# Impressão dos arquivos enviados

**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** imprimir um arquivo enviado do aplicativo  
**PARA** obtê-lo quando tiver acesso físico à impressora.

## Cenário 1: atuar com sucesso (imprimir)  

**DADO QUE** o smartphone está ligado  
**E** o usuário solicita o envio de um arquivo para a nuvem  
**E** ordena sua impressão  
**ENTÃO** imprime o arquivo em questão  
**E** retorna uma mensagem de sucesso  

## Cenário 2: falha de comunicação com a nuvem
**DADO QUE** o usuário solicita o envio de um arquivo para a nuvem  
**E** o dispositivo não encontra-se conectado a internet  
**OU** o Orange Pi não está conectado a internet  
**ENTÃO** retornar mensagem de fracasso  

# Conexão da impressora ao Orange Pi por meio da porta USB

**SENDO** um usuário com acesso físico ao Orange Pi  
**POSSO** conectar uma impressora à porta USB do Orange Pi  
**PARA** realizar impressões através do aplicativo

## Cenário 1: atuar com sucesso  

**DADO QUE** o Orange Pi está ligado  
**E** o usuário conecta uma impressora USB ao aparelho  
**E** o sistema operacional consegue configurar a impressora corretamente  
**ENTÃO** as impressões enviadas pelo aplicativo serão realizadas com sucesso  

## Cenário 2: atuar com falha  

**DADO QUE** o Orange Pi está ligado  
**E** o usuário conecta uma impressora USB ao aparelho  
**E** o sistema operacional não consegue configurar a impressora corretamente  
**ENTÃO** as impressões enviadas pelo aplicativo não serão realizadas  

# Sinalização da impressão concluída através de um LED

**SENDO** um usuário com acesso físico ao Orange Pi  
**POSSO** verificar a  situação da impressão através da cor do LED aceso  
**PARA** saber se a impressão teve êxito ou não  

## Cenário 1: impressão realizada com sucesso  

**DADO QUE** a impressão foi realizada com sucesso  
**ENTÃO** o Orange Pi acende um LED verde durante 5 segundos  

## Cenário 2: erro na impressão  

**DADO QUE** por algum motivo a impressão não pode ser realizada  
**ENTÃO** o Orange Pi acende um LED vermelho durante 5 segundos  