# Auditoria da IPA Inter 1.2.56/build 176

**Data da auditoria:** 25/08/2026  
**Repositório de build:** [`eryckmoraiis788-bit/iOS-App`](https://github.com/eryckmoraiis788-bit/iOS-App)  
**Commit de origem:** [`d4d2849`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/d4d2849d197bcd2b868728aa5bd27c675e5f37db)  
**Arquivo:** `Inter-1.2.56-build-176.ipa`

## Resultado resumido

> **AUDIT=PASS para integridade do pacote e metadados.** A IPA foi gerada por uma GitHub Action concluída com sucesso e passou pelas verificações estruturais locais. A execução no iPhone — instalação pelo SideStore, abertura das telas e emissão efetiva de uma notificação — ainda precisa ser confirmada fisicamente no dispositivo.

| Verificação | Resultado | Evidência |
|---|---:|---|
| GitHub Action concluída | PASS | [Run 32599453385](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32599453385) |
| Job de compilação iOS concluído | PASS | `Build unsigned iOS IPA for SideStore` |
| Commit gerado | PASS | `d4d2849d197bcd2b868728aa5bd27c675e5f37db` |
| Arquivo ZIP/IPA íntegro | PASS | `unzip -t`: nenhum erro detectado |
| `Payload` presente | PASS | `Payload/Inter.app` |
| Executável presente | PASS | `Payload/Inter.app/Inter` |
| Bundle JavaScript presente | PASS | `Payload/Inter.app/main.jsbundle` |
| Ícones presentes | PASS | arquivos `AppIcon*` no bundle |
| TypeScript do projeto | PASS | `pnpm check` |
| Testes automatizados | PASS | 5 testes aprovados; 1 teste de autenticação ignorado |

## Metadados extraídos do `Info.plist`

| Campo | Valor |
|---|---|
| Nome exibido | `Inter` |
| Nome do bundle | `Inter` |
| Bundle identifier | `com.app.notificacaoios` |
| Versão | `1.2.56` |
| Build | `176` |
| Sistema mínimo | iOS `15.1` |
| Executável | `Inter` |
| Famílias de dispositivos | iPhone e iPad (`1, 2`) |
| Arquivos no bundle do aplicativo | 106 |

## Integridade e identificação

**SHA-256 da IPA:**

```text
dac93af02db5a342544ea9c7584713cdd75bb90cfb55be1e08596da41a2bd0aa
```

O hash foi calculado tanto no artefato baixado da Action quanto na cópia adicionada a este repositório. Os dois arquivos produziram o mesmo valor, confirmando que a cópia não foi alterada.

## O que esta auditoria comprova

A auditoria comprova que a Action terminou com sucesso, que a IPA é um pacote ZIP válido, que existe um aplicativo iOS completo dentro de `Payload/Inter.app`, que os metadados correspondem ao Inter 1.2.56/build 176 e que o código-fonte correspondente passa pelo TypeScript e pelos testes automatizados disponíveis.

## O que ainda precisa ser confirmado no iPhone

A auditoria não substitui um teste físico. Para afirmar que a IPA está **funcionando integralmente**, ela deve ser instalada no SideStore em um iPhone, aberta após remover ou atualizar a versão anterior, e testada nos fluxos principais: navegação entre Compor, Histórico, Agendar e Ajustes; preenchimento de uma notificação; emissão imediata; criação e uso de um modelo; agendamento; e recebimento da notificação pelo iOS. Também é necessário confirmar a permissão de notificações e, se aplicável, a imagem/anexo da notificação.

O backup, portanto, registra a IPA como **artefato compilado e estruturalmente auditado**, sem declarar validação física que ainda não foi realizada nesta sessão.
