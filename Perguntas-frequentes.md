# Perguntas frequentes

### O QR code não aparece / fica em "Conectando..."
- Confira a internet e tente de novo com `/disconnect` e `/server`.
- Tente o código numérico: `/server 55DDDNUMERO`.
- Veja os detalhes em `/log` (arquivos `conexao.log` e `whatsmeow.log`).

### Mensagens não chegam
- O motor padrão (**whatsmeow**) é o recomendado. Confira em **Ferramentas > Opções > Motor**.
- Se o celular ficar muito tempo sem internet, o WhatsApp pode desconectar os aparelhos; reconecte com `/server`.

### Alguns contatos aparecem só com o número
O nome vem da agenda do seu celular ou do nome que a pessoa colocou no perfil. Se nenhum dos dois existir, aparece o número. Use **botão direito > Definir apelido local...** ou `/apelido +5519999999999 Nome`.

### O `/me` aparece com meu nome no WhatsApp?
Sim: vai como `* SeuNick ação`, para quem não usa o CyberWhats entender. O nick usado é o do `/meunick`.

### Mudar meu nick muda meu nome no WhatsApp?
- `/meunick` muda **só no CyberWhats**.
- `/nick` muda **o nome do seu perfil no WhatsApp**.

### Os outros veem as cores?
Não. O WhatsApp não tem cores: negrito e itálico são convertidos (`*negrito*`, `_itálico_`), cores aparecem só para você.

### O Windows diz que o app é perigoso
O app não tem assinatura digital paga, então o SmartScreen avisa. Clique em **Mais informações > Executar assim mesmo**. O código está todo neste repositório.

### Posso usar em mais de um PC?
Sim. Cada PC conta como um aparelho em **Dispositivos conectados** (o WhatsApp permite até 4).

### Onde ficam meus arquivos?
| O quê | Onde |
|---|---|
| Sessão, configurações, histórico, scripts | `%APPDATA%\CyberWhats` |
| Arquivos recebidos | `Documentos\CyberWhats\Recebidos` (`/recebidos`) |
| Logs das conversas | `%APPDATA%\CyberWhats\logs` (`/log`) |

### Isso pode bloquear minha conta?
O CyberWhats é um cliente não-oficial. Clientes não-oficiais podem violar os Termos do WhatsApp e existe risco de restrição. Use com bom senso e evite automações em massa e spam.

### Apareceu uma mensagem de erro
O CyberWhats traduz os erros do WhatsApp (por exemplo, "Você não tem permissão para renomear o grupo: só os admins do grupo podem."). O detalhe técnico fica em `logs\erros.log` (abra com `/log`) — anexe esse arquivo se for reportar um problema.

### Achei um bug / tenho uma ideia
Abra uma [issue](https://github.com/pjalvesbr/cyberwhats/issues) contando o que aconteceu e, se puder, anexe os logs (`/log`).
