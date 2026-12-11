# Changelog

## [1.0.1] — 2026-12-11

### Corrigido
- fix: legenda com aspas duplas (`comente "fila"`, que o Muse monta) vinha vazia — o dump do uiautomator escreve `text='…'` com aspas simples e o leitor só entendia aspas duplas; o fallback pegava "Gostos: fulano e outras pessoas". O drop novo inteiro saía como DIVULGAÇÃO e venda não era vista. Agora aceita as duas aspas e o fallback ignora a linha das curtidas e o "Ver tradução". Validado ao vivo: 15 peças do drop ligadas e 5 vendas vistas numa run.
- fix: post repetido com o mesmo `#p` — a fase A fica só com o mais novo e loga `REPETIDA` (o post antigo da #p488 desfazia a venda e o tamanho).

### Documentação
- docs: README com REPETIDA e legenda com aspas

## [1.0.0] — 2026-11-09

Primeira versão no repo. O módulo roda no emulador desde 21/10/2026; aqui entra o estado atual.

### Adicionado
- feat: raspagem do perfil do brechó pelo app real do IG no emulador, numa conta auxiliar (a conta da loja nunca é usada)
- feat: fase A lê os posts novos do topo até o primeiro conhecido e desce atrás das peças sem link até a profundidade do drop mais antigo
- feat: fase B abre cada peça disponível pelo link, lê a legenda e tira a foto, com o resultado ao vivo no log (VENDIDA, DISPONÍVEL, ATUALIZADA com o preço novo)
- feat: envio em lotes de 10 (o app atualiza durante a run)
- feat: modo `fotos` recaptura a foto de toda peça com link sem mexer nos dados
- feat: foto limpa dos overlays do IG (fileira de repost, contador do carrossel, ícones) com corte da borda

### Corrigido
- fix: fileira de repost com 3 avatares (ou 2 + a dica "Partilha um emoji…") sobrava na foto; agora sai sempre, preservando alça e cadarço da peça que passam perto
- fix: toque no "… mais" de legenda de uma linha abria o perfil e lia o perfil como legenda
