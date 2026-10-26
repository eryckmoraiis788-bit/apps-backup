# Apps Backup

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão de teste atual

A versão de teste atual é a **Inter 1.2.90/build 210**, com uma tela própria de Pix recebido baseada no novo vídeo: remetente, categoria editável, ID copiável, descrição local e ação “Devolver Pix” demonstrativa, sem transferência real. O comprovante de Pix enviado foi preservado.

A IPA está em [`apps/inter/Inter-1.2.90-build-210.ipa`](./apps/inter/Inter-1.2.90-build-210.ipa). O [relatório técnico](./apps/inter/IPA_AUDIT_1.2.90-build-210.md) registra a auditoria do pacote; o [manifesto](./apps/inter/BACKUP_VERSION.md) contém o hash e o estado de validação. O código-fonte nas raízes compiladas pelo workflow e em `apps/inter` foi sincronizado com o projeto `iOS-App`.

A [GitHub Action 40383659797](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/40383659797) terminou com sucesso. O pacote passou no teste de integridade ZIP e o `Info.plist` confirma bundle ID `com.app.notificacaoios`, versão 1.2.90, build 210 e iOS mínimo 15.1. SHA-256: `e054d94023b180816161d1c24ce7419a7ea9287029934ae58db5cb52a249553e`.

A IPA 1.2.90/build 210 foi compilada, auditada e arquivada como versão de teste para o SideStore; **a validação física no iPhone ainda está pendente**. A build 209 e as versões anteriores continuam preservadas. A **Inter 1.2.65/build 185** permanece como referência geral aprovada no iPhone.

## Rollbacks preservados

