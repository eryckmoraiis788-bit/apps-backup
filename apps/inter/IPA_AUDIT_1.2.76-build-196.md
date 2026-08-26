# Auditoria da IPA Inter 1.2.76/build 196

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.76 |
| Build | 196 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`003c12d`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/003c12d) |
| Checkpoint anterior | [`before-receipt-mask-buttons-1.2.75-build-195`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-mask-buttons-1.2.75-build-195) |
| GitHub Action | [`32986610649`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32986610649) |
| Arquivo no backup | `Inter-1.2.76-build-196.ipa` |
| Tamanho | 10.388.478 bytes |
| SHA-256 | `e4d1679d3e311247d20270dbb921cd1685899af0e4da7d59d658fe1c8366cb2a` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.76` |
| Versão de build | `196` |
| Bundle ID | `com.app.notificacaoios` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 21 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.76, build 196, bundle ID correto |
| `git diff --check` | PASS |

## Conferência do bundle

O `main.jsbundle` contém os textos dos dois botões, os marcadores de cor `EA7900` e `F2B16E` e a máscara `***.000.000-**`. Isso confirma que a alteração não ficou apenas no código-fonte: a implementação foi incorporada ao bundle nativo da IPA 196.

A máscara agora normaliza documentos para três asteriscos iniciais, seis números centrais variáveis e dois asteriscos finais, no formato `***.484.813-**`. A alteração também normaliza comprovantes antigos carregados do armazenamento local.

O botão `Compartilhar comprovante` é um bloco visual laranja, acessível como indisponível e sem ação funcional. O botão `Realizar novo Pix` mantém fundo branco, contorno laranja claro, largura total interna, altura e texto centralizado conforme o print antigo.

> **Estado de validação:** a IPA nativa foi compilada, auditada e arquivada, mas aguarda instalação e comparação física no SideStore. A build 196 é de teste e não deve ser considerada aprovada antes da confirmação do usuário.
