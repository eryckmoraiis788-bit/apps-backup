# Auditoria da IPA Inter 1.2.79/build 199

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.79 |
| Build | 199 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`1decac7`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/1decac7) |
| Checkpoint anterior | [`before-receipt-newpix-center-1.2.78-build-198`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-newpix-center-1.2.78-build-198) |
| GitHub Action | [`33000479444`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/33000479444) |
| Arquivo | `Inter-1.2.79-build-199.ipa` |
| Tamanho | 10.388.452 bytes |
| SHA-256 | `258408b366c4a4d954c2b09949f3900d002c005e8fca2c02c6365d62990c93b1` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.79` |
| Versão de build | `199` |
| Arquivos no payload | 106 |

## Validações do projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 21 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.79, build 199, bundle ID correto |
| `git diff --check` | PASS |

## Correção desta revisão

Na captura física, a borda do `Realizar novo Pix` já estava visível, mas o texto aparecia no topo do retângulo. A build 199 coloca o texto diretamente no `newPixButtonFrame`, que possui `alignItems: center` e `justifyContent: center`, e deixa o `Pressable` como camada absoluta de toque. O estilo de feedback usa `buttonPressed` apenas na camada de toque, sem deslocar o texto.

A auditoria do `main.jsbundle` confirmou os marcadores `newPixButtonFrame`, `buttonPressed`, `Realizar novo Pix`, `F2B16E` e `EA7900`. Isso confirma que a correção de centralização foi incorporada ao bundle nativo.

A captura do usuário também mostrou somente a parte inferior do círculo verde, o que é compatível com a tela estar rolada dentro do `ScrollView`: o cabeçalho permaneceu fixo enquanto o conteúdo superior foi deslocado. Não foi alterada a geometria do círculo nesta revisão para evitar uma regressão no topo já corrigido.

> **Estado de validação:** IPA nativa compilada, auditada e arquivada. A build 199 aguarda instalação e confirmação física no SideStore; ainda não deve ser considerada aprovada.
