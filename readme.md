#phishing para captura de email e senhas do localweb

### as ferramentas que vamos utilizar:

- Kali Linux
- setoolkit
### configurando o phishing no Kali Linux
- acesso root: ``` sudo su ```
 - iniciando o setoolkit: ``` setoolkit ```
   -selecione o tipo de ataque: ``` Social-Engineering Attacks ```
    - seletcione o vetor de ataque: ``` Web Site Attacks Vectors ```
	 - metodo de ataque: ``` Credential Harvester Attacks Method ```
	  - selecione o outro metodo de ataque: ``` Site Cloner ```
	   - para obter o ip da maquina que esta sendo utilizada: ``` ifconfig ```
	    - URL para fazer o clone  ``` https://monitoramento.locaweb.com.br/signin ```
		
		### resultados que irao aparecer ao alvo utilizar a tela de login:
		
		![Alt text](./ResultadoPhishing.png "Optional title")
