# Auditoria da IPA Inter 1.2.73/build 193

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.73 |
| Build | 193 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`59a4358`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/59a4358) |
| Checkpoint anterior | [`before-receipt-typography-1.2.72-build-192`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-typography-1.2.72-build-192) |
| GitHub Action | [`32970320950`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32970320950) |
| Arquivo no backup | `Inter-1.2.73-build-193.ipa` |
| Tamanho | 10.388.795 bytes |
| SHA-256 | `18f6ab2afcdc76a4ed3dae4c2af1f10211735d2a65dbb49b07ad1c17821e968f` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.73` |
| Versão de build | `193` |
| Bundle ID | `com.app.notificacaoios` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.73, build 193, bundle ID correto |
| `git diff --check` | PASS |

## Escopo desta revisão

A build 193 mantém a correção dos ícones nativos introduzida na build 192 e troca apenas a variante do atalho de início para o símbolo contornado da referência antiga. O detalhe usa SF Symbols somente para seta, início, check e comprovante; os demais ícones continuam no fallback Material já validado.

A tipografia do comprovante foi aproximada da referência lado a lado com uma escala mais compacta: título do cabeçalho em 20 pt, `Pix enviado` e valor em 25 pt, títulos de seção em 20 pt e pesos semibold. A margem interna aumentou para 24 pt, os intervalos verticais foram reduzidos e o ID passou a usar sufixo determinístico de 16 caracteres, mantendo `E004`, data/hora e estabilidade, para permanecer em uma linha como na referência.

Os dados do comprovante continuam dinâmicos. Valor, nome, CPF/CNPJ e instituição permanecem editáveis por toque e persistentes; nenhum valor foi fixado no código. O botão `Compartilhar comprovante` continua visível e inativo.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas aguarda instalação e comparação física no SideStore. A build 193 é de teste e não deve ser considerada aprovada antes da confirmação do usuário.
