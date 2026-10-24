# Desenvolvimento e contribuição

[← Início](Home) · [Instalação e configuração](Instalação-e-configuração) · [Comandos](Comandos)

## Estrutura do projeto

- `commands/` e `slashCommands/`: comandos de prefixo e slash, organizados por categoria.
- `handlers/`: lógica compartilhada de música, eventos, comandos, tickets e dashboard.
- `events/`: eventos do Discord.
- `dashboard/`: rotas, vistas EJS, conteúdo e arquivos estáticos do painel.
- `databases/`: acesso a dados e persistência.
- `botconfig/`: configurações públicas e padrões do bot.
- `tests/`: testes automatizados com o runner nativo do Node.js.

## Fluxo recomendado

1. Faça fork ou clone do repositório.
2. Crie uma branch para sua alteração.
3. Instale dependências com `npm install`.
4. Execute a validação pertinente (por exemplo, `npm test` para a suíte completa).
5. Faça commits claros e abra um pull request descrevendo comportamento esperado e alterações.

## Scripts

| Comando | Uso |
| --- | --- |
| `npm start` | Iniciar o bot. |
| `npm run dev` | Iniciar com recarga automática via nodemon. |
| `npm test` | Executar os testes com `node --test`. |

## Segurança

Nunca envie `.env`, tokens, senhas, URLs privadas de webhook ou dumps com dados de usuários. Para vulnerabilidades, siga as instruções em [SECURITY.md](https://github.com/Programador-jr/King/blob/master/SECURITY.md) em vez de publicar detalhes em Issues.

## Pull requests

Inclua contexto do problema, resumo da solução, passos para testar e qualquer limitação conhecida. Mantenha cada PR focado e atualizado com a branch de destino.

[Voltar ao início](Home)
