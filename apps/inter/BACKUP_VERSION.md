# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.82
- Build: 202
- Commit de origem: [`6ceab8c`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/6ceab8c)
- IPA correspondente: `Inter-1.2.82-build-202.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.81-build-201.ipa` — linha visual horizontal com overlay absoluto; preservado para reversão segura
- Rollback anterior: `Inter-1.2.80-build-200.ipa` — tentativa de grade determinística; preservado porque os valores continuaram abaixo dos rótulos no iPhone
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
- GitHub Action: [`33020848587`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/33020848587)
- SHA-256: `b0efb0aa232637c255757dbe38f1c3091d4889686606e93e8e9540386df6e0cd`
- Relatório: [`IPA_AUDIT_1.2.82-build-202.md`](./IPA_AUDIT_1.2.82-build-202.md)

A versão 1.2.82/build 202 é o refinamento visual após a comparação lado a lado com o projeto antigo. A linha visual horizontal da build 201 foi preservada, foram adicionados 8 pontos de margem inferior nas duas primeiras linhas de `Quem recebeu` para reabrir a cadência vertical, e o divisor passou para `borderStyle: "dashed"`. O botão `Realizar novo Pix`, a edição, a persistência, a máscara e o compartilhamento inativo foram preservados.

A IPA foi compilada pela Action 33020848587, passou na auditoria estrutural e contém `absoluteFillObject`, `borderStyle: dashed`, `newPixButtonFrame`, `Realizar novo Pix` e a máscara padrão no `main.jsbundle`. O preview confirmou a grade horizontal com espaçamento mais próximo da referência; a validação física no SideStore ainda está pendente. Portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.81/build 201, 1.2.80/build 200, 1.2.79/build 199, 1.2.78/build 198, 1.2.77/build 197, 1.2.76/build 196, 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-spacing-1.2.81-build-201`, e os checkpoints anteriores `before-receipt-recipient-rows-1.2.80-build-200` e `before-receipt-recipient-grid-1.2.79-build-199` permanecem preservados.
