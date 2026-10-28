# Como instalar

## 1. Baixar

Na página de [Releases](https://github.com/pjalvesbr/cyberwhats/releases), baixe um dos dois:

| Arquivo | Para quê |
|---|---|
| `CyberWhats-3.2.x.y-portable.exe` | roda direto, sem instalar (dá para levar num pendrive) |
| `CyberWhats-3.2.x.y-setup.exe` | instalador, com atalho no menu Iniciar e na área de trabalho |

O app não é assinado digitalmente, então o Windows pode mostrar o aviso do **SmartScreen**. Clique em **Mais informações > Executar assim mesmo**.

## 2. Conectar o WhatsApp

1. Abra o CyberWhats. A janela **Status** aparece.
2. Digite `/server` e aperte Enter (ou use **Ctrl+F12**, ou o primeiro botão da toolbar).
3. Aparece um **QR code**. No celular, abra o WhatsApp > **Dispositivos conectados** > **Conectar dispositivo** e aponte a câmera.
4. Pronto: o Status mostra `Conectado! Seu nick agora é: ...`, o MOTD e, se estiver ligado, a lista de **Contatos Recentes**.

Prefere não usar a câmera? Digite `/server 55DDDNUMERO` (exemplo: `/server 5519999999999`). O CyberWhats mostra um **código de 8 letras**; no celular, em **Conectar dispositivo**, toque em **Conectar com número de telefone** e digite o código.

Da próxima vez que abrir, ele reconecta sozinho.

## 3. Primeiros comandos

| Comando | O que faz |
|---|---|
| `/list` | mostra seus grupos (duplo-clique abre) |
| `/contatos` | mostra seus contatos (duplo-clique abre o pvt) |
| `/recentes` | pessoas com quem você falou por último |
| `/join #grupo` | abre um grupo pelo nome |
| `/query nome` | abre um pvt pelo nome ou número |
| `/autojoin on` | abre todos os seus grupos sozinho ao conectar |
| `/ajuda` | todos os comandos |

## Sair / trocar de conta

- `/disconnect`: desconecta, mas mantém a sessão salva.
- `/logout`: encerra a sessão (o celular para de mostrar o CyberWhats em Dispositivos conectados). Na próxima vez, `/server` pede um QR novo.

## Onde ficam seus dados

| O quê | Onde |
|---|---|
| Sessão, configurações, histórico, logs, scripts | `%APPDATA%\CyberWhats` |
| Arquivos recebidos | `Documentos\CyberWhats\Recebidos` |
| Logs das conversas (texto) | `%APPDATA%\CyberWhats\logs` (ou `/log`) |
| Scripts `.cws` | `%APPDATA%\CyberWhats\scripts` |

Para desinstalar a versão com instalador, use **Configurações > Aplicativos** do Windows. Para a portable, é só apagar o `.exe`. Em ambos os casos, apague `%APPDATA%\CyberWhats` se quiser remover também a sessão e os dados.
