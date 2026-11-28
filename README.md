# Kit de Senhas

Verifique a força da sua senha e gere senhas seguras, tudo direto no navegador. 

Sua senha **nunca sai do seu dispositivo**.

## O que faz

### Verificar senha
- Análise de força em tempo real usando a biblioteca [zxcvbn](https://github.com/dropbox/zxcvbn) (Dropbox), que avalia padrões reais de adivinhação, não apenas comprimento e variedade de caracteres.
- Estimativa de tempo de quebra em três cenários: ataque offline com hash rápido (10 bi de tentativas/s), offline com hash lento (10 mil/s) e ataque online sem limite (10/s).
- Checagem de vazamentos via API do [Have I Been Pwned](https://haveibeenpwned.com): descobre se a senha apareceu em vazamentos públicos conhecidos.
- Comparação contra um dicionário de senhas comuns em português (base [SambaTu](https://github.com/HideMeBr/SambaTu)) senhas brasileiras típicas que avaliações em inglês podem superestimar.
- Funciona offline: sem conexão, a análise de força continua disponível, somente a checagem de vazamentos fica indisponível.

### Gerar senha
- Senhas aleatórias criptograficamente seguras (Web Crypto API).
- Tamanho ajustável de 8 a 64 caracteres.
- Conjuntos de caracteres configuráveis individualmente (minúsculas, maiúsculas, números, especiais).
- Opção de garantir pelo menos um caractere de cada tipo selecionado.

## Privacidade: como a checagem de vazamentos não expõe sua senha

A consulta ao Have I Been Pwned usa **k-anonimato**:

1. A senha vira um hash SHA-1 no seu navegador.
2. Só os **5 primeiros caracteres** do hash são enviados ao servidor.
3. O servidor devolve todas as hashes conhecidas que começam com esses caracteres.
4. A comparação final acontece localmente, no seu navegador.

Em momento algum a senha em texto claro (ou o hash completo) é transmitida, salva ou registrada. Detalhes na página [`explicacao.html`](explicacao.html).
