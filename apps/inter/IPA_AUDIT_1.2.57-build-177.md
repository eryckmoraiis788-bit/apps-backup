# Auditoria da IPA Inter 1.2.57/build 177

**Data do build:** 25/08/2026  
**Commit de origem:** [`34bbc44`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/34bbc44)  
**GitHub Action:** [`32854183722`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32854183722)  
**Arquivo:** `Inter-1.2.57-build-177.ipa`

## Resultado

> **AUDIT=PASS para compilação, integridade do pacote e metadados.** O teste visual definitivo da escala do ícone deve ser feito no iPhone após instalar esta nova versão pelo SideStore.

| Verificação | Resultado | Evidência |
|---|---:|---|
| Action concluída | PASS | Run `32854183722` |
| Job iOS concluído | PASS | `Build unsigned iOS IPA for SideStore` |
| Commit de origem | PASS | `34bbc44` |
| Pacote ZIP íntegro | PASS | `unzip -t`: nenhum erro |
| Executável presente | PASS | `Payload/Inter.app/Inter` |
| Bundle JavaScript presente | PASS | `Payload/Inter.app/main.jsbundle` |
| Ícone no bundle presente | PASS | `AppIcon60x60@2x.png` e Assets.car |
| TypeScript | PASS | `pnpm check` |
| Testes | PASS | 5 aprovados; 1 ignorado |

## Metadados do `Info.plist`

| Campo | Valor |
|---|---|
| Nome exibido | `Inter` |
| Versão | `1.2.57` |
| Build | `177` |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS `15.1` |
| Executável | `Inter` |
| Famílias de dispositivos | iPhone e iPad (`1, 2`) |

## Alteração visual

A correção substituiu os assets full-color `icon.png`, `android-icon-foreground.png`, `favicon.png` e `splash-icon.png` por uma versão com o símbolo laranja moderadamente reduzido, mantendo a geometria, a cor e o fundo escuro preenchendo 100% do quadrado. O objetivo é aproximar o resultado da versão à direita da referência enviada pelo usuário.

## SHA-256

```text
91188d9b24e987bc12e9264b8c42e1546e4cf2dfc7458a55553eafd449c40c49
```

## Limite da auditoria

As verificações acima confirmam que a IPA foi compilada e não está corrompida. Elas não substituem o teste físico do novo ícone no iPhone. Para validar o resultado final, instale a **1.2.57/build 177** pelo SideStore e compare o ícone exibido na tela inicial com a referência à direita. Mantenha a versão anterior até confirmar que a nova aparência foi aprovada.
