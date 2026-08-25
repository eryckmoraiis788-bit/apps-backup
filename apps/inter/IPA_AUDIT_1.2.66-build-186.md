# Auditoria da IPA Inter 1.2.66/build 186

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.66 |
| Build | 186 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`0a9e6f5`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/0a9e6f5) |
| Checkpoint anterior | [`before-comprovantes-1.2.65-build-185`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-comprovantes-1.2.65-build-185) |
| GitHub Action | [`32905785782`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32905785782) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.66-build-186.ipa` |
| Tamanho | 10.381.875 bytes |
| SHA-256 | `358f1e1ee053d9eda3d3ccbe37655e523e2bfcf9d08d46817ca0aa1f0fd2add0` |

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
| Versão curta | `1.2.66` |
| Versão de build | `186` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 13 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.66, build 186, bundle ID correto |
| Preview web | PASS — ordem das abas, estado vazio, lista com registro e detalhe verificados |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.66/build 186 adiciona a aba **Comprovantes** imediatamente à direita de **Agendar** e antes de **Ajustes**. A lista é derivada dos registros locais já persistidos, sem criar uma segunda fonte de dados. Notificações imediatas aparecem como comprovantes após a emissão, e notificações agendadas aparecem depois que o aplicativo reconhece a entrega ao sincronizar os agendamentos.

A tela de detalhe reproduz a referência visual fornecida pelo usuário: cabeçalho com retorno e início, círculo verde de sucesso, título **Pix enviado**, valor, seções **Sobre a transação** e **Quem recebeu**, ID, CPF/CNPJ mascarado, instituição e os botões **Compartilhar comprovante** e **Realizar novo Pix**. O compartilhamento está visível, porém desativado nesta fase; o segundo botão retorna para Compor.

Não houve alteração no ícone aprovado, nas cores gerais ou nas telas existentes. A versão 1.2.65/build 185 permanece como referência aprovada e rollback seguro até a validação física desta nova build.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e teste no SideStore. Não deve ser promovida a referência aprovada antes da confirmação física do usuário.
