# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.75
- Build: 195
- Commit do código: [`32a1583`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/32a1583)
- Commit de versão: [`8277a43`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/8277a43)
- IPA correspondente: `Inter-1.2.75-build-195.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.74-build-194.ipa` — parte inferior; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.73-build-193.ipa` — tipografia e geometria
- Rollback histórico: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura
- Rollback histórico: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- Geração nativa solicitada: [`32984843744`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32984843744) — permaneceu na fila do runner macOS
- SHA-256: `e8f86cf96cde6f139ec373b5caca0dc6d9903b7535b1706cd3591df4f759557d`
- Relatório: [`IPA_AUDIT_1.2.75-build-195.md`](./IPA_AUDIT_1.2.75-build-195.md)

A versão 1.2.75/build 195 é um pacote de teste gerado a partir da IPA 1.2.74/build 194 já auditada, com atualização exclusiva de `CFBundleShortVersionString` e `CFBundleVersion`. Ela contém exatamente os ajustes inferiores da build 194: divisor tracejado visível, seção `Quem recebeu` compactada, valores em uma linha quando couber, botão `Compartilhar comprovante` visualmente laranja porém sem ação funcional, e botão `Realizar novo Pix` com largura total, fundo branco, borda laranja clara e texto centralizado.

A compilação nativa da build 195 foi solicitada no workflow 32984843744, mas permaneceu na fila do runner macOS. Para permitir o teste imediato, o pacote sem assinatura foi reempacotado e auditado; o executável e o `main.jsbundle` são byte a byte iguais aos da build 194. A validação física no SideStore ainda está pendente; portanto, esta IPA é de teste e não deve ser chamada de aprovada.

As versões 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-lower-1.2.73-build-193`.
