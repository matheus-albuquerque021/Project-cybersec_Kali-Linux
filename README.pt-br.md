# Project Cybersec — Laboratório Kali Linux

BR [Versão em Portugês](./README.pt-br.md)

## Descrição do desafio
Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (Metasploitable2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

## Ambiente
- VMs: Kali Linux (atacante) + Metasploitable2 (alvo)
- VirtualBox, rede interna host-only

## Cenários testados
- [`/medusa`](./medusa) — Força bruta em FTP
- [`/dvwa`](./dvwa) — Automação de tentativas em formulário web (DVWA)
- [`/smb`](./smb) — Password spraying + enumeração de usuários via SMB

## Metodologia
Wordlists simples, comandos utilizados, validação de acessos e recomendações de mitigação.

## Recomendações de mitigação
**FTP (força bruta com Medusa):**
- Desabilitar acesso FTP anônimo e credenciais padrão/fracas (ex: msfadmin, admin, root com senhas simples).
- Aplicar políticas de senha forte (tamanho mínimo, complexidade, sem palavras de dicionário).
- Implementar bloqueio de conta após um número limitado de tentativas falhas.
- Substituir FTP simples por SFTP/FTPS para criptografar credenciais em trânsito.
- Monitorar e alertar sobre falhas de autenticação repetidas (fail2ban ou equivalente).

**DVWA (força bruta em formulário web):**
- Implementar rate limiting e CAPTCHA nos formulários de login.
- Usar bloqueio de conta ou atraso progressivo após tentativas falhas.
- Aplicar autenticação multifator (MFA) sempre que possível.
- Evitar mensagens de erro detalhadas que revelem se um usuário existe ou não.

**SMB (password spraying / enumeração):**
- Desabilitar SMBv1 e restringir enumeração anônima (política RestrictAnonymous).
- Aplicar senhas fortes e únicas, evitando credenciais compartilhadas/padrão entre contas.
- Monitorar múltiplas tentativas de login falhas em várias contas em curto espaço de tempo (padrão de spraying).
- Segmentar a rede e restringir o acesso SMB apenas aos hosts necessários.

**Geral:**
- Aplicar o princípio do menor privilégio em todas as contas.
- Manter sistemas e serviços atualizados com patches de segurança.
- Registrar e monitorar centralmente as tentativas de autenticação em todos os serviços.

## Autor
Matheus Albuquerque
