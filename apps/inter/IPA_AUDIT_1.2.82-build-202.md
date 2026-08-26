# Auditoria de Compilação — Inter 1.2.82 (Build 202)

## Resumo

Esta build aplica os ajustes visuais confirmados na comparação entre o projeto antigo e a IPA: espaçamento vertical maior entre as linhas de `Quem recebeu` e divisor horizontal tracejado. A estrutura visual horizontal de cada par (`Nome`, `CPF/CNPJ` e `Instituição`) foi preservada, assim como o `Pressable` absoluto separado para edição.

## Metadados da IPA

| Campo | Resultado |
|---|---|
| Aplicativo | Inter |
| Bundle ID | `com.app.notificacaoios` |
| Versão | `1.2.82` |
| Build | `202` |
| iOS mínimo | `15.1` |
| Action | `33020848587` |
| Commit de código | `6ceab8c` |
| SHA-256 | `b0efb0aa232637c255757dbe38f1c3091d4889686606e93e8e9540386df6e0cd` |

## Verificações

| Verificação | Resultado |
|---|---|
| `Info.plist` | PASS — versão 1.2.82/build 202 |
| Bundle ID | PASS — `com.app.notificacaoios` |
| Payload e executável | PASS |
| `main.jsbundle` | PASS |
| Integridade ZIP | PASS |
| TypeScript | PASS |
| Testes | PASS — 21 testes; 1 ignorado por configuração existente |
| Lint | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |

## Marcadores estruturais

O bundle contém os textos da tela, `absoluteFillObject` para o overlay de toque e `borderStyle: dashed` incorporado no código compilado. O preview confirmou a cadência vertical mais aberta sem retirar a edição ou a persistência dos três campos.

## Estado físico

A IPA está arquivada para teste no SideStore. A comparação física final ainda depende da instalação desta build no iPhone; portanto, esta versão não deve ser chamada de aprovada antes da confirmação do usuário.
