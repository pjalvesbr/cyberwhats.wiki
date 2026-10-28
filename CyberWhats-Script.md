# CyberWhats Script (`.cws`)

O CyberWhats tem uma linguagem de scripts própria, inspirada nos scripts de IRC antigos. Com ela você cria comandos, responde automaticamente a mensagens, monta menus de botão direito e até jogos, como o Gama Game.

## Onde ficam

- Pasta: `%APPDATA%\CyberWhats\scripts`, um arquivo `.cws` por script.
- Editor: **Ferramentas > Editor de scripts** (**Alt+R**) ou `/scripts`. **Ctrl+S** salva e recarrega na hora.
- `/recarregar` recarrega todos os scripts (útil se você editou fora do app).
- Arquivos `.txt` / `.ini` nas subpastas viram **dados**: `$read(frases/cumulos.txt)` sorteia uma linha.
- Variáveis globais (`set %x`) ficam salvas em `scripts\variaveis.json`.
- Referência rápida dentro do app: `/ajuda scripts`.

Erros de script aparecem na janela Status (`* Script: ...`), com arquivo e linha.

## Primeiro exemplo

```
; comentário: linhas com ; são ignoradas

; cria o comando /oi
alias oi { say Olá $1 $+ ! }

; responde "bom dia" em qualquer canal
on *:TEXT:*bom dia*:#:{ msg # Bom dia, $nick $+ ! }

; menu de botão direito na nicklist
menu nicklist {
  Saudações
  .Dizer oi:oi $1
  .Abraçar:me abraça $1
}
```

## Blocos

### `alias`: comandos

```
alias nome { comandos }
alias nome comando-de-uma-linha
alias -l nome { ... }        ; -l = só pode ser chamado por outros scripts
```

Dentro do alias: `$1`, `$2`... são os parâmetros, `$1-` = do primeiro em diante, `$2-3` = do 2º ao 3º, `$0` = quantos. `$$1` para o script se o parâmetro faltar.
Com `return valor`, o alias também vira identificador: `$nome(a,b)`.

### `on`: eventos

```
on *:EVENTO:padrão:onde:{ comandos }
```

| Evento | Quando | Tem padrão? | Tem "onde"? |
|---|---|---|---|
| `TEXT` | alguém manda mensagem | sim | sim |
| `ACTION` | alguém manda `/me` | sim | sim |
| `INPUT` | você digita algo (antes de enviar; `halt` cancela) | não | sim |
| `JOIN` / `PART` / `KICK` | alguém entra / sai / é removido do grupo | não | sim |
| `CONNECT` / `DISCONNECT` | ao conectar / desconectar | não | não |
| `START` | quando o CyberWhats abre | não | não |

- **padrão**: texto com coringas: `*` (qualquer coisa), `?` (um caractere). Ex.: `*bom dia*`, `!dado*`.
- **onde**: `#` = qualquer canal, `?` = qualquer pvt, `*` = ambos, `#nome_do_canal` = um canal específico.
- Dentro do evento: `$nick` = quem mandou, `$chan` = canal, `$1-` = o texto.

### `menu`: botão direito

```
menu nicklist,channel {
  Rótulo:comando
  Submenu
  .Item:comando
  .Outro submenu
  ..Item:comando
  -
  $iif(%ligado,Desligar,Ligar):comando
}
```

Tipos: `nicklist` (nick na lista), `channel` (fundo do canal), `query` (fundo do pvt), `status`, `menubar` (menu **Comandos**). Cada `.` desce um nível de submenu; `-` é um separador. Rótulos aceitam identificadores; se o rótulo ficar vazio, o item some.
No menu do canal, itens que usam `$1` perguntam "Para quem?".

## Controle de fluxo

```
if ($1 == oi) { say olá }
elseif ($1 isnum) { say número! }
else { say ??? }

var %i = 1
while (%i <= 3) { echo -a volta %i | inc %i }

if (%x > 10) && ($nick isop #) { ... }
```

`|` separa comandos na mesma linha. Também existem `goto` / `:label`, `return`, `halt` (para tudo), `break`, `continue`.

### Operadores de condição

`==` `!=` `<` `>` `<=` `>=` · `isin` (contém) · `iswm` (coringa) · `isnum` (número, ou faixa `1-10`) · `isletter` · `isop` / `ison` (nick é admin / está no canal) · `istok` · `!` nega (`!isin`) · `&&` · `||`

## Variáveis

