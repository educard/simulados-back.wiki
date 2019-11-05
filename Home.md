# Bem-vindos à Wiki do Projeto Simulados!
<p align='justify'>
O projeto simulados busca prover aos usuários um aplicativo onde eles podem ter acesso a diversos simulados de provas antigas da OAB, além de poderem criar seus próprios simulados ou se utilizarem de simulados gerados automaticamente pelo aplicativo, que são feitos utilizando as perguntas presentes nas diversas provas existentes, podendo assim se preparar para os exames com uma ferramenta digital totalmente gratuita.
</p>

## Instruções de Instalação:

### Instruções para Configurar o Servidor MySQL local  
***Instalar o MySQLServer versão 8 e ligar o servidor:***  
https://dev.mysql.com/downloads/mysql/

***Instalar o MySQLWorkbench e configurar uma nova conexão com o servidor que você acabou de ligar:***  
https://dev.mysql.com/downloads/workbench/

***Entre no diretório da API para verificar as configurações do banco:***  
Abrir arquivo: simulados-back\app\config\config.json

Garantir que o teu workbench esteja configurado de acordo com as informações contidas no arquivo.  

Acesse o servidor MySQL através da nova conexão e execute os scripts .sql presentes no repositório do backend em app/config/db  

***Execute os comandos dentro de cada repositório, iniciando pelo backend***  
$ npm install  
$ npm start  

Acesse no navegador a página http://localhost:3000 e verifique a mensagem "Welcome Stranger".   
<br/>

***Testes end-to-end***

No diretório do projeto a ser testado, digite:
```
npx cypress open
```
Em seguida, basta clicar no spec (cenário) a ser testado.

Documentação: https://docs.cypress.io/guides/overview/why-cypress.html#In-a-nutshell


## Login Administrativo  
***Usuário:*** admin@simulados.com  
***Senha:*** admin

### Cronograma:
[Cronograma](Cronograma)

### Kanban:
[Kanban Simulados - Trello](https://trello.com/b/jHshzlYF/simulados)

### Gráfico Burndown:
[Burndown](https://docs.google.com/spreadsheets/d/1hvkpPdLj8oGGiqzth9rbupEFoj4_2VWzbxhGiFxzodU/edit#gid=0)

### Documento de Arquitetura e Projeto Detalhado:
[Documento de Arquitetura e Projeto Detalhado -  Overleaf](https://www.overleaf.com/read/nvwvftvfxpfb)

### Membros do Time 2018/2
| Nome                                    | e-mail acadêmico                    | Ages | Adicionado no GitHub |
| :---                                    | :---                                | :--- |        :---:         |
| ALAN DE OLIVEIRA QUADROS                | alan.quadros@acad.pucrs.br          | III  |         Sim          |
| ANDRE LUIZ MARQUES MACRINI LEITE        | andre.leite.001@acad.pucrs.br       | I    |         Sim          |  
| EDUARDO JOSÉ SILVA                      | eduardo.silva.006@acad.pucrs.br     | II   |         Sim          | 
| EDUARDO LIMA DORNELLES                  | eduardo.dornelles.001@acad.pucrs.br | I    |         Sim          | 
| FÁBIO HENRIQUE SILVA DE ALMEIDA         | fabio.almeida.001@acad.pucrs.br     | IV   |         Sim          |
| FABRICIO RODRIGUES PUJOL                | fabricio.pujol@acad.pucrs.br        | II   |         Sim          |
| FREDERICO DE MORAES THOFEHRN            | frederico.thofehrn@acad.pucrs.br    | I    |         Sim          |
| GABRIEL CASTRO SILVA                    | gabriel.silva.010@acad.pucrs.br     | I    |         Sim          |
| GREGORY SILVEIRA LAGRANHA               | gregory.lagranha@acad.pucrs.br      | II   |         Sim          |
| GUILHERME HENRIQUE DRAGHETTI            | guilherme.draghetti@acad.pucrs.br   | II   |         Sim          |
| HOMERO JUNIOR LEITTE DE OLIVEIRA SANTOS | homero.santos.001@acad.pucrs.br     | III  |         Sim          |
| ISRAEL DEORCE VIEIRA JÚNIOR             | israel.deorce@acad.pucrs.br         | III  |         Sim          |
| LUCAS CERQUEIRA STEIN                   | lucas.cerqueira@acad.pucrs.br       | I    |         Sim          |
| LUIS FILIPE NOVO CAMPANI DA SILVA       | luis.novo@acad.pucrs.br             | IV   |         Sim          |
| MATHEUS ANTUNES MALTA RIBEIRO           | matheus.malta@acad.pucrs.br         | I    |         Sim          |
| RENAN PIRES VAZ                         | renan.vaz@acad.pucrs.br             | I    |         Sim          |
| RICARDO BORGES DA SILVA                 | ricardo.silva.009@acad.pucrs.br     | III  |         Sim          | 

### Membros do Projeto de Manutenção 2019/2  
| Nome | e-mail acadêmico |  
| :--- |        :---:     |
| Bolivar Pereira | bolivar.pereira@acad.pucrs.br |  
| Eduardo Cardoso | eduardo.ferreira98@edu.pucrs.br |  
| Gabriel Franzoni | gabriel.franzoni@edu.pucrs.br |  
| Gabriel Kurtz | gabriel.kurtz@acad.pucrs.br |  
| Igor Brehm | igor.brehm@edu.pucrs.br |                  