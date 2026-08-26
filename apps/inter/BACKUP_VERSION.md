# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.77
- Build: 197
- Commit de origem: [`784c267`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/784c267)
- IPA correspondente: `Inter-1.2.77-build-197.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.76-build-196.ipa` — máscara e botões; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.75-build-195.ipa` — pacote de teste anterior
- Rollback histórico: `Inter-1.2.74-build-194.ipa` — parte inferior
- Rollback histórico: `Inter-1.2.73-build-193.ipa` — tipografia e geometria
- Rollback histórico: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura
- Rollback histórico: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32988945980`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32988945980)
- SHA-256: `115d6e6cad9df8fcd5519ae7775d391ae93e9201fdda941835eff32f20cfb01b`
- Relatório: [`IPA_AUDIT_1.2.77-build-197.md`](./IPA_AUDIT_1.2.77-build-197.md)

A versão 1.2.77/build 197 é a revisão fina da parte inferior do comprovante. O espaçamento entre `Nome`, `CPF/CNPJ` e `Instituição` foi reduzido para aproximar a distribuição do projeto antigo. O botão `Realizar novo Pix` recebeu uma superfície interna explícita, largura total, altura mínima, contorno de 1,5 ponto, fundo branco e recorte de conteúdo para que o quadro contornado permaneça visível no iOS. O botão `Compartilhar comprovante` continua laranja e sem ação funcional.

A IPA foi compilada pela Action 32988945980, passou na auditoria estrutural e contém os marcadores da nova geometria no `main.jsbundle`. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.76/build 196, 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-lower-fine-1.2.76-build-196`.
