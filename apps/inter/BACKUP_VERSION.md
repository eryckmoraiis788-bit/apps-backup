# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.78
- Build: 198
- Commit de origem: [`ad536d9`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/ad536d9)
- IPA correspondente: `Inter-1.2.78-build-198.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.77-build-197.ipa` — revisão fina inferior anterior; permanece preservado e ainda não aprovado fisicamente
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
- GitHub Action: [`32992586772`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32992586772)
- SHA-256: `bb1ab2d2ebcf499a2b7de8f858f278f3d4b7b68c420e4831ed6efe3ccec71cb6`
- Relatório: [`IPA_AUDIT_1.2.78-build-198.md`](./IPA_AUDIT_1.2.78-build-198.md)

A versão 1.2.78/build 198 é a correção estrutural da parte inferior do comprovante. O quadro do `Realizar novo Pix` foi separado em um `View` externo para que sua borda não dependa do `Pressable` no iOS. O divisor foi tornado sólido e explícito, e as linhas de `Nome`, `CPF/CNPJ` e `Instituição` continuam compactadas.

A IPA foi compilada pela Action 32992586772, passou na auditoria estrutural e contém os marcadores `newPixButtonFrame`, `recipientRow`, `F2B16E` e `EA7900` no `main.jsbundle`. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.77/build 197, 1.2.76/build 196, 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-lower-structure-1.2.77-build-197`.
