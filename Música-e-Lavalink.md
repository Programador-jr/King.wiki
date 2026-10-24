# Música e Lavalink

[← Início](Home) · [Instalação e configuração](Instalação-e-configuração) · [Comandos](Comandos) · [Solução de problemas](Solução-de-problemas)

## Como funciona

O King usa Lavalink para resolver e transmitir áudio. O processo do bot precisa alcançar pelo menos um nó Lavalink configurado. Em instalações locais, o serviço é mantido no repositório [King-Lavalink](https://github.com/Programador-jr/King-Lavalink); em hospedagem, configure os nós em `botconfig/lavalink.json` ou use a configuração local descrita em [Instalação e configuração](Instalação-e-configuração).

## Reprodução e fila

- Use `/music play` ou o comando de prefixo `kplay` seguido do nome da música ou URL aceita pelo provedor.
- Uma pesquisa por texto seleciona apenas o primeiro resultado, evitando que candidatos de pesquisa encham a fila como se fossem uma playlist.
- Um link que resolve para playlist mantém suas faixas na fila.
- Use `/queue` para consultar a fila e os comandos de fila para remover, mover ou limpar itens.
- Reprodução depende das fontes e plugins instalados no Lavalink. Se a resolução falhar, confira os logs do nó e a compatibilidade do link.

## Comandos de música

Consulte a página [[Comandos]] para os nomes e funções dos comandos de reprodução, controles, letras e filtros.

## Autoplay e repetição

Autoplay e repetição são controles diferentes: a repetição pode manter a música atual ou a fila; autoplay tenta continuar a reprodução quando não há itens restantes. Os controles de música no Discord também permitem alterar essas opções.

## Nós Lavalink

O cliente mantém a seleção entre os nós disponíveis e pode trocar de nó quando encontra problemas de busca ou conexão. Verifique se host, porta, senha e TLS correspondem à configuração do servidor. Nunca coloque senhas reais em arquivos versionados.

## Diagnóstico rápido

1. Confirme que o bot e o servidor Lavalink estão online.
2. Verifique as credenciais e permissões para conectar e falar no canal de voz.
3. Consulte os logs do bot e do Lavalink para erros de handshake ou origem de áudio.
4. Teste uma faixa pública curta e depois o link que apresentou falha.
5. Veja [[Solução de problemas]] para verificações adicionais.

[Voltar ao início](Home)
