# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.74
- Build: 194
- Commit de origem: [`32a1583`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/32a1583)
- IPA correspondente: `Inter-1.2.74-build-194.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.73-build-193.ipa` — tipografia e geometria; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura
- Rollback histórico: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32983342966`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32983342966)
- SHA-256: `746f9054d826239238e7a60954d09d48897be6cfdb590b9e993391fe15aabaf5`
- Relatório: [`IPA_AUDIT_1.2.74-build-194.md`](./IPA_AUDIT_1.2.74-build-194.md)

A versão 1.2.74/build 194 ajusta a parte inferior do comprovante conforme o comparativo lado a lado. A linha divisória tracejada recebeu altura e cor explícitas para permanecer visível; a seção `Quem recebeu` e suas linhas usam espaçamento mais compacto; e os valores são mantidos em uma linha para reproduzir o alinhamento do print antigo.

Os dois botões passam a ocupar toda a largura interna da referência. `Compartilhar comprovante` continua sem ação funcional, mas não recebe mais a opacidade automática do `Pressable` desabilitado. `Realizar novo Pix` mantém fundo branco, borda laranja clara e texto centralizado. A build mantém os ícones nativos, a área segura branca, a tipografia compacta, a edição por toque e a persistência dos quatro campos. A IPA foi compilada com sucesso, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-lower-1.2.73-build-193`.
