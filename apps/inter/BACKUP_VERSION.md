# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.73
- Build: 193
- Commit de origem: [`59a4358`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/59a4358)
- IPA correspondente: `Inter-1.2.73-build-193.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32970320950`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32970320950)
- SHA-256: `18f6ab2afcdc76a4ed3dae4c2af1f10211735d2a65dbb49b07ad1c17821e968f`
- Relatório: [`IPA_AUDIT_1.2.73-build-193.md`](./IPA_AUDIT_1.2.73-build-193.md)

A versão 1.2.73/build 193 mantém os ícones nativos e a área segura corrigidos na build 192 e ajusta a réplica visual do comprovante conforme o comparativo lado a lado. O cabeçalho foi reduzido, `Pix enviado` e o valor passaram para uma escala mais próxima da referência, os títulos de seção foram compactados, os pesos foram ajustados para semibold, a margem horizontal aumentou e os intervalos verticais foram reduzidos. O ID determinístico passou a ter sufixo menor para permanecer em uma linha como no print antigo, mantendo `E004`, data/hora e estabilidade.

O atalho de início usa a variante SF Symbol contornada da referência. Os lápis extras continuam removidos, os campos continuam editáveis por toque e a persistência dos quatro campos permanece. O botão `Compartilhar comprovante` continua visível e inativo. A IPA foi compilada com sucesso, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-typography-1.2.72-build-192`.
