# Personalizar

## Opções (Alt+O)

**Ferramentas > Opções** reúne:

- **Geral**: timestamp `[HH:nn:ss]`, sons, balões de aviso do Windows, auto-join de todos os grupos, LUSERS/MOTD ao conectar, **contatos recentes ao conectar**.
- **Mídia**: mostrar figurinhas, fotos, vídeos e áudios no chat; baixar automaticamente; tamanho máximo de vídeo.
- **Privacidade**: confirmação de leitura, "digitando...".
- **Motor**: whatsmeow (padrão, recomendado) ou WhatsApp Web (alternativo). Trocar reinicia o app.
- **Away**: mensagem padrão e resposta automática nos pvts.

## Temas, fonte e tamanho

- **Ferramentas > Temas / Cores**: **Padrão** (CyberScript), **Clássico** (fundo branco) e **Dark**.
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
- **Ferramentas > Notify List**: avisa quando o contato fica online.
- **Ferramentas > Ignore List**: esconde as mensagens de alguém.
- **Away**: `/away almoçando` guarda os pvts recebidos na janela **@Away**; `/back` volta.
