# Auditoria da IPA Inter 1.2.61/build 181

**Data do build:** 25/08/2026  
**Commit de origem:** [`9f24156`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9f24156)  
**GitHub Action:** [`32859644695`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32859644695)  
**Arquivo:** `Inter-1.2.61-build-181.ipa`

## Resultado

> **AUDIT=PASS para compilação, integridade do pacote, metadados e incorporação dos assets com cores ajustadas.** Ainda é necessário instalar esta versão no iPhone para confirmar visualmente o resultado na tela inicial.

| Verificação | Resultado | Evidência |
|---|---:|---|
| Action concluída | PASS | Run `32859644695` |
| Job iOS concluído | PASS | `Build unsigned iOS IPA for SideStore` |
| Commit de origem | PASS | `9f24156` |
| Pacote ZIP íntegro | PASS | `unzip -t`: nenhum erro |
| Executável presente | PASS | `Payload/Inter.app/Inter` |
| Bundle JavaScript presente | PASS | `Payload/Inter.app/main.jsbundle` |
| Ícone nativo presente | PASS | `AppIcon60x60@2x.png` e `Assets.car` |
| TypeScript | PASS | `pnpm check` |
| Testes | PASS | 5 aprovados; 1 ignorado |

## Metadados do `Info.plist`

| Campo | Valor |
|---|---|
| Nome exibido | `Inter` |
| Versão | `1.2.61` |
| Build | `181` |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS `15.1` |
| Executável | `Inter` |
| Famílias de dispositivos | iPhone e iPad (`1`, `2`) |

## Ajuste comparado com IMG_0060

A medição do screenshot encontrou o símbolo esquerdo em aproximadamente 109 × 107 px e o símbolo direito em aproximadamente 110 × 107 px. A versão 1.2.61 preserva o bounding box final `421,441,1510,1510` no canvas 1920 × 1920, portanto não altera o tamanho nem a posição que já estavam alinhados.

A diferença cromática foi corrigida. O fundo final usa `#2E2E2E`, correspondente ao tom carvão medido no interior do ícone direito. O símbolo usa `#EA702D`, um laranja mais profundo e menos amarelado, próximo do tom medido na referência. Os assets `icon.png`, `android-icon-foreground.png`, `favicon.png` e `splash-icon.png` foram sincronizados.

## SHA-256

```text
fa567d3e94601fbc7ff7f3f16be82b29c063d1d93aa3a600978495f33c7b955f
```

## Limite da auditoria

As verificações confirmam que a IPA foi compilada, que o pacote não está corrompido e que os metadados e assets corrigidos estão presentes no bundle nativo. A auditoria não substitui o teste físico do ícone renderizado pelo SpringBoard. Instale especificamente a **1.2.61/build 181** pelo SideStore e compare-a com a referência. Se o iOS mostrar a versão antiga, remova o app anterior antes de reinstalar para eliminar o cache visual.
