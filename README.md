# Caetech Runtime · Assetto Corsa

[Download e instalação](https://valnezjr.github.io/caetech-runtime-assetto/)

Distribuição do mod Lua do CSP que executa as telas Caetech dentro do Assetto Corsa. O Toolkit configura o carro e gerencia instalação e atualizações; pode ficar fechado durante a sessão.

## Instalação

No Toolkit, abra **Instalação e atualizações**, informe a pasta principal do Assetto Corsa (com `content` e `extension`) e mantenha a atualização automática habilitada. A instalação vai para `apps/lua/CaetechControls`. Não é necessário criar uma pasta MODS. Feche o jogo para instalar/atualizar; o Toolkit guarda backup.

Para instalação manual, extraia o ZIP na raiz do Assetto Corsa, juntando a pasta `apps` à existente. Depois configure a pasta e as telas no Toolkit. A configuração personalizada e a biblioteca de músicas pertencem a cada instalação e não são distribuídas neste pacote.

## Canal de atualização

`latest.json` tem formato 1, ID `caetech-runtime-assetto`, identificador da build derivado dos hashes dos arquivos, data de geração e URL/tamanho/SHA-256 do ZIP. O atualizador permite somente os arquivos conhecidos do Runtime, valida o pacote e conserva a instalação anterior antes de substituí-la. ZIPs são mantidos no subdiretório `packages/` para que consultas em andamento continuem válidas durante novas publicações.

## Compatibilidade e limites

Requer CSP 0.2.8 ou posterior; houve observação no CSP 0.2.8 em Proton. Outras versões não foram certificadas. Telemetria, mapa e carregamento das telas com Toolkit encerrado foram confirmados no jogo; áudio local teve leitura e decodificação verificadas, mas saída audível, ventilação e botões físicos ainda dependem de teste em uso. Há histórico de processos CEF antigos no Proton interferindo na inicialização; não há loop de reinícios nesta distribuição.

## Manutenção e verificação

Este repositório é a distribuição pública. O fonte de desenvolvimento do Toolkit fica separado. Gerar no projeto do Toolkit com `node tools/build-runtime-site.cjs <pasta-desta-distribuicao>`, executar os testes de pacote/atualizador e conferir ausência de tokens ou dados locais antes de publicar. O workflow prepara somente a página, o manifesto e os pacotes para o Pages.

Seguir o padrão local de projetos em `~/dotfiles/ai/PADRAO-PROJETOS.md`; responsabilidades de arquitetura, testes e estado desta distribuição estão reunidas neste README. Publicações precisam de autorização do responsável.
