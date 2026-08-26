# Auditoria da IPA Inter 1.2.70/build 190

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.70 |
| Build | 190 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`03e0692`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/03e0692) |
| Checkpoint anterior | [`before-receipt-top-1.2.69-build-189`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-top-1.2.69-build-189) |
| GitHub Action | [`32961360388`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32961360388) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.70-build-190.ipa` |
| Tamanho | 10.386.926 bytes |
| SHA-256 | `0ced8826c2ebd644d7824e9db85eeedb12b5e7cdb24e769927e44540c6e8dbe7` |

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
| Versão curta | `1.2.70` |
| Versão de build | `190` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.70, build 190, bundle ID correto |
| Preview web | PASS — topo revisado após ampliar círculo/check e remover padding vertical extra |
| Máscara de documento | PASS — formato `***.234.567-89` |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.70/build 190 ajusta a parte superior do comprovante para reproduzir a referência definitiva enviada pelo usuário. O cabeçalho mantém o botão de voltar à esquerda, o título **Comprovante** centralizado e o botão inicial à direita. O círculo verde foi ampliado para 64 pontos, o check foi ajustado proporcionalmente, o padding superior extra foi removido e a sequência de `Pix enviado` e valor permanece centralizada.

A tipografia usa os pesos do sistema mais próximos da referência antiga. O restante da tela permanece inalterado: data, horário, ID, campos editáveis, máscara CPF/CNPJ, instituição, botão **Compartilhar comprovante** inativo e botão **Realizar novo Pix**.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e comparação física no SideStore. A versão 1.2.69/build 189 permanece como rollback seguro até a confirmação do usuário.
