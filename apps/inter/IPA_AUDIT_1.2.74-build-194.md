# Auditoria da IPA Inter 1.2.74/build 194

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.74 |
| Build | 194 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`32a1583`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/32a1583) |
| Checkpoint anterior | [`before-receipt-lower-1.2.73-build-193`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-1.2.73-build-193) |
| GitHub Action | [`32983342966`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32983342966) |
| Arquivo no backup | `Inter-1.2.74-build-194.ipa` |
| Tamanho | 10.388.725 bytes |
| SHA-256 | `746f9054d826239238e7a60954d09d48897be6cfdb590b9e993391fe15aabaf5` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.74` |
| Versão de build | `194` |
| Bundle ID | `com.app.notificacaoios` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.74, build 194, bundle ID correto |
| `git diff --check` | PASS |

## Escopo desta revisão

A build 194 ajusta a parte inferior do comprovante conforme o comparativo lado a lado. A linha divisória tracejada recebeu altura e cor explícitas para permanecer visível. A seção `Quem recebeu` e suas linhas usam espaçamento mais compacto, mantendo alinhamento entre rótulos e valores.

Os dois botões passam a ocupar toda a largura interna da referência. `Compartilhar comprovante` permanece sem ação funcional e visualmente laranja, sem a opacidade automática do `Pressable` desabilitado. `Realizar novo Pix` mantém fundo branco, borda laranja clara, altura e alinhamento centralizados. Os campos continuam editáveis por toque e persistentes; nenhum nome ou documento foi fixado no código.

A versão mantém os ajustes tipográficos, o ID em uma linha quando couber e os ícones nativos da build 193. O formato de documento continua obedecendo à regra do projeto `***.000.000-00`, com números gerados para cada comprovante e dois dígitos finais visíveis.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas aguarda instalação e comparação física no SideStore. A build 194 é de teste e não deve ser considerada aprovada antes da confirmação do usuário.
