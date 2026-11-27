# Simulando-um-Ataque-de-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux
Neste desafio o Objetivo foi Criar uma Maquina virtual com Metasploitable 2 e realizar testes no kali Linux utilizando o Medusa contra os serviços (FTP, formulário web no DVWA e SMB) usando wordlists (listas de usuários e senhas).
# Configurando o Ambiente 
Apos instalado o metasploitable e fazer login (o usuário e senha padrão são msfadmin / msfadmin), verifiquei o Ip da maquina e aqui começou o primeiro problema dei um ping, porem ele perdeu 100% dos pacotes. Como eu tinha instalado o Kali em um notebook como sistema principal e o metasploitable estava em uma maquina virtual em outro Pc, tive que configurar a rede de uma forma diferente o da aula.
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/ecaf308f-4946-4775-bb73-438aab6cc8e8" />
Com a ajuda do Antigravity que instalei em aulas anteriores consegui indentificar e solucionar o problema, acontece que  a rede Host-Only cria uma rede fechada apenas dentro do computador onde o VirtualBox, ou seja, tive que trocar de Host-only para Placa em modo Bridge (Bridged Adapter) e assim consegui fazer um ping na minha maquina virtual.
<img width="995" height="597" alt="image" src="https://github.com/user-attachments/assets/5838b6be-2af5-497b-a352-89165fef11bf" />
