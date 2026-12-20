# B0P AETHER 13.2.8.31 — Aurora · Verificação em Jogos

- **Otimizar agora** verifica a compatibilidade em segundo plano. A barra chega aos 100% quando a operação termina.
- Um ajuste indisponível não impede os restantes ajustes compatíveis. A aplicação volta a ler o estado depois de aplicar cada ajuste.
- **Repor** volta a ativar o plano de energia original quando repõe um ajuste de CPU.
- A atualização não altera a BIOS, o HAGS, a geração de fotogramas nem as opções gráficas do jogo.

Este instalador não inclui o benchmark UE5 externo. O registo desta versão indica que a compilação Release foi concluída e que 824 testes de código passaram. Os ganhos de FPS não foram validados.

## Atualizar pela aplicação

O [canal oficial](stable.json) oferece a versão **13.2.8.31** às instalações com uma versão inferior. Abre a aplicação instalada, seleciona **Procurar atualização** e depois **Descarregar e instalar**. Confirma a instalação na pasta existente.

Em 20 de dezembro de 2026, o instalador e o ficheiro de verificação foram substituídos na [mesma publicação](https://github.com/ricardoH0P/B0P-AETHER-RELEASES/releases/tag/v13.2.8.31). Quem já tem a 13.2.8.31 não recebe uma nova notificação por esta troca de ficheiros.

## Verificação do instalador

- [Setup.exe](https://github.com/ricardoH0P/B0P-AETHER-RELEASES/releases/download/v13.2.8.31/Setup.exe) · 88 087 638 bytes
- [SHA256SUMS.txt](https://github.com/ricardoH0P/B0P-AETHER-RELEASES/releases/download/v13.2.8.31/SHA256SUMS.txt) · SHA-256 de `Setup.exe`
  `77abbf761ccd554781b8d2ef3b57ab8604e6e1bef63298189a7b26c319e9c259`

O SHA-256 calculado após a transferência coincide com o ficheiro de verificação e com o valor publicado pelo GitHub. A versão indicada no executável é 13.2.8.31.

**O instalador não tem assinatura digital.** Foi reportado o erro 4551 ao abrir o componente temporário do instalador anterior. A instalação desta nova cópia em Windows ainda não foi confirmada. Se o bloqueio se repetir, mantém as proteções do Windows ativas e comunica o erro.
