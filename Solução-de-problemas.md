# Solução de problemas

[← Início](Home) · [Instalação e configuração](Instalação-e-configuração) · [Música e Lavalink](Música-e-Lavalink)

## O bot não inicia

- Confirme `node --version` (22.12.0 ou superior) e execute `npm install`.
- Verifique se `.env` existe e se `TOKEN` e `MONGO_URI` estão preenchidos.
- Leia a primeira mensagem de erro nos logs; erros de configuração costumam apontar a variável ausente.

## MongoDB não conecta

- Confirme URI, usuário e senha em `MONGO_URI`.
- No MongoDB Atlas, permita o IP da hospedagem na lista de rede.
- Verifique DNS e conectividade com o cluster; `DNS_RESULT_ORDER=ipv4first` pode ajudar em ambientes com problemas IPv6.

## Música não toca

- Verifique se o nó Lavalink está online e acessível pelo bot.
- Confirme host, porta, senha e configuração TLS.
- Assegure-se de que o bot pode conectar e falar no canal de voz.
- Confira logs do bot/Lavalink para erro de fonte ou handshake e teste outra URL.
- Alguns provedores exigem plugins ou configuração atualizados no servidor Lavalink.

## Dashboard não abre ou o OAuth falha

- Confira a porta configurada e se ela está liberada no ambiente de hospedagem.
- Compare `DASHBOARD_DOMAIN` e `DASHBOARD_CALLBACK` com o redirect URI do Discord Developer Portal.
- Em produção, use HTTPS e um `DASHBOARD_SESSION_SECRET` forte.
- Erro 403 pode indicar falha CSRF/origem; 429 significa que o limite por processo foi atingido.

## O comando não aparece

- Use `/help` ou `khelp` para ver comandos disponíveis no servidor.
- Confira se os comandos slash foram registrados e se o bot tem acesso ao servidor.
- O prefixo pode ter sido alterado; consulte a configuração do servidor.

Se o problema persistir, abra uma [Issue](https://github.com/Programador-jr/King/issues) com passos para reproduzir e logs relevantes, removendo tokens, senhas e dados privados.

[Voltar ao início](Home)
