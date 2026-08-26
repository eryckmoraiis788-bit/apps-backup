# Auditoria da IPA Inter 1.2.71/build 191

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.71 |
| Build | 191 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`9b40670`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9b40670) |
| Checkpoint anterior | [`before-receipt-icons-header-1.2.70-build-190`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-icons-header-1.2.70-build-190) |
| GitHub Action | [`32965145173`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32965145173) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.71-build-191.ipa` |
| Tamanho | 10.386.209 bytes |
| SHA-256 | `1009b0554857f72182bd9f89d5f61103a607ce177902636dfa2d399a749f6271` |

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
| Versão curta | `1.2.71` |
| Versão de build | `191` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.71, build 191, bundle ID correto |
| Preview web | PASS — seta, casa e check renderizados sem fallback `?`; lápis extras removidos |
| Máscara de documento | PASS — formato `***.234.567-89` |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.71/build 191 corrige a diferença observada nas capturas da IPA e do projeto antigo. O componente de ícones passou a usar SF Symbols nativos no iPhone, com Material Icons como fallback para web e Android. Isso corrige a seta de voltar, o ícone de início e o check do círculo verde, que apareciam como `?` na IPA anterior.

A barra de status recebe fundo branco. Os ícones de lápis ao lado de Nome, CPF/CNPJ e Instituição foram removidos para reproduzir a referência antiga; os quatro campos continuam editáveis ao tocar na linha. A tela mantém o topo com círculo verde grande, check proporcional, título, `Pix enviado`, valor, data, horário, ID e demais elementos do comprovante.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e comparação física no SideStore. A versão 1.2.70/build 190 permanece como rollback seguro até a confirmação do usuário.
