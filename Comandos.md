# Comandos

Todos os comandos começam com `/`. Digite na caixa de texto de qualquer janela. No app, `/ajuda` mostra esta lista.

## Lista completa (ordem alfabética)

| Comando | O que faz |
|---|---|
| `/about` | sobre o CyberWhats |
| `/ajuda scripts` | referência da linguagem CyberWhats Script |
| `/apagar` | apaga para todos a sua última mensagem (ou a selecionada com duplo-clique) |
| `/apelido <alvo> <apelido>` | apelido local p/ contato, #canal ou "eu" (só no CyberWhats) |
| `/assunto <nome>` | renomeia o grupo |
| `/atualizar` | procura uma versão nova do CyberWhats |
| `/atalhos` | lista os atalhos de teclado |
| `/autojoin on\|off\|agora` | entra em todos os grupos ao conectar |
| `/away [msg] /back` | marca/desmarca away |
| `/buscar <texto>` | procura em todas as conversas (histórico e logs); duplo-clique no resultado abre a conversa |
| `/clear` | limpa a janela |
| `//comando` | executa avaliando $identificadores e %variáveis |
| `/contatos [filtro]` | lista seus contatos (pvt com duplo-clique) |
| `/convite` | mostra o link de convite do grupo |
| `/dicas` | dica do CyberScript |
| `/disconnect /logout` | desconecta / encerra a sessão |
| `/echo <texto>` | escreve só na sua tela |
| `/editar [novo texto]` | edita a sua última mensagem de texto (até 15 min depois de enviar) |
| `/encaminhar` | encaminha a última mensagem (ou a selecionada) para até 5 conversas |
| `/enquete Pergunta? \| op1 \| op2` | cria uma enquete (`-m` no começo: várias respostas); clique nas opções para votar |
| `/enviar` | envia arquivo (DCC Send) — ou arraste para a janela, ou cole uma imagem com Ctrl+V |
| `/figurinhas` | abre suas figurinhas: favoritas do WhatsApp, recebidas e as suas (Ctrl+Shift+Espaço) |
| `/frase [categoria]` | frase aleatória (cumulos, sogra, peido, taglines...) — script frases.cws |
| `/gama [on\|off\|placar\|pular]` | Gama Game no canal atual — script gamagame.cws |
| `/gama pontos\|tempo\|intervalo N` | configura o Gama Game |
| `/gravar` | grava uma mensagem de voz (de novo: envia; Esc cancela) — ou o botão do microfone |
| `/ignore <nick>` | ignora mensagens (/unignore desfaz) |
| `/icones [moderno\|classico]` | alterna entre ícones modernos e clássicos |
| `/interface <px> /fonte <px>` | tamanho da interface / do bate-papo |
| `/invite <número>` | adiciona ao grupo atual |
| `/join #grupo` | abre a janela de um grupo (canal) |
| `/kick <nick>` | remove do grupo |
| `/kickfrase <nick>` | kicka com uma frase aleatória — script frases.cws |
| `/list [filtro] \| on \| off` | lista seus grupos (on/off: abrir ao conectar) |
| `/log /recebidos` | abre pastas |
| `/lusers` | estatísticas: canais, contatos, usuários |
| `/me <ação>` | envia uma ação (* nick ação) |
| `/meunick <apelido>` | seu apelido local |
| `/motd` | mostra a mensagem do dia (MOTD) |
| `/msg <nick\|número> <texto>` | envia mensagem privada |
| `/names` | lista os participantes do canal |
| `/nick <novo>` | muda seu nome no WhatsApp |
| `/notify <nick>` | avisa quando o contato ficar online (/unnotify desfaz) |
| `/op /deop <nick>` | promove/rebaixa admin |
| `/opcoes` | abre as opções (Alt+O) |
| `/part` | fecha a janela atual |
| `/query <nick\|número>` | abre um pvt |
| `/quitfrase` | manda uma frase de quit — script frases.cws |
| `/r <texto>` | responde ao último pvt |
| `/reagir [emoji]` | reage à última mensagem recebida (sem emoji abre a lista; `-` tira) |
| `/recado <texto>` | muda seu recado (status) |
| `/recarregar` | recarrega todos os scripts (.cws) |
| `/recentes [N] \| on \| off` | contatos com quem você falou por último (on/off: abrir ao conectar) |
| `/sairgrupo` | sai de verdade do grupo atual |
| `/say <texto>` | envia texto (mesmo começando com /) |
| `/scripts [nome]` | abre o editor de scripts (Alt+R) |
| `/server [número]` | conecta (QR ou código) |
| `/tema [nome] [scheme]` | troca o tema (sem nome: lista os 22 temas do CyberScript) |
| `/tile /cascade` | organiza as janelas |
| `/topic [texto]` | mostra ou muda a descrição do grupo |
| `/web` | mostra o WhatsApp Web original (só no motor antigo) |
| `/whois [nick]` | informações do contato |

## Atalhos de comando

| Atalho | Equivale a |
|---|---|
| `/j` | `/join` |
| `/q` | `/query` |
| `/m` | `/msg` |
| `/w` | `/whois` |
| `/k` | `/kick` |
| `/t` | `/topic` |
| `/s` | `/server` |
| `/users`, `/who` | `/contatos` |

## Nicks e números

Onde o comando pede `<nick>`, você pode usar:

- o nick como aparece no CyberWhats (espaços viram `_`, por exemplo `Maria_Silva`);
- só o começo do nick (`/query mar` acha `Maria_Silva`);
- o número com DDI (`/query +5519999999999`).

## Formatação

| Você digita | Aparece no WhatsApp |
|---|---|
| **Ctrl+B** texto **Ctrl+B** | `*negrito*` |
| **Ctrl+I** texto **Ctrl+I** | `_itálico_` |
| `/me dá um abraço` | `* SeuNick dá um abraço` |
| `@5519999999999` | menção ao contato |

Cores (Ctrl+K) aparecem só no CyberWhats; o WhatsApp não tem cores.

## Comandos que vêm dos scripts

`/frase`, `/kickfrase`, `/quitfrase` e `/gama` são criados pelos scripts que já vêm com o app. Veja [[Frases e Gama Game]]. Scripts que você criar também podem adicionar comandos novos: veja [[CyberWhats Script]].
