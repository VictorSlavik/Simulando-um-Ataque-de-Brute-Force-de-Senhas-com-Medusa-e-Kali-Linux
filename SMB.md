# Password Spraying em SMB com enumeração de usuários

Antes de mais nada o que significa cada coisa:  
SMB: é o protocolo usado para compartilhar pastas e arquivos na rede (rodando nas portas 139 e 445).  
Enumeração de usuários: antes de testar senhas, descobrimos quais contas existem no servidor.  
Password Spraying: em vez de testar várias senhas em um usuário só (o que costuma bloquear a conta), testamos uma única senha comum contra vários usuários.  
Em outras palavras o que vamos fazer e um ataque de brute force silencioso, para isso vamos testar poucas variações de  senhas em muito usuarios. Com isso evitamos de ser detectados por sistemas de falhas de login muitas vezes e temos um alcance maior de usuarios que tem acesso a rede.  

Voltando ao metasploitable, vamos descobrir quais usuarios expõe no SMB usando uma ferramenta que já vem no Kali.  
Para isso podemos Utilizar o seguinte comando:  
**enum4linux -U Ip-do-Alvo (enum4linux -U 192.168.1.161)**  
Mas este comando mostra muitas informações, para resumir podemos mudar o comando para **enum4linux -U 192.168.1.161 | grep "user:"**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/56fd0861-e9c4-4073-b111-2170d7618a3e" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/94c4d62e-cd16-4df1-9fe8-dac1996d6b34" />
Agora que já enumeramos os usuários reais que existem no servidor, vamos criar o txt para o brute force, um para usuarios e outro para senhas, neste caso fiz mais senhas que usuarios o que não faz o menor sentindo, mas é apenas um ambiente de testes.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/28307fcd-7ea7-427a-8d0f-5467eba5e5d4" />
Apos feito isso podemos iniciar o ataque utilizando o seguinte comando:  

**medusa -h 192.168.1.161 -U users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50**  

Explicação sobre o comando  
Sobre o -T 50: o -t (minúsculo) define quantas tentativas rodam ao mesmo tempo no alvo; já o -T (maiúsculo) define quantos computadores diferentes testam em paralelo. Como só tem um IP (-h 192.168.1.161), não precisa do -T 50 (não dá erro, só não tem efeito com 1 alvo).  

Usar *-p* garante que cada usuário receba só 1 tentativa por vez, que é a essência do password spraying em ambientes reais para evitar bloqueio de contas.  
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7ff333f7-a67a-46ae-ba1e-517bdd57aa1a" />
E com isso conseguimos encontrar um usuario vuneravel com senha fraca que tem acesso privilegiado a rede.

