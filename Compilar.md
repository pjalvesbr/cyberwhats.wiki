# Compilar

## Requisitos

- **Node.js 20+**
- **Go 1.26+** (só para recompilar o motor; o `bin/cw-engine.exe` já vem pronto)

## App

```
git clone https://github.com/pjalvesbr/cyberwhats
cd cyberwhats
npm install
npm start          # roda em modo desenvolvimento
npm run dist       # gera dist\CyberWhats-<versão>-portable.exe e -setup.exe
```

## Testes

```
npm test           # testes de unidade (formatação, scripts, conversor de áudio)
npm run test:ui    # abre o app com um motor de mentira (tests/fake-engine.cjs) e confere o caminho principal
```

O motor de mentira fala o mesmo protocolo do `cw-engine`, mas não conecta em lugar nenhum; os testes usam uma pasta de dados temporária.

## Licenças

O app é MIT; o motor (`engine-go/`, `cw-engine.exe`) é GPL-3.0, por causa da libsignal usada pela whatsmeow. Os avisos de todos os componentes estão em `THIRD_PARTY_NOTICES.txt`, que vai junto no instalador.

## Motor (Go)

```
cd engine-go
go mod tidy
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w -H windowsgui" -o ../bin/cw-engine.exe .
```

## Versão

O CyberWhats usa sempre **3.2.x.y**. Para trocar a versão em todos os lugares:

```
node tools/versao.mjs 3.2.X.Y
```

O `package.json` guarda `3.2.X` em `version` (o electron-builder exige 3 números) e a versão completa em `cwVersion`.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `src/main.mjs` | processo principal do Electron (janela, IPC, scripts, MOTD) |
| `src/engine-go.mjs` | ponte com o motor (`cw-engine`, JSON por linha em stdin/stdout) e histórico local |
| `engine-go/` | motor em Go: [whatsmeow](https://github.com/tulir/whatsmeow) + SQLite puro em Go |
| `bin/` | motor compilado para Windows |
| `src/renderer/app.js` | interface: janelas, comandos, menus, temas |
| `src/renderer/cw-script.js` | interpretador do CyberWhats Script |
| `src/renderer/format.js` | códigos de formatação (cores, negrito) ↔ HTML / WhatsApp |
| `src/scripts/` | scripts padrão (`frases.cws`, `gamagame.cws`) e seus dados |
| `src/engine.mjs`, `src/engine/` | motor alternativo (WhatsApp Web) |
| `tools/` | utilitários de build |

## Protocolo app ↔ motor

Uma linha JSON por mensagem:

- pedido: `{"id":1,"cmd":"send","args":{"jid":"...","text":"..."}}`
- resposta: `{"id":1,"ok":true,"data":{...}}`
- evento: `{"event":"message","data":{...}}`

Comandos: `connect`, `disconnect`, `logout`, `chats`, `group`, `send`, `sendFile`, `download`, `read`, `presence`, `chatstate`, `subscribe`, `whois`, `pic`, `exists`, `contacts`, `groupAction`, `subject`, `desc`, `leave`, `invite`, `setStatus`, `setName`.

Eventos: `state`, `qr`, `pairing`, `message`, `history`, `chats`, `sync`, `revoke`, `edit`, `reaction`, `presence`, `group`, `group-event`, `call`, `info`, `error`, `loggedOut`.
