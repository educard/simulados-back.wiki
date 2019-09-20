Página da Wiki referente ao banco de dados

###  Modelo Entidade Relacionamento
![Diagrama ER](https://i.imgur.com/6UZXnDH.png)

Versão 1.1 - Criado no Astah

Revisores: Fábio Almeida, Fabrício Pujol, Eduardo José Silva.

---

###  Script DDL

---

###  Script DML

---

###  Instruções para Configurar o Servidor MySQL local (fácil)

1. Instalar o XAMPP e ligar o Servidor MySQL

	https://www.apachefriends.org/download.html

2. Instalar o MySQLWorkbench e configurar uma nova conexão com o servidor XAMPP

	https://dev.mysql.com/downloads/workbench/
	
3. Entre no diretório da API para verificar as configurações do banco: 
	
	Abrir arquivo: simulados-back\app\config\config.json 
	
	e garantir que o teu workbench esteja configurado de acordo com as informações contidas no arquivo.
        * para alterar a senha verifique:  [Alterar Password](http://www.sesan.gob.gt/dashboard/docs/reset-mysql-password.html)

        
4. Inicie a API e ele irá gerar as tabelas automaticamente se elas ainda não existirem:

	$ npm install

	$ npm start

	Acesse no navegador e verifique a mensagem "Welcome Stranger":
	http://localhost:3000