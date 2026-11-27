# Testes de Força Bruta com Medusa

## 1. Objetivo e Ambiente
Em um laboratório no VirtualBox, configurei duas VMs com os sistemas operacionais Kali Linux e Metasploitable 2 em uma rede *host-only*.
O Kali ficou configurado com o IP `192.168.56.102`, enquanto o Metasploitable ficou configurado com o IP `192.168.56.101`.
O objetivo é usar as ferramentas do Kali Linux para identificar e explorar vulnerabilidades no Metasploitable 2.

![Configuração das VMs no VirtualBox](images/01-lab-vms.png)

## 2. Testes Realizados

### Ataque ao serviço FTP
O primeiro passo foi utilizar o `ping` para confirmar que existia conexão entre as duas máquinas.
A etapa seguinte foi a enumeração com a ferramenta Nmap. O comando utilizado foi:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.101
```

O parâmetro `-sV` tenta identificar a versão do serviço, `-p` especifica as portas e `-n` evita a resolução de DNS (descobrir o nome de domínio associado ao IP).

Nesse teste foi encontrado o serviço FTP na versão `vsftpd 2.3.4` com a porta `21` aberta.

![Enumeração de portas e serviços com Nmap](images/02-enumeracao-nmap.png)

Em seguida foi feito o teste de conexão com o comando:

```bash
ftp 192.168.56.101
```

Após validar a conexão, fui para a etapa de ataque de força bruta.
Para começar, foram criadas duas *wordlists*, uma de usuários e outra de senhas, com os seguintes comandos:

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt
```

Em seguida foi realizado o ataque com o seguinte comando:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Após o término, foi encontrada a combinação de usuário e senha (`msfadmin` / `msfadmin`) e o acesso foi validado.

![Ataque de força bruta no serviço FTP com Medusa](images/03-ataque-forca-bruta-ftp.png)

### Ataque ao serviço de Login Web
O primeiro passo foi abrir a página de login do site `http://192.168.56.101/dvwa/login.php`.
Já na página, abri o painel do desenvolvedor para verificar o que o site envia ao tentar fazer um login. Ao testar um login qualquer, foi identificada a mensagem de erro exibida quando o login falha (`Login failed`).

![Inspeção do formulário de login do DVWA no navegador](images/04-tentativa-login-dvwa.png)

Em seguida foi utilizado o comando abaixo para testar as combinações de senhas usando as *wordlists* já criadas:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

*(Observação: no teste prático, o Medusa marcou várias combinações como `[SUCCESS]` devido ao comportamento de redirecionamento da resposta HTTP do DVWA, o que reforçou a importância de validar as credenciais manualmente.)*
Ao validar o acesso, foi confirmada a combinação de usuário e senha (`admin` / `password`).

![Ataque ao login web do DVWA com Medusa](images/05-ataque-dvwa.png)

### Ataque ao serviço SMB
A técnica usada foi o *password spraying*, que é um ataque de força bruta mais discreto para evitar bloqueios por muitas tentativas, no qual testamos a mesma senha para múltiplos usuários.
O primeiro passo foi a enumeração com a ferramenta `enum4linux` usando o seguinte comando:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

O parâmetro `-a` ativa todas as técnicas de enumeração e o `tee` serve para gravar a saída do comando em um arquivo enquanto exibe no terminal.

![Enumeração SMB com enum4linux](images/06-enum4linux.png)

Então foram criadas duas *wordlists* específicas para o SMB (`smb_users.txt` com `user`, `msfadmin`, `service` e `senhas_spray.txt` com `password`, `123456`, `msfadmin`, `Welcome123`) e executado o seguinte comando:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

O parâmetro `-t 2` limita para 2 tentativas simultâneas (*threads*) por alvo, enquanto `-T 50` permite testar até 50 hosts em paralelo.

Foi identificado que o usuário `msfadmin` com a senha `msfadmin` possui acesso administrativo (`ADMIN$ - Access Allowed`).

![Password spraying em SMB com Medusa](images/07-forca-bruta-smb.png)

Em seguida o acesso foi validado listando os compartilhamentos com o `smbclient`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Validação de acesso SMB com smbclient](images/08-validacao-smb.png)

## 3. Como se proteger (Mitigação)

### Ataque ao serviço FTP
- Desativar o serviço caso não seja utilizado.
- Utilizar alternativas mais seguras e modernas (como SFTP ou FTPS).
- Utilizar política de senhas fortes.
- Utilizar bloqueio após muitas tentativas erradas.

### Ataque ao Formulário Web
- Implementar mecanismos de proteção como CAPTCHA.
- Autenticação em dois fatores (2FA).
- Bloqueio temporário após várias tentativas falhas.
- Limite de tentativas por IP (*rate limiting*).
- Políticas de senhas fortes.

### Ataque SMB
- Autenticação multifator (MFA).
- Senhas fortes e que expiram regularmente.
- Bloqueio de IPs após múltiplas tentativas de login.
- Monitoramento inteligente de logs e comportamento.
- Segmentação da rede.
- Auditorias regulares.
