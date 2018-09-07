O MQTT (Message Queuing Telemetry Transport) é um protocolo para Internet das Coisas / Machine to Machine para transporte de mensagens seguindo o modelo pub/sub. Foi desenvolvido para ser utilizado em situações onde a conexão com a internet não é perfeita e requer-se um baixo consumo de dados. 

O protocolo se destaca pelo seu pequeno tamanho, baixo consumo de energia, pacotes de dados minimizados e distribuição de informação eficiente para um ou mais recipientes.  Exemplos de uso incluem a transmissão de dados de sensores através de um link de satélite, conexões discadas e cenários de automação residencial.

No modelo pub/sub existe um centralizador de mensagens chamado **broker**, que é encarregado de enviar todas as mensagens aos destinatários interessados. Ao **publicar** uma mensagem os clientes definem o tópico, e o broker encaminha a mensagem a todos os clientes **inscritos** naquele tópico.

No projeto o MQTT será utilizado tanto no aplicativo Android quanto no Orange Pi para enviar e receber dados. Para o broker de mensagens será utilizado a sandbox MQTT do Eclipse IoT.

## Links úteis

#### MQTT
- https://iot.eclipse.org/getting-started/#sandboxes

#### Integração com Android
- https://www.eclipse.org/paho/clients/android/
- https://github.com/eclipse/paho.mqtt.android

#### Integração com NodeJS
- https://www.npmjs.com/package/mqtt
- https://blog.risingstack.com/getting-started-with-nodejs-and-mqtt/
