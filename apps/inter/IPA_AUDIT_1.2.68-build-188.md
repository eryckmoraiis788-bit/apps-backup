# Auditoria da IPA Inter 1.2.68/build 188

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.68 |
| Build | 188 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`3f6739c`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/3f6739c) |
| Checkpoint anterior | [`before-receipt-edit-1.2.67-build-187`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-edit-1.2.67-build-187) |
| GitHub Action | [`32911547414`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32911547414) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.68-build-188.ipa` |
| Tamanho | 10.385.686 bytes |
| SHA-256 | `c2b55d7b292a949789807b41acaeb3827774070f1f0c047bd846a5251c6b9f72` |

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
| Versão curta | `1.2.68` |
| Versão de build | `188` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.68, build 188, bundle ID correto |
| Preview web | PASS — edição de valor e persistência após recarregar verificadas |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.68/build 188 cria um armazenamento persistente separado para os comprovantes, sem alterar o Histórico. Cada emissão imediata gera um comprovante automaticamente; notificações agendadas geram comprovante quando são recebidas ou reconhecidas como entregues pelo aplicativo.

No detalhe do comprovante, o valor pode ser tocado e alterado. O nome é inicialmente extraído do destinatário indicado no texto da notificação, o CPF/CNPJ mascarado recebe números centrais novos a cada comprovante e a instituição inicia como **Cloudwalk Ip LTDA**. Os quatro campos podem ser editados por meio de editor local e permanecem salvos após reabrir o comprovante. O botão **Compartilhar comprovante** continua visível, porém desativado.

A referência visual do print foi preservada no restante da tela: cabeçalho, círculo verde, textos, data, horário, ID, seções e botões. Não houve alteração no ícone aprovado, nas cores gerais ou nas telas existentes.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e teste no SideStore. A versão 1.2.67/build 187 permanece como rollback seguro até a confirmação física do usuário.
