# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.79
- Build: 199
- Commit de origem: [`1decac7`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/1decac7)
- IPA correspondente: `Inter-1.2.79-build-199.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.78-build-198.ipa` — correção estrutural inferior anterior; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.77-build-197.ipa` — revisão fina inferior
- Rollback anterior: `Inter-1.2.76-build-196.ipa` — máscara e botões
- Rollback histórico: `Inter-1.2.75-build-195.ipa` — pacote de teste anterior
- Rollback histórico: `Inter-1.2.74-build-194.ipa` — parte inferior
- Rollback histórico: `Inter-1.2.73-build-193.ipa` — tipografia e geometria
- Rollback histórico: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura
- Rollback histórico: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`33000479444`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/33000479444)
- SHA-256: `258408b366c4a4d954c2b09949f3900d002c005e8fca2c02c6365d62990c93b1`
- Relatório: [`IPA_AUDIT_1.2.79-build-199.md`](./IPA_AUDIT_1.2.79-build-199.md)

A versão 1.2.79/build 199 é a correção da composição interna do botão `Realizar novo Pix`. O texto foi colocado diretamente no contêiner visual, com centralização vertical e horizontal explícita, enquanto o `Pressable` virou uma camada absoluta de toque que não altera a posição do texto. O topo do comprovante não foi redesenhado nesta revisão porque a captura mostrou o conteúdo rolado enquanto o cabeçalho permanecia fixo.

A IPA foi compilada pela Action 33000479444, passou na auditoria estrutural e contém os marcadores `newPixButtonFrame`, `buttonPressed`, `F2B16E` e `EA7900` no `main.jsbundle`. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.78/build 198, 1.2.77/build 197, 1.2.76/build 196, 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-newpix-center-1.2.78-build-198`.
