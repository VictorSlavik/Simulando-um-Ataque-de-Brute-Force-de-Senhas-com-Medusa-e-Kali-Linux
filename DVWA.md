# Simulando um Ataque Web
Para esta simulacao de ataque web vamos entrar no nosso navegador do kali e digitar **http://Nosso-ip/dvwa** (http://192.168.1.161/dvwa), apos isso entramos no modo desenvolvedor do navegador, podemos clicar com o botão direito e ir em inspect ou no meu caso em notebook apertar a tecla função e f12 e vamos na aba network
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/353350eb-25e5-4e18-9f5a-adf16bf01b73" />
Apos isto tentamos fazer login com qualquer usuario e senha, dando erro temos algumas informacoes importantes. Como o Login falied que vamos utilizar como indicador de que a senha esta incorreta e clicando na coluna method e post vai abrir outro campo onde vamos na coluna Request que e onde fica como o site  gerencia os logins com o banco de dados
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e138aef2-6784-4b0c-b30b-aaa5c7bc31d4" />
Utilizando os mesmos txt que criamos com usuarios e senhas do ataque de ftp, vamos iniciar este ataque web.
<img width="1003" height="587" alt="image" src="https://github.com/user-attachments/assets/683924b6-9b09-4155-8263-08d5df5a6840" />

Mas infelizmente este ataque não consegui realizar com sucesso segue minhas tentativas:
Primeiro seguindo a aula, (onde a professora tambem não realizou o ataque com sucesso)tentei utilizar o comando. \
**medusa -h 192.168.1.161 -U users.txt -P passwords.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM 'username=^USER^&password=^PASS^Login=Login'\
-m 'FAIL=Login failed' -t 6**. \
Porem da mesma forma que no video, apareceu varios sucessos em um deles esta a senha correta, mas existem falhas no codigo.
Apos pedir uma orientação ao Antigravity como da ultima vez ele me ajudou a chegar no seguinte codigo: 

**medusa -h 192.168.1.161 -U users.txt -P passwords.txt -M web-form \
-m FORM:'/dvwa/login.php' \
-m FORM-DATA:'post?username=&password=&Login=Login' \
-m DENY-SIGNAL:'Login failed' \
-t 6**.  \
Conforme o Agente Ia aquele comando anterior misturava comandos do Medusa com Hidra por isso esta errado, mas mesmo assim não obtive resultados aceitaveis.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c9395689-7fdd-4ecc-89b0-7a73bb6959be" />

 Segue a explicação do Antigravity \
"Olha que achado importante! O seu comando rodou direitinho, e o próprio terminal explicou o motivo: error code 302.

No protocolo web (HTTP), o código 302 significa redirecionamento (o servidor diz "vá para outra página" antes de mostrar o resultado). A página /dvwa/login.php faz esse redirecionamento depois do envio, e o módulo web-form do Medusa não sabe acompanhar redirecionamentos 302 — por isso ele trava com erro.

É justamente por isso que o DVWA tem a tela própria de treino em /dvwa/vulnerabilities/brute/index.php (com segurança em Low)! Nessa página:

O envio não dá 302: ele responde normal (200 OK).
O método muda de post? para get?.
A mensagem de erro na tela muda (confira errando uma senha lá na aba Brute Force, geralmente é Username and/or password incorrect.).
Como essa tela fica na área logada do DVWA, você precisa passar o seu cookie de sessão para o Medusa usando: -m CUSTOM-HEADER:'Cookie: security=low; PHPSESSID=<SEU_COOKIE>'

Para achar o seu PHPSESSID: na aba do DVWA aberta no navegador do Kali, aperte F12, vá em Armazenamento (Storage, no Firefox) → Cookies → clique no IP 192.168.1.161 e copie o valor de PHPSESSID (e confira se security está como low)."


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3ae143f1-9fe0-447a-9fe3-5a059ee7cf00" />
Alterei a configuração para low dentro da pagina para ver se resolvia e nada, ate alterei o codigo para:  

**medusa -h 192.168.1.161 -U users.txt -P passwords.txt -M web-form \
-m FORM:'/dvwa/vulnerabilities/brute/index.php' \
-m FORM-DATA:'get?username=&password=&Login=Login' \
-m DENY-SIGNAL:'Username and/or password incorrect.' \
-m CUSTOM-HEADER:'Cookie: security=low; PHPSESSID=86f641030aae5b6f3621dd39d1e11451' \
-t 6**  

conforme solicitado pelo Agente e nada
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f275ba8c-9612-45db-94e4-2c243671f6b3" />
Enfim não Obtive o sucesso desejado, mas foram muitas horas gastas tentando resolver este problema, agradeço ao instrutor, por me ajudar a entender coisas que antes não entendia, mas se a intenção era que nós fazer descobrir por conta falhei aqui.

