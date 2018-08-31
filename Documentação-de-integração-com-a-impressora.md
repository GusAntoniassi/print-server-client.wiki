# Introdução

Esse documento tem por finalidade documentar o processo de instalação de uma impressora em uma placa Raspberry. 

## CUPS

Antes de prosseguir com a instalação da impressora na placa, algumas explicações devem ser feitas. O GNU/Linux não facilita a instalação de impressoras. Então a Easy software Products desenvolveu o CUPS (Common Unix Printer Service) e posteriormente vendeu o código para a Apple. CUPS é um sistema de impressão e configuração open source e fornece aos seus usuários interface simples e web para configurar impressoras. Pode ser utilizado em instalações locais ou por protocolo IP. 

## Instalação

A instalação da impressora no Raspberry se dará através do CUPS. Para instalar o CUPS seguimos os seguintes passos:  
`sudo apt-get install cups`  

Para usarmos as mesmas credenciais do RaspbianOS no CUPS:  
`sudo usermod -a -G lpadmin pi`  

Depois abrimos o ficheiro de configuração **/etc/cups/cupsd.conf** e alterar o seguinte:  
Comentamos a linha:  
`Listen localhost:631`  

E acrescentamos:  
`Port 631`  

Depois de instalado o serviço, basta iniciá-lo:  
`sudo /etc/init.d/cups start`  

Por ultimo, acessar na mesma rede que o PI o endereço /631">/631">/631">http://<IP_do_PI>/631

### Referencias:  
https://pplware.sapo.pt/informacao/tutorial-raspberry-pi-como-configurar-uma-impressora-usb/  
https://www.raspberrypi.org/forums/viewtopic.php?t=47585  