A **Inter 1.2.65/build 185** permanece preservada como rollback seguro aprovado no iPhone. A **Inter 1.2.63/build 183** continua preservada como rollback histórico aprovado. A **Inter 1.2.62/build 182** continua preservada como rollback das correções de baixo risco, e a **Inter 1.2.61/build 181** continua preservada como referência visual histórica aprovada pelo usuário. Nenhuma dessas versões será removida.

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.90-build-210.ipa` | IPA nativa de teste com a nova tela de Pix recebido; teste físico pendente |
| `apps/inter/IPA_AUDIT_1.2.90-build-210.md` | Auditoria da build 210, metadados, checks e SHA-256 |
| `apps/inter/Inter-1.2.89-build-209.ipa` | Rollback preservado após a nova tela de Pix recebido |
| `apps/inter/IPA_AUDIT_1.2.89-build-209.md` | Auditoria preservada da build 209, metadados, checks e SHA-256 |
| `apps/inter/Inter-1.2.82-build-202.ipa` | IPA nativa de teste com espaçamento refinado e divisor tracejado |
| `apps/inter/IPA_AUDIT_1.2.82-build-202.md` | Auditoria da build 202 e metadados confirmados |
| `apps/inter/Inter-1.2.81-build-201.ipa` | Rollback preservado da linha visual fixa e overlay de toque |
| `apps/inter/IPA_AUDIT_1.2.81-build-201.md` | Auditoria da build 201 e marcadores confirmados no `main.jsbundle` |
| `apps/inter/Inter-1.2.80-build-200.ipa` | Rollback preservado da tentativa de grade determinística |
| `apps/inter/IPA_AUDIT_1.2.80-build-200.md` | Auditoria da build 200 e marcadores confirmados no `main.jsbundle` |
| `apps/inter/Inter-1.2.79-build-199.ipa` | Rollback preservado da centralização do novo Pix |
| `apps/inter/IPA_AUDIT_1.2.79-build-199.md` | Auditoria da build 199 e marcadores confirmados no `main.jsbundle` |
| `apps/inter/Inter-1.2.78-build-198.ipa` | Rollback preservado da correção estrutural do divisor e do contorno |
| `apps/inter/IPA_AUDIT_1.2.78-build-198.md` | Auditoria da build 198 e marcadores confirmados no `main.jsbundle` |
| `apps/inter/Inter-1.2.77-build-197.ipa` | Rollback preservado da geometria inferior |
| `apps/inter/IPA_AUDIT_1.2.77-build-197.md` | Auditoria da build 197 e marcadores confirmados no `main.jsbundle` |
| `apps/inter/Inter-1.2.76-build-196.ipa` | Rollback preservado da máscara e dos botões |
| `apps/inter/IPA_AUDIT_1.2.76-build-196.md` | Auditoria da build 196 e marcadores confirmados no `main.jsbundle` |
| `apps/inter/Inter-1.2.75-build-195.ipa` | Rollback preservado da parte inferior |
| `apps/inter/IPA_AUDIT_1.2.75-build-195.md` | Auditoria do pacote 195 e comparação byte a byte com a build 194 |
| `apps/inter/Inter-1.2.74-build-194.ipa` | Rollback preservado da parte inferior |
| `apps/inter/IPA_AUDIT_1.2.74-build-194.md` | Auditoria da build 194, metadados, testes e hash |
| `apps/inter/Inter-1.2.73-build-193.ipa` | Rollback preservado da tipografia, pesos, margens e espaçamentos |
| `apps/inter/IPA_AUDIT_1.2.73-build-193.md` | Auditoria da build 193, metadados, testes e hash |
| `apps/inter/Inter-1.2.72-build-192.ipa` | Rollback preservado dos aliases nativos do iOS e da faixa superior branca |
| `apps/inter/IPA_AUDIT_1.2.72-build-192.md` | Auditoria da build 192, metadados, testes e hash |
| `apps/inter/Inter-1.2.71-build-191.ipa` | Rollback preservado do detalhe do comprovante |
| `apps/inter/IPA_AUDIT_1.2.71-build-191.md` | Auditoria da build 191, metadados, testes e hash |
| `apps/inter/Inter-1.2.70-build-190.ipa` | Rollback preservado do ajuste do topo do comprovante |
| `apps/inter/IPA_AUDIT_1.2.70-build-190.md` | Auditoria da build 190, metadados, testes e hash |
| `apps/inter/Inter-1.2.69-build-189.ipa` | Rollback seguro da fonte e máscara CPF/CNPJ |
| `apps/inter/IPA_AUDIT_1.2.69-build-189.md` | Auditoria da fonte e máscara CPF/CNPJ |
| `apps/inter/Inter-1.2.68-build-188.ipa` | Rollback seguro da edição persistente dos comprovantes |
| `apps/inter/IPA_AUDIT_1.2.68-build-188.md` | Auditoria da edição persistente dos campos do comprovante |
| `apps/inter/Inter-1.2.67-build-187.ipa` | Rollback seguro da correção visual do comprovante |
| `apps/inter/IPA_AUDIT_1.2.67-build-187.md` | Auditoria da correção visual, metadados, testes e hash |
| `apps/inter/Inter-1.2.66-build-186.ipa` | Rollback da implementação da aba Comprovantes |
| `apps/inter/IPA_AUDIT_1.2.66-build-186.md` | Auditoria da implementação inicial da aba e do detalhe |
| `apps/inter/Inter-1.2.65-build-185.ipa` | Rollback seguro aprovado no teste físico, com gestão de cache |
| `apps/inter/IPA_AUDIT_1.2.65-build-185.md` | Auditoria da compilação aprovada, metadados, testes e hash |
| `apps/inter/Inter-1.2.64-build-184.ipa` | Rollback histórico aprovado no teste físico, com persistência reforçada |
| `apps/inter/IPA_AUDIT_1.2.64-build-184.md` | Auditoria da compilação aprovada, metadados, testes e hash |
| `apps/inter/Inter-1.2.63-build-183.ipa` | Rollback atual aprovado no teste físico |
| `apps/inter/IPA_AUDIT_1.2.63-build-183.md` | Auditoria da versão aprovada e suas dependências |
| `apps/inter/Inter-1.2.62-build-182.ipa` | Rollback das correções de baixo risco |
| `apps/inter/IPA_AUDIT_1.2.62-build-182.md` | Auditoria da versão de rollback |
| `apps/inter/Inter-1.2.61-build-181.ipa` | IPA aprovada visualmente pelo usuário |
| `apps/inter/IPA_AUDIT_1.2.61-build-181.md` | Auditoria da versão visual aprovada |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão de teste e das referências anteriores |
| `apps/inter/Inter-1.2.60-build-180.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). O checkpoint anterior a esta atualização está na tag [`before-receipt-spacing-1.2.81-build-201`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-spacing-1.2.81-build-201). Os checkpoints anteriores [`before-receipt-recipient-rows-1.2.80-build-200`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-recipient-rows-1.2.80-build-200) e [`before-receipt-recipient-grid-1.2.79-build-199`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-recipient-grid-1.2.79-build-199) permanecem preservados. O checkpoint anterior da centralização do novo Pix permanece na tag [`before-receipt-newpix-center-1.2.78-build-198`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-newpix-center-1.2.78-build-198). O checkpoint anterior da correção estrutural permanece na tag [`before-receipt-lower-structure-1.2.77-build-197`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-structure-1.2.77-build-197). O checkpoint anterior da geometria inferior permanece na tag [`before-receipt-lower-fine-1.2.76-build-196`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-fine-1.2.76-build-196). O checkpoint anterior de máscara e botões permanece na tag [`before-receipt-mask-buttons-1.2.75-build-195`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-mask-buttons-1.2.75-build-195). O checkpoint anterior de teste da parte inferior permanece na tag [`before-receipt-lower-test-1.2.74-build-194`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-test-1.2.74-build-194). O checkpoint anterior da parte inferior permanece na tag [`before-receipt-lower-1.2.73-build-193`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-1.2.73-build-193). O checkpoint anterior de tipografia permanece na tag [`before-receipt-typography-1.2.72-build-192`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-typography-1.2.72-build-192). O checkpoint anterior de ícones e área segura permanece na tag [`before-receipt-native-icons-safearea-1.2.71-build-191`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-native-icons-safearea-1.2.71-build-191). O checkpoint de layout anterior permanece na tag [`before-receipt-icons-header-1.2.70-build-190`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-icons-header-1.2.70-build-190). O checkpoint anterior de layout permanece na tag [`before-receipt-top-1.2.69-build-189`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-top-1.2.69-build-189). Os checkpoints anteriores continuam disponíveis nas tags [`before-sdk-patch-1.2.62-build-182`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-sdk-patch-1.2.62-build-182) e [`baseline-inter-1.2.61-build-181`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/baseline-inter-1.2.61-build-181).

Antes de substituir uma referência, registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
