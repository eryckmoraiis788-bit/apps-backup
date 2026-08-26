# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.71
- Build: 191
- Commit de origem: [`9b40670`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9b40670)
- IPA correspondente: `Inter-1.2.71-build-191.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.70-build-190.ipa` — topo do comprovante; permanece preservado e ainda não aprovado fisicamente
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32965145173`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32965145173)
- SHA-256: `1009b0554857f72182bd9f89d5f61103a607ce177902636dfa2d399a749f6271`
- Relatório: [`IPA_AUDIT_1.2.71-build-191.md`](./IPA_AUDIT_1.2.71-build-191.md)

A versão 1.2.71/build 191 corrige a comparação visual mais recente do comprovante. O componente de ícones usa SF Symbols nativos no iPhone, com Material Icons como fallback para web e Android, para que a seta de voltar, a casa e o check não apareçam como `?`. A barra de status recebe fundo branco. Os lápis extras ao lado de Nome, CPF/CNPJ e Instituição foram removidos, mantendo a edição por toque e a persistência dos quatro campos.

O topo mantém círculo verde de 64 pt, check de 40 pt, título centralizado, `Pix enviado`, valor, data, horário e ID conforme a referência antiga. A IPA foi compilada com sucesso, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
