# santander-ciberseguranca-bruteforce-dio
Documentação de laboratório isolado, análise de cenários de força bruta (FTP, Web, SMB) e medidas de mitigação - Bootcamp DIO.

# 🛡️ Análise de Cenários de Força Bruta e Medidas de Mitigação

Projeto desenvolvido como parte do **Bootcamp Santander Cibersegurança - Do Zero à Prática (DIO)**.
        
## 1. Objetivo do Projeto
Consolidar o conteúdo aprendido no bootcamp sobre ataques Brute Force e descoberta de senhas, entendendo seus riscos e formas de proteção, e com objetivo principal de documentar e demonstrar minha evolução em Cibersegurança.

## 2. Arquitetura e Segurança do Laboratório
Utilizar máquinas virtuais na aprendizagem garante mais proteção ao computador principal e maior liberdade ao erro. Além disso, manter os testes em uma rede isolada (Host-Only) é essencial, pois realizar testes em redes reais ou sistemas de terceiros sem autorização vai totalmente contra os princípios de um Hacker Ético.
## 3. Cenários Estudados (Visão Conceitual)
* FTP (File Transfer Protocol):O FTP é um protocolo utilizado para transferência de arquivos entre sistemas. Como na versão tradicional não há criptografia, o uso de senhas frágeis abre espaço para descoberta de credenciais e acessos indevidos.
* * **Formulário Web (DVWA):** Em aplicações web sem proteção adequada (simuladas no ambiente vulnerável DVWA), ferramentas automatizadas como o Medusa utilizam wordlists (listas de usuários e senhas comuns) para testar diversas combinações de login em sequência, permitindo verificar se o formulário falha em bloquear tentativas excessivas.
* **SMB (Server Message Block) e Password Spraying**:O SMB é um protocolo de compartilhamento de arquivos e recursos em rede. Nesse cenário, a enumeração de usuários identifica contas válidas (por exemplo, por meio de respostas diferentes como "senha inválida"). Já o Password Spraying é uma técnica mais cautelosa que testa uma mesma senha comum contra vários usuários diferentes, evitando atingir o limite de tentativas e bloquear as contas.

## 4. Medidas de Prevenção e Mitigação (Como Proteger)
* **Política de Senhas Fortes e Únicas:** Utilizar senhas longas com letras, números e caracteres especiais, evitando reutilização de senhas entre serviços ou senhas padrão/comuns (dificultando *Brute Force* e *Password Spraying*).
* **Autenticação Multifator (MFA / 2FA):** Habilitar verificação em duas etapas, preferencialmente via aplicativo autenticador, garantindo que a senha sozinha não baste para invadir a conta.
* **Bloqueio e Limitação de Tentativas (*Rate Limiting* / *Lockout*):** Limitar a quantidade de tentativas de login por minuto ou por IP (usando ferramentas como *Fail2Ban* no Linux) para travar automações.
* **Mensagens de Erro Genéricas:** Evitar respostas como *"senha inválida"* que entregam que o usuário existe; usar sempre *"Usuário ou senha inválidos"* para impedir a enumeração de usuários.
* **Monitoramento e Logs:** Registrar e monitorar falhas repetidas de login para identificar rapidamente tentativas de invasão ou *Password Spraying*.
* **Proteção de Protocolos:** Substituir o FTP tradicional por **SFTP** (criptografado via SSH) e restringir o acesso ao **SMB** apenas à rede interna ou via VPN.
## 5. Aprendizados e Próximos Passos
* **Principais conquistas:** Ganhei liberdade e confiança para operar o terminal (Shell/Linux), aprendi conceitos essenciais de *phishing* para o dia a dia, aprofundei conhecimentos sobre DNS, VPN e sobre como a internet e as requisições chegam aos servidores, além de compreender na prática como funciona um ataque e a diferença fundamental entre um atacante e um **Hacker Ético**.
* **Próximos passos:** Após concluir o bootcamp, vou montar o ambiente completo no VirtualBox com Kali Linux e máquinas-alvo em rede isolada para praticar esses testes em laboratório e continuar alimentando meu GitHub com novos estudos.
