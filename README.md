# Simulando-um-Ataque-de-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux
Neste desafio o Objetivo foi Criar uma Maquina virtual com Metasploitable 2 e realizar testes no kali Linux utilizando o Medusa contra os serviços (FTP, formulário web no DVWA e SMB) usando wordlists (listas de usuários e senhas).
# Configurando o Ambiente 
Apos instalado o metasploitable e fazer login (o usuário e senha padrão são msfadmin / msfadmin), verifiquei o Ip da maquina e aqui começou o primeiro problema dei um ping, porem ele perdeu 100% dos pacotes. Como eu tinha instalado o Kali em um notebook como sistema principal e o metasploitable estava em uma maquina virtual em outro Pc, tive que configurar a rede de uma forma diferente o da aula.
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/ecaf308f-4946-4775-bb73-438aab6cc8e8" />
Com a ajuda do Antigravity que instalei em aulas anteriores consegui indentificar e solucionar o problema, acontece que  a rede Host-Only cria uma rede fechada apenas dentro do computador onde o VirtualBox, ou seja, tive que trocar de Host-only para Placa em modo Bridge (Bridged Adapter) e assim consegui fazer um ping na minha maquina virtual.
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/5838b6be-2af5-497b-a352-89165fef11bf" />

#Começando o ataque de FTP

Antes de começar o ataque devemos verificar se a porta que queremos atacar esta aberta e para isso, vamos escanear a porta 21 que e a porta de ftp e ver se esta aberta, utilizaremos o nmap para fazer essa verificação.
PORT   STATE SERVICE
21/tcp open  ftp
Podemos ver que a porta esta aberta open
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/240eb1ed-f318-4c1b-a8ae-0e0f525cd177" />

Agora antes de criar uma wordlist e para o  brute force, vamos ver se realmente esta aberta a porta utilizando o comando *ftp 192.168.1.161*
<img width="1003" height="587" alt="image" src="https://github.com/user-attachments/assets/296933cc-34a5-4a8d-89b3-14227ef1f2dc" />


