# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.81
- Build: 201
- Commit de origem: [`ae13b74`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/ae13b74)
- IPA correspondente: `Inter-1.2.81-build-201.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.80-build-200.ipa` — tentativa de grade determinística; preservado porque os valores continuaram abaixo dos rótulos no iPhone
- Rollback anterior: `Inter-1.2.79-build-199.ipa` — centralização do botão; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.78-build-198.ipa` — correção estrutural inferior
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
- GitHub Action: [`33011758434`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/33011758434)
- SHA-256: `1a62d03c1e3a05d132525997657fcb686d0e24b0e95e534549d12c75da6113d6`
- Relatório: [`IPA_AUDIT_1.2.81-build-201.md`](./IPA_AUDIT_1.2.81-build-201.md)

A versão 1.2.81/build 201 é uma correção estrutural da grade inferior do recebedor. Cada `EditableInfoRow` agora renderiza uma `View` visual fixa em direção horizontal, com rótulo e valor como filhos diretos, e um `Pressable` absoluto separado apenas para o toque. Isso evita que o iOS empilhe o valor abaixo do rótulo. O botão `Realizar novo Pix` da build 199 foi preservado.

A IPA foi compilada pela Action 33011758434, passou na auditoria estrutural e contém `absoluteFillObject`, `newPixButtonFrame`, `Realizar novo Pix` e a máscara padrão no `main.jsbundle`. O preview local confirmou os três pares na mesma linha horizontal; a validação física no SideStore ainda está pendente. Portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.79/build 199, 1.2.78/build 198, 1.2.77/build 197, 1.2.76/build 196, 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-recipient-rows-1.2.80-build-200`, e o checkpoint anterior da tentativa de grade é `before-receipt-recipient-grid-1.2.79-build-199`.
