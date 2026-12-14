# kali-medusa-bruteforce023
Desafio DIO: ataques de força bruta com Kali Linux e Medusa em ambiente controlado


# Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático do desafio de cibersegurança da DIO (bootcamp Santander). O objetivo é simular ataques de força bruta e password spraying em ambiente controlado, usando o Kali Linux como máquina atacante e o Metasploitable 2 e o DVWA como alvos vulneráveis, para entender como esses ataques funcionam e como se defender deles.

O curso abordou os principais tipos de ataques de autenticação, ferramentas como Hydra, Ncrack, John, WPScan, Patator e Medusa, e cenários de ataque em serviços FTP, formulários web e SMB.

## Ambiente

- **Virtualização:** VirtualBox
- **Máquina atacante:** Kali Linux
- **Máquinas alvo:** Metasploitable 2 e DVWA (executado no Metasploitable 2)
- **Rede:** rede interna (host-only), com as duas VMs na mesma sub-rede

Todos os testes foram feitos em ambiente isolado e controlado.

## Ataque de força bruta em FTP

**Ferramenta:** Medusa

**O que foi feito:** preparei uma lista de usuários e uma lista de senhas, e configurei o Medusa para testar as combinações contra o serviço FTP do Metasploitable 2 até encontrar uma credencial válida.

!
[Ataque FTP]
(<img width="961" height="714" alt="Captura de tela 2026-12-14 201820" src="https://github.com/user-attachments/assets/80e12c5e-3214-4a76-a939-4ea3f14afe0f" />
)



## Ataque de força bruta em formulário web (DVWA)

**Ferramenta:** Medusa com o módulo `web-form`

**O que foi feito:** configurei o Medusa para enviar tentativas de login ao formulário do DVWA, usando uma lista de usuários e uma lista de senhas. A ferramenta identifica a resposta correta pela mensagem de falha exibida pelo sistema quando o login não funciona, e testa as combinações até encontrar uma credencial válida.


## Ataque em cadeia: enumeração e password spraying em SMB

**Etapa 1, enumeração de usuários:** identifiquei os usuários do serviço SMB com MEDUSA

**Etapa 2, password spraying:** testei uma mesma senha comum contra todos os usuários encontrados, evitando bloqueios por muitas tentativas no mesmo usuário.

**Etapa 3, validação do acesso:** confirmei a credencial acessando o serviço SMB.



## Mitigações

- **Senhas fortes e únicas:** evitar senhas comuns e presentes em listas públicas.
- **Bloqueio após tentativas falhas:** limitar o número de tentativas e aplicar bloqueio temporário.
- **Autenticação multifator (MFA):** mesmo com a senha descoberta, o acesso exige um segundo fator.
- **Desativar serviços desnecessários:** fechar portas como FTP e SMB quando não forem usadas.
- **Monitoramento de logs:** detectar muitas tentativas de login em curto intervalo, com ferramentas como Fail2ban.
- **Protocolos seguros:** usar SFTP no lugar de FTP e criptografia em conexões de login.

## Aprendizados

Com este projeto entendi como ataques de força bruta e password spraying exploram senhas fracas e a falta de limites de tentativa. Também percebi que a combinação de enumeração e teste de senhas comuns pode ser eficaz em sistemas mal configurados. Do lado da defesa, a principal lição é que senhas fortes, bloqueio de tentativas e MFA fazem diferença real na proteção de um serviço.