| Comando | O que faz |
|---|---|
| `var %x = 1, %y = abc` | variável local (some no fim do bloco) |
| `set %x valor` | variável global (salva em disco) |
| `unset %x` / `unset %jogo.*` | apaga |
| `inc %x [n]` / `dec %x [n]` | soma / subtrai |
| `%x` | lê a variável |
| `$+` | gruda textos: `abc $+ def` = `abcdef` |

## Comandos

| Comando | O que faz |
|---|---|
| `say texto` | manda no canal/pvt atual |
| `msg alvo texto` | manda para um canal ou nick |
| `me ação` / `describe alvo ação` | `* SeuNick ação` |
| `echo [-a\|-s] texto` | escreve só na sua tela (`-s` = no Status) |
| `timerNOME N segs comando` | repete N vezes a cada X segundos (`0` = sempre); `.timerNOME off` para |
| `timer -m 1 500 comando` | em milissegundos |
| `hmake` / `hadd` / `hinc` / `hdec` / `hdel` / `hfree` | tabelas de dados em memória |
| `writeini arquivo seção chave valor` / `remini` | arquivos `.ini` |
| `write arquivo texto` | acrescenta uma linha num arquivo de dados |
| `kick # nick`, `mode # +o nick`, `topic # texto` | administração do grupo |
| qualquer comando do CyberWhats | `join`, `query`, `whois`, `away`... |
| `beep` / `splay` | som |
| `noop`, `haltdef` | não fazem nada / cancelam o padrão |

Comando com `.` na frente (`.timer`) roda em silêncio.

## Identificadores

| Grupo | Identificadores |
|---|---|
| Contexto | `$me` `$nick` `$chan` `#` `$target` `$active` `$version` `$network` `$event` |
| Texto | `$len` `$upper` `$lower` `$left` `$right` `$mid` `$pos` `$replace` `$remove` `$strip` `$str` `$chr` `$asc` `$semacento` |
| Tokens | `$gettok` `$numtok` `$addtok` `$deltok` `$remtok` `$findtok` `$istok` `$instok` `$puttok` `$sorttok` `$wildtok` |
| Números | `$calc` `$rand` `$int` `$round` `$abs` `$sqrt` `$ceil` `$floor` `$min` `$max` `$base` |
| Data/hora | `$time` `$date` `$fulldate` `$day` `$ctime` `$asctime` `$duration` `$ticks` |
| Dados | `$read` `$lines` `$exists` `$readini` `$hget` `$var` `$timer` |
| Lógica | `$iif(cond,sim,não)` `$null` `$true` `$false` `$v1` `$v2` `$result` |
| Perguntar | `$?="pergunta"` (caixa de texto), `$!="pergunta"` (sim/não) |
| Outros | `$nick(#,N)` (N-ésimo participante, `0` = total), `$topic` `$away` `$awaymsg` `$window` `$encode` `$decode` |

Exemplos:

```
$calc(2 + 3 * 4)               ; 14
$gettok(a.b.c,2,46)            ; b   (46 = código do ponto)
$replace(oi mundo,mundo,povo)  ; oi povo
$time(HH:nn)                   ; 21:45
$read(frases/cumulos.txt)      ; linha aleatória
$read(dados/lista.txt,3)       ; linha 3
$iif($nick isop #,admin,comum)
```

## Testar na hora

Digite `//` seguido do comando para executar avaliando identificadores:

```
//echo -a $calc(6*7) $me $time
//say Tô no $chan desde $time(HH:nn)
```

## Exemplos prontos

### Dado

```
on *:TEXT:!dado*:#:{
  msg # $nick jogou o dado e tirou $rand(1,6) $+ !
}
```

### Boas-vindas

```
on *:JOIN:#:{ msg # Seja bem-vindo(a), $nick $+ ! }
```

### Contador de mensagens

```
on *:TEXT:*:#:{ hinc msgs $nick }
alias contagem { echo -a $1 mandou $hget(msgs,$1) mensagens }
; uso: /contagem Maria
```

### Palavra proibida (só avisa você)

```
on *:TEXT:*palavrão*:#:{ echo -a *** $nick falou palavrão no $chan }
```

### Lembrete

```
alias lembrar { .timerlembrete 1 $calc($1 * 60) echo -a *** LEMBRETE: $2- }
; uso: /lembrar 10 tirar a pizza do forno
```

Para ver scripts maiores, abra o `frases.cws` e o `gamagame.cws` no editor.

## O que não tem

Janelas de diálogo personalizadas, sockets, DCC, `raw`/`ctcp` e desenhos não existem no WhatsApp e são ignorados.
