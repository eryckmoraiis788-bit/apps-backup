# Auditoria da IPA Inter 1.2.69/build 189

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.69 |
| Build | 189 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`5bc922b`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/5bc922b) |
| Checkpoint anterior | [`before-receipt-font-1.2.68-build-188`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-font-1.2.68-build-188) |
| GitHub Action | [`32913489485`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32913489485) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.69-build-189.ipa` |
| Tamanho | 10.386.913 bytes |
| SHA-256 | `b5f4293a39fe649985acd9c97440b1c88a0f01f5c9e96a8be0080d3cf014af38` |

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
| Versão curta | `1.2.69` |
| Versão de build | `189` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 20 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.69, build 189, bundle ID correto |
| Preview web | PASS — tipografia ajustada e máscara `***.234.567-89` confirmadas |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.69/build 189 ajusta os pesos tipográficos do detalhe do comprovante para aproximá-los da fonte e do peso visual observados no projeto antigo. O valor, o nome, o CPF/CNPJ e a instituição continuam editáveis e persistentes.

A máscara do documento foi corrigida para o padrão do print antigo: três asteriscos no início, dois blocos de três números centrais, hífen e dois dígitos finais visíveis, como em `***.516.969-93`. Documentos antigos e entradas editadas são normalizados para esse formato, e cada comprovante novo recebe números gerados independentemente.

A identidade visual geral, o ícone aprovado, as cores, a data, o horário, o ID, as seções e os botões foram preservados. O botão **Compartilhar comprovante** continua visível, porém inativo.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e comparação física no SideStore. A versão 1.2.68/build 188 permanece como rollback seguro até a confirmação do usuário.
