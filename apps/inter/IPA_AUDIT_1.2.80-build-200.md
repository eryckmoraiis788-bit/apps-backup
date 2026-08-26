# Auditoria da IPA Inter 1.2.80/build 200

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.80 |
| Build | 200 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`d6f1199`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/d6f1199) |
| Checkpoint anterior | [`before-receipt-recipient-grid-1.2.79-build-199`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-recipient-grid-1.2.79-build-199) |
| GitHub Action | [`33008956603`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/33008956603) |
| Arquivo | `Inter-1.2.80-build-200.ipa` |
| Tamanho | 10.388.936 bytes |
| SHA-256 | `8831aef5599c41564579dc938d35d66dc92d11013da691d26d6e1115362383ca` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.80` |
| Versão de build | `200` |
| Arquivos no payload | 106 |

## Validações do projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 21 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.80, build 200, bundle ID correto |
| `git diff --check` | PASS |

## Correção desta revisão

A captura física da build 199 mostrou que os valores de Nome, CPF/CNPJ e Instituição ainda não seguiam uma grade estável e que o espaçamento vertical continuava maior que na referência antiga. A build 200 substitui o `space-between` implícito por duas colunas determinísticas na grade de recebedor: rótulo com largura fixa de 92 pontos e valor em coluna flexível alinhada à direita com recuo interno de 28 pontos. O espaçamento adicional entre linhas foi removido (`marginBottom: 0`), mantendo a altura de linha em 21 pontos e o alinhamento vertical central.

O botão `Realizar novo Pix` não foi alterado nesta revisão; sua centralização confirmada na build 199 foi preservada.

A auditoria do `main.jsbundle` confirmou os marcadores `recipientLabel`, `recipientValueColumn`, `recipientRow`, `newPixButtonFrame` e `Realizar novo Pix`. Isso confirma que a nova grade entrou no bundle nativo e que o botão anterior continua presente.

> **Estado de validação:** IPA nativa compilada, auditada e arquivada. A build 200 aguarda instalação e comparação física no SideStore; ainda não deve ser considerada aprovada.
