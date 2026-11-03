# Personalizar

## Opções (Alt+O)

**Ferramentas > Opções** reúne:

- **Geral**: timestamp `[HH:nn:ss]`, sons, balões de aviso do Windows, auto-join de todos os grupos, LUSERS/MOTD ao conectar, **contatos recentes ao conectar**.
- **Geral**: também dá para desligar a consulta do IP público (feita num serviço externo).
- **Mídia**: mostrar figurinhas, fotos, vídeos e áudios no chat; prévia de links (as dos links recebidos só carregam ao clicar); baixar automaticamente; tamanho máximo de vídeo.
- **Privacidade**: confirmação de leitura, "digitando...".
- **Motor**: whatsmeow (padrão, recomendado) ou WhatsApp Web (alternativo). Trocar reinicia o app.
- **Windows**: minimizar para a bandeja, o X deixar rodando na bandeja, iniciar junto com o Windows, avisar quando sair versão nova.
- **Away**: mensagem padrão e resposta automática nos pvts.

## Temas, fonte e tamanho

- **Ferramentas > Temas / Cores** (Theme Manager): **Padrão** (o tema padrão do CyberScript, do xBinho), **Clássico** (fundo branco), **Dark** e os outros **temas originais do CyberScript**: BitchX, Blue, Calm Blue, Dark, Focalize, Fox, Fragma, Fun-Style, GirlStyle, Hysteria, Monolith, Nature, Popua, Rustic Ash, SbIRC, Seeper, SubSeven, Syntax, Waste, Winter e eXagon. Cada um traz cores, formato das mensagens e timestamp próprios; vários têm **schemes** (variações de cor — o Winter tem 15). O Theme Manager mostra a prévia, o autor e a descrição; **Aplicar** testa sem fechar.
- Pelo teclado: `/tema` lista todos; `/tema winter blood` aplica o Winter com o scheme Blood; `/tema padrao` volta ao padrão.
- **Ícones**: modernos (padrão) ou clássicos do CyberScript, no mesmo Theme Manager ou com `/icones moderno` / `/icones classico`.
- `/fonte 18`: tamanho do texto do bate-papo.
- `/interface 15`: tamanho de menus, botões e barras.

## Apelidos locais

Nomes que só existem no CyberWhats (não mudam nada no WhatsApp) e ficam salvos:

- `/meunick Bone`: seu apelido. É ele que vai no `/me` (`* Bone dá um abraço`).
- `/apelido Maria Mozão`: apelido para um contato.
- `/apelido #Familia_Silva #familia`: apelido para um canal.
- Também pelo botão direito no nick / na janela > **Definir apelido local...**

Para mudar seu nome de verdade no WhatsApp, use `/nick` (e `/recado` para o recado/status).

## MOTD (mensagem do dia)

Aparece ao conectar, no estilo BRASnet.

- `/motd`: mostra de novo.
- `/motd editar`: abre o arquivo `motd.txt` no Bloco de Notas.
- `/motd padrao`: volta ao original.

Dentro do `motd.txt`:

| Código | Vira |
|---|---|
| `{me}` `{num}` | seu nick / número |
| `{server}` `{versao}` | servidor / versão do CyberWhats |
| `{data}` `{hora}` | data / hora |
| `{canais}` | seus grupos mais ativos |
| `{b}` `{u}` `{i}` `{o}` | negrito, sublinhado, itálico, normal |
| `{c4}` / `{c4,1}` | cor (0 a 15) / cor e fundo |
| `{center}` | centraliza a linha |

Linhas começando com `#` são ignoradas.

## Listas

- **Favoritos > Auto-Join**: grupos que abrem sozinhos ao conectar (ou todos, com `/autojoin on`).
- **Ferramentas > Notify List**: avisa quando o contato fica online. Mostra todos os seus contatos: é só marcar (dá para filtrar por nome ou número, ou usar "Outro número...").
- **Ferramentas > Ignore List**: esconde as mensagens de alguém (mesma lista com caixinhas).
- **Away**: `/away almoçando` guarda os pvts recebidos na janela **@Away**; `/back` volta.
