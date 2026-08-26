# Auditoria da IPA Inter 1.2.72/build 192

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.72 |
| Build | 192 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`0531b50`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/0531b50) |
| Checkpoint anterior | [`before-receipt-native-icons-safearea-1.2.71-build-191`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-native-icons-safearea-1.2.71-build-191) |
| GitHub Action | [`32967594886`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32967594886) |
| Arquivo no backup | `Inter-1.2.72-build-192.ipa` |
| Tamanho | 10.386.197 bytes |
| SHA-256 | `2a554edd34211e66e248c48a12369cf8053515d681d6f3eff27e2573289588c5` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.72` |
| Versão de build | `192` |
| Bundle ID | `com.app.notificacaoios` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.72, build 192, bundle ID correto |
| `git diff --check` | PASS |

## Correção específica desta build

A build 191 corrigiu apenas o componente genérico `components/ui/icon-symbol.tsx`. A inspeção posterior mostrou que o iPhone usa o override `components/ui/icon-symbol.ios.tsx`, que ainda enviava os nomes `arrow-back`, `house.fill`, `check` e `receipt` para `help-outline`. Por isso a captura física continuava mostrando `?`.

A build 192 adiciona aliases explícitos no override realmente usado pelo iOS: seta de voltar, casa, check, comprovante, envio, edição e fechamento. Como o aplicativo já carregava `MaterialIcons` nesse arquivo, os aliases usam nomes nativos válidos desse conjunto, evitando o fallback `help-outline`.

Também foi aplicado o branco explicitamente ao container externo e à `SafeAreaView` do detalhe. Isso trata a área superior do iPhone separadamente do `StatusBar`, que sozinho não garante a cor de fundo da área segura.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas aguarda instalação e comparação física no SideStore. A build 192 não deve ser considerada aprovada até o usuário confirmar os ícones, a faixa superior e os demais elementos do comprovante.
