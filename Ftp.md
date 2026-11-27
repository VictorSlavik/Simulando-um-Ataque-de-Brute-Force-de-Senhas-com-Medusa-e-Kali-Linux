# Simulando-um-Ataque-de-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux
Neste desafio o Objetivo foi Criar uma Maquina virtual com Metasploitable 2 e realizar testes no kali Linux utilizando o Medusa contra os serviços (FTP, formulário web no DVWA e SMB) usando wordlists (listas de usuários e senhas).
# Configurando o Ambiente 
Apos instalado o metasploitable e fazer login (o usuário e senha padrão são msfadmin / msfadmin), verifiquei o Ip da maquina e aqui começou o primeiro problema dei um ping, porem ele perdeu 100% dos pacotes. Como eu tinha instalado o Kali em um notebook como sistema principal e o metasploitable estava em uma maquina virtual em outro Pc, tive que configurar a rede de uma forma diferente o da aula.
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/ecaf308f-4946-4775-bb73-438aab6cc8e8" />
Com a ajuda do Antigravity que instalei em aulas anteriores consegui indentificar e solucionar o problema, acontece que  a rede Host-Only cria uma rede fechada apenas dentro do computador onde o VirtualBox, ou seja, tive que trocar de Host-only para Placa em modo Bridge (Bridged Adapter) e assim consegui fazer um ping na minha maquina virtual.
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/5838b6be-2af5-497b-a352-89165fef11bf" />

# Começando o ataque de FTP

Antes de começar o ataque devemos verificar se a porta que queremos atacar esta aberta e para isso, vamos escanear a porta 21 que e a porta de ftp e ver se esta aberta, utilizaremos o nmap para fazer essa verificação.
PORT   STATE SERVICE
21/tcp open  ftp
Podemos ver que a porta esta aberta open
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/240eb1ed-f318-4c1b-a8ae-0e0f525cd177" />

Agora antes de criar uma wordlist e para o  brute force, vamos ver se realmente esta aberta a porta utilizando o comando **ftp ip-do-alvo (192.168.1.161)**
<img width="1003" height="587" alt="image" src="https://github.com/user-attachments/assets/296933cc-34a5-4a8d-89b3-14227ef1f2dc" />
Verificado que esta funcionando podemos criar nosso arquivo que contera os possiveis usuarios e senhas.
Utilizamos o comando **echo -e 'user\nmsfadmin\nadmin\nroot' > user.txt** para criar um arquivo de texto com possiveis usuarios para tentar um brute force.
Neste caso estamos colocando no texto as senhas: user, msfadmin, admin e root apenas como exemplo o comando **/n** antes das senhas e para pular de linha do bloco de notas que criamos.
<img width="1003" height="587" alt="image" src="https://github.com/user-attachments/assets/23a462d0-c0fb-4bf6-8453-ef6d6a2faf99" />
Da mesma forma fazemos para as possiveis senhas, apenas mundando o nome do arquivo.
<img width="1003" height="587" alt="image" src="https://github.com/user-attachments/assets/8a899074-20ac-4335-92c7-313030d0540f" />
Agora ja estamos prontos para iniciar o ataque, utilizamos o comando **medusa -h 192.168.1.161 -U users.txt -P passwords.txt -M ftp -t 6**, conforme apresentado na aula.
**onde o -h e para o host que vamos atacar no caso o ip do alvo
-U e o arquivo txt onde estara a lista de usuarios 
-P e o arquivo txt onde estara a lista de senhas
-M e o servico que vamos atacar no caso ftp
-t e o tanto te trads simultaneos que utilizaremos**
<img width="1003" height="587" alt="image" src="https://github.com/user-attachments/assets/5b359a85-663d-44de-9891-72d0212f6290" />
Apos feito isso ja devemos conseguir a senha correta isso se o usuario e a senha estavam no nosso arquivo de texto que criamos.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/02f991e0-1822-4d9e-b115-6dffeae2876b" />
Ja encontramos nosso usuario e senha que Coincidentemente esta no nosso arquivo de texto e agora e so testar.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1fb2f5b6-dd5e-4b80-aa13-d5d9934b2707" />
Pronto logamos com o usuario *msfadmin* e a senha *msfadmin*






