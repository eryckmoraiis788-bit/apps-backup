# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.72
- Build: 192
- Commit de origem: [`0531b50`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/0531b50)
- IPA correspondente: `Inter-1.2.72-build-192.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32967594886`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32967594886)
- SHA-256: `2a554edd34211e66e248c48a12369cf8053515d681d6f3eff27e2573289588c5`
- Relatório: [`IPA_AUDIT_1.2.72-build-192.md`](./IPA_AUDIT_1.2.72-build-192.md)

A versão 1.2.72/build 192 corrige a causa identificada na captura física: o iPhone usava `components/ui/icon-symbol.ios.tsx`, um override separado que ainda convertia nomes desconhecidos para `help-outline`, exibindo `?`. Foram adicionados aliases explícitos para seta de voltar, casa, check, comprovante, envio, edição e fechamento. A faixa superior também recebe branco explícito no container externo e na `SafeAreaView` do detalhe.

O topo mantém círculo verde grande, check proporcional, título centralizado, `Pix enviado`, valor, data, horário e ID. Os lápis extras continuam removidos, os campos continuam editáveis por toque e a persistência dos quatro campos permanece. A IPA foi compilada com sucesso, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
