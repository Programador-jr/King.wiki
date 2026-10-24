# Dashboard e moderação

[← Início](Home) · [Instalação e configuração](Instalação-e-configuração) · [Comandos](Comandos) · [Solução de problemas](Solução-de-problemas)

## Dashboard

O painel web usa login OAuth2 do Discord. Configure as credenciais, domínio, callback e segredo de sessão no `.env`; os valores devem corresponder aos cadastrados no Developer Portal. Em desenvolvimento, o endereço padrão é `http://localhost:5000`.

O painel oferece configurações do servidor, controles da fila, tickets e recursos de moderação. O acesso depende de o usuário estar autenticado e possuir permissões no servidor.

### Sessões e proxy

As sessões são armazenadas em memória: reiniciar o processo invalida os logins, e várias instâncias não compartilham sessões. Use uma instância do dashboard até configurar um armazenamento persistente compatível com a hospedagem. Ative `DASHBOARD_TRUST_PROXY=1` somente atrás de um proxy reverso confiável.

Requisições que alteram dados usam proteção CSRF e verificações de origem. Erros 403 podem indicar token CSRF inválido ou requisição de origem diferente; 429 indica limite de requisições excedido.

## Auto-Moderação

Configure regras, filtros e penalidades a partir dos recursos administrativos do bot e do dashboard. Teste alterações em um servidor de desenvolvimento e conceda ao bot somente as permissões necessárias para as ações configuradas.

## Tickets

O painel permite configurar categorias e mensagens de atendimento. O dono do ticket pode fechar ou reabrir o próprio ticket; suporte configurado e administradores podem atuar em qualquer ticket. A exclusão de tickets fechados fica restrita à equipe de suporte e administradores.

## Boas práticas

- Use HTTPS em produção e mantenha as URLs OAuth consistentes.
- Guarde credenciais apenas em variáveis de ambiente.
- Limite o acesso administrativo e confira cargos/permissões do bot.
- Consulte a página [[Instalação e configuração]] para preparar o `.env`.

[Voltar ao início](Home)
