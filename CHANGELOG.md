# Histórico da distribuição

## 14/12/2026 — Telemetria sem fila de mensagens

- Commit da distribuição: 8786ab5; publicação de 14/12/2026.
- Base publicada: af23421. Build 2be801096da63245513f787c3e1149353e420763ba6182cd5b79e782c38b1c96.
- Mantém uma mensagem pendente por tela e envia os dados atuais após resposta, preservando tempo acumulado de viagem/consumo.
- Oito arquivos gerados pelo builder; checksums conferidos. Suíte do projeto: 69 testes aprovados. Sem nova medição em pista.
- Atualize pelo Toolkit com jogo fechado e recarregue a sessão. CSP 0.2.8+; canais do Toolkit e Runtime permanecem separados.

## 13/12/2026 — canal inicial do Caetech Runtime

- Pacote publicado no commit 69fb6be: build 45f76ee84adbead86778a960c521ac5bc217b7b5435a0bf792f37dd00edf62e7, com oito arquivos e 48.142 bytes.
- Página de download e manifesto latest.json no GitHub Pages. O manifesto identifica arquivos, tamanho e SHA-256 do pacote para atualização pelo Toolkit.
- Instalação direta em apps/lua/CaetechControls, com personalização local do canal de configuração; pacote não contém tokens, caminhos pessoais, músicas ou catálogo do usuário.
- Runtime com telemetria, transporte local, leitura de áudio, reserva de botões e adaptadores próprios. Preferências de cada instalação permanecem locais.
- Verificados download e instalação pelo endereço público, checksums e segunda consulta sem repetir ZIP. Fluxo visual do atualizador validado em desktop e 390 px; backup, rollback e adiamento durante o jogo cobertos por testes no projeto de desenvolvimento.
- Compatibilidade observada no CSP 0.2.8 em Proton. Sem novo teste de pista desta build; saída audível, ventilação, botões físicos e recorrência do problema de processos CEF antigos ainda têm validação pendente.
