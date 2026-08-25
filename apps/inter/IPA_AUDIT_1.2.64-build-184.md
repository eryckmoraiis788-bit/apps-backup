# Auditoria da IPA Inter 1.2.64/build 184

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.64 |
| Build | 184 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`ce2f7d8`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/ce2f7d8) |
| GitHub Action | [`32894384278`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32894384278) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.64-build-184.ipa` |
| Tamanho | 10.371.035 bytes |
| SHA-256 | `f602ef18b7952e30672771ca037f7a5f407f67324e09f9a02bed3956fd757d75` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Bundle ID | `com.app.notificacaoios` |
| Versão curta | `1.2.64` |
| Versão de build | `184` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 8 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.64/build 184 reforça a persistência local dos registros de notificações. O carregamento usa parsing seguro e normalização para descartar dados corrompidos sem interromper a abertura do aplicativo. As gravações de registros passam por uma fila serializada e usam a referência mais recente do estado, reduzindo o risco de sobrescrita quando ações assíncronas ocorrem em sequência rápida. Também foram adicionados testes unitários para dados válidos, campos inválidos, status e JSON corrompido.

A cópia duplicada e não referenciada do store na raiz do projeto foi removida; o store ativo continua em `lib/notification-store.tsx`. Não houve alteração de identidade visual, ícone, cores ou layout.

> **Estado de validação:** a IPA foi compilada e auditada estruturalmente, mas ainda aguarda instalação e teste físico do usuário no SideStore. A versão 1.2.63/build 183 permanece como referência aprovada e rollback seguro até essa confirmação.
