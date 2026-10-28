# Frases e Gama Game

O CyberWhats já vem com dois scripts do CyberScript 3.2, só em texto. Eles ficam em `%APPDATA%\CyberWhats\scripts` e podem ser editados no editor de scripts (**Alt+R**).

## Frases (`frases.cws`)

### Pelos menus

- **Botão direito num nick** (nicklist) ou **dentro de um pvt** > **Frases**:
  - **Amor**: carinhos, declarações, cantadas românticas
  - **Bebidas**: cerveja, whisky, refrigerante...
  - **Cantadas**
  - **Inimigos**: a zoeira clássica de IRC (piano na cabeça, Hora do Brasil, Sílvio Santos o domingo inteiro...)
  - **Aleatórias**: pensamentos, cúmulos, bêbados, aula de inglês, sogra, taglines...
- **Botão direito no fundo do canal** > **Frases**: o mesmo menu; as frases que são para alguém perguntam **"Para quem?"** (se um nick estiver selecionado na nicklist, ele já vem preenchido).
- **Nicklist > Kick com frase**: manda uma frase de kick e remove a pessoa do grupo (precisa ser admin).

As ações vão para o WhatsApp como `* SeuNick abraça Fulano forte!`.

### Por comando

| Comando | O que faz |
|---|---|
| `/frase` | lista as categorias |
| `/frase cumulos` | manda uma frase aleatória da categoria |
| `/kickfrase Fulano` | frase de kick + remove do grupo |
| `/quitfrase` | manda uma frase de "quit" (sem sair de nada) |

As frases ficam em `scripts\frases\*.txt`, uma por linha. Dá para editar, apagar ou criar categorias novas: um arquivo novo `scripts\frases\minhas.txt` já funciona com `/frase minhas`.

## Gama Game (`gamagame.cws`)

Jogo de temas: o CyberWhats dá um tema e escolhe **5 respostas secretas**. Quem digitar uma delas primeiro no canal marca ponto. Quem chegar aos pontos combinados vence.

1. Entre no grupo e digite `/gama on` (ou botão direito no canal > **Gama Game > Iniciar neste canal**).
2. O tema aparece: `::: Tema do Gama Game: CAPITAIS BRASILEIRAS`.
3. Todo mundo responde no chat. Acertos aparecem na hora: `::: Maria acertou a resposta 2 (Recife) - Restam 3 respostas. <Maria=1>`.
4. No fim do tempo (ou quando acertarem as 5), saem as respostas e o placar, e começa outro tema.

| Comando | O que faz |
|---|---|
| `/gama on` / `/gama off` | inicia / encerra no canal atual |
| `/gama placar` | mostra o placar |
| `/gama pular` | pula o tema atual |
| `/gama pontos 12` | pontos para vencer (padrão 12) |
| `/gama tempo 60` | segundos por tema (padrão 60) |
| `/gama intervalo 15` | segundos entre temas (padrão 15) |

Acentos e maiúsculas não importam (`sao paulo` = `São Paulo`). Suas próprias respostas também contam.

São 154 temas em `scripts\gamagame\temas.txt`, um por linha: `Tema|resposta1|resposta2|...` (no mínimo 5 respostas). Dá para adicionar os seus.

## Voltar ao original

No editor de scripts (**Alt+R**), selecione o script e clique em **Restaurar padrão**. Scripts que você não editou são atualizados sozinhos quando sai versão nova do CyberWhats.
