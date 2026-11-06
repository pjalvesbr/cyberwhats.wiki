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

### Fiquei dias sem abrir e chegou um monte de mensagem. Por que não apareceu balão?
As mensagens que ficaram guardadas enquanto o CyberWhats estava desligado chegam em silêncio. No fim aparece um balão só com o resumo, e o Status lista as conversas (duplo-clique abre). Com o app aberto, os balões são agrupados: no máximo um por conversa a cada 10 segundos; pvts e menções a você sempre avisam. Para um balão por mensagem, desligue **Opções > Windows > Balões: agrupar mensagens**.

### Meus dados ficam seguros no PC?
A sessão do WhatsApp, o histórico e os logs ficam em `%APPDATA%\CyberWhats`, sem criptografia própria (como em outros clientes de desktop). Quem tiver acesso à sua conta do Windows consegue lê-los. Não use o CyberWhats em PC compartilhado e, se for se desfazer do PC, use `/logout` antes.

### Por que a prévia dos links que recebo não aparece sozinha?
Para buscar a prévia, o app precisa acessar o site do link. Se fizesse isso sozinho, quem mandou o link ficaria sabendo seu IP e a hora em que você abriu a conversa. Clique em **▸ ver prévia do link** quando quiser ver.

### Isso pode bloquear minha conta?
O CyberWhats é um cliente não-oficial. Clientes não-oficiais podem violar os Termos do WhatsApp e existe risco de restrição. Use com bom senso e evite automações em massa e spam.

### Apareceu uma mensagem de erro
O CyberWhats traduz os erros do WhatsApp (por exemplo, "Você não tem permissão para renomear o grupo: só os admins do grupo podem."). O detalhe técnico fica em `logs\erros.log` (abra com `/log`) — anexe esse arquivo se for reportar um problema.

### Fechei a janela e o CyberWhats continua rodando
Com a opção **Fechar (X) deixa rodando na bandeja** ligada, ele fica no ícone perto do relógio. Clique no ícone para abrir; para sair de verdade, botão direito no ícone > **Sair** (ou **Arquivo > Sair**). As opções da bandeja ficam em **Opções > Windows**.

### Como sei que saiu versão nova?
O CyberWhats procura no GitHub ao abrir e avisa com o link para baixar. Para procurar na hora: `/atualizar` ou **Ajuda > Procurar versão nova**.

### O microfone não grava
Confira se o Windows deixa apps da área de trabalho usarem o microfone (**Configurações > Privacidade > Microfone**).

### Achei um bug / tenho uma ideia
Abra uma [issue](https://github.com/pjalvesbr/cyberwhats/issues) contando o que aconteceu e, se puder, anexe os logs (`/log`).
