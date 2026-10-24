# Instalação e configuração

[← Início](Home) · [Música e Lavalink](Música-e-Lavalink) · [Solução de problemas](Solução-de-problemas)

## Requisitos

- Node.js 22.12.0 ou superior e npm.
- MongoDB local ou Atlas.
- Aplicação e bot criados no [Discord Developer Portal](https://discord.com/developers/applications).
- Um servidor Lavalink para habilitar reprodução de música.

## Instalar o bot

```bash
git clone https://github.com/Programador-jr/King.git
cd King
npm install
```

Copie `.env.example` para `.env` e preencha as credenciais necessárias. Não publique o arquivo `.env`.

## Variáveis principais

| Variável | Uso |
| --- | --- |
| `TOKEN` | Token do bot Discord. |
| `MONGO_URI` | URI de conexão do MongoDB. |
| `LAVALINK_LOCAL` | Quando `true`, conecta apenas ao nó local definido abaixo. |
| `LAVALINK_HOST` | Host do servidor Lavalink local. |
| `LAVALINK_PORT` | Porta do servidor Lavalink local. |
| `LAVALINK_SECURE` | `true` quando a conexão local usa TLS. |
| `LAVALINK_PASSWORD` | Senha configurada no servidor Lavalink. |
| `DASHBOARD_CLIENT_ID` / `DASHBOARD_CLIENT_SECRET` | Credenciais OAuth2 Discord para o dashboard. |
| `DASHBOARD_DOMAIN` | URL base do dashboard. |
| `DASHBOARD_CALLBACK` | URL de callback OAuth2, normalmente `/callback`. |
| `DASHBOARD_SESSION_SECRET` | Segredo aleatório longo para assinar sessões. |
| `PORT` | Porta HTTP usada pelo dashboard. |

As integrações Spotify, Vagalume e Top.gg são opcionais. Consulte `.env.example` para a lista completa e os valores de exemplo.

## OAuth do Discord

1. Crie ou selecione a aplicação no Developer Portal.
2. Configure a URL de redirecionamento para corresponder exatamente a `DASHBOARD_CALLBACK` (por exemplo, `http://localhost:5000/callback` em desenvolvimento).
3. Copie o Client ID e o Client Secret para o `.env`.
4. Em produção, use domínio HTTPS e um `DASHBOARD_SESSION_SECRET` aleatório com pelo menos 32 caracteres.

## Iniciar

```bash
npm start       # execução normal
npm run dev     # desenvolvimento com recarga automática
```

O bot conecta-se ao Discord, carrega comandos e eventos e inicia o dashboard na porta configurada. O dashboard usa sessões em memória; elas são perdidas ao reiniciar e não são compartilhadas entre várias instâncias.

## Lavalink local

O serviço Lavalink é mantido separadamente no projeto [King-Lavalink](https://github.com/Programador-jr/King-Lavalink). Siga o README de lá para instalar Java e configurar o plugin de origem do YouTube. No King, preencha `LAVALINK_LOCAL`, `LAVALINK_HOST`, `LAVALINK_PORT`, `LAVALINK_SECURE` e `LAVALINK_PASSWORD` conforme a instância. Com `LAVALINK_LOCAL=true`, o bot ignora `botconfig/lavalink.json`.

[Voltar ao início](Home)
