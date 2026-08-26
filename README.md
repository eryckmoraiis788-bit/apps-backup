# Apps Backup

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão de teste atual

A versão de teste atual é a **Inter 1.2.75/build 195**, gerada para permitir o teste imediato dos ajustes inferiores. Ela parte do payload nativo auditado da build 194 e atualiza exclusivamente a versão/build no `Info.plist`, mantendo divisor tracejado, seção `Quem recebeu` compactada, valores em uma linha e botões ocupando toda a largura interna. A identidade visual aprovada e a persistência dos campos foram preservadas.

A IPA está em [`apps/inter/Inter-1.2.75-build-195.ipa`](./apps/inter/Inter-1.2.75-build-195.ipa). O [relatório técnico](./apps/inter/IPA_AUDIT_1.2.75-build-195.md) registra a auditoria do pacote, e o [manifesto](./apps/inter/BACKUP_VERSION.md) contém o hash e o estado de validação.

A IPA 1.2.75/build 195 foi reempacotada sem assinatura a partir da IPA 194 já auditada, com executável e `main.jsbundle` byte a byte idênticos, e passou no teste de integridade ZIP. A [Action 32984843744](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32984843744) foi solicitada para uma compilação nativa, mas permaneceu presa na fila do runner macOS. SHA-256 do pacote de teste: `e8f86cf96cde6f139ec373b5caca0dc6d9903b7535b1706cd3591df4f759557d`.

A IPA 1.2.75/build 195 foi preparada e arquivada para teste imediato no SideStore. Até essa confirmação, a **Inter 1.2.74/build 194** permanece como rollback imediato da parte inferior, a **Inter 1.2.73/build 193** permanece como rollback da tipografia e geometria, a **Inter 1.2.72/build 192** permanece como rollback dos ícones e da área segura, a **Inter 1.2.71/build 191** permanece como rollback anterior, a **Inter 1.2.70/build 190** permanece como rollback do topo do comprovante, a **Inter 1.2.69/build 189** permanece como rollback da fonte e máscara, e a **Inter 1.2.65/build 185** continua como referência aprovada.

## Rollbacks preservados

A **Inter 1.2.65/build 185** permanece preservada como rollback seguro aprovado no iPhone. A **Inter 1.2.63/build 183** continua preservada como rollback histórico aprovado. A **Inter 1.2.62/build 182** continua preservada como rollback das correções de baixo risco, e a **Inter 1.2.61/build 181** continua preservada como referência visual histórica aprovada pelo usuário. Nenhuma dessas versões será removida.

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.75-build-195.ipa` | Pacote de teste imediato com os ajustes inferiores da build 194 e metadados 1.2.75/195 |
| `apps/inter/IPA_AUDIT_1.2.75-build-195.md` | Auditoria da IPA 195 e comparação byte a byte com a build 194 |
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

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). O checkpoint anterior a esta atualização está na tag [`before-receipt-lower-test-1.2.74-build-194`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-test-1.2.74-build-194). O checkpoint anterior da parte inferior permanece na tag [`before-receipt-lower-1.2.73-build-193`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-1.2.73-build-193). O checkpoint anterior de tipografia permanece na tag [`before-receipt-typography-1.2.72-build-192`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-typography-1.2.72-build-192). O checkpoint anterior de ícones e área segura permanece na tag [`before-receipt-native-icons-safearea-1.2.71-build-191`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-native-icons-safearea-1.2.71-build-191). O checkpoint de layout anterior permanece na tag [`before-receipt-icons-header-1.2.70-build-190`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-icons-header-1.2.70-build-190). O checkpoint anterior de layout permanece na tag [`before-receipt-top-1.2.69-build-189`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-top-1.2.69-build-189). Os checkpoints anteriores continuam disponíveis nas tags [`before-sdk-patch-1.2.62-build-182`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-sdk-patch-1.2.62-build-182) e [`baseline-inter-1.2.61-build-181`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/baseline-inter-1.2.61-build-181).

Antes de substituir uma referência, registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.

