# Manifesto do backup Inter

- Aplicativo: Inter
- Versão: 1.2.60
- Build: 180
- Commit de origem: [`e7bdbe0`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/e7bdbe0)
- IPA correspondente: `Inter-1.2.60-build-180.ipa`
- Auditoria estrutural: AUDIT=PASS
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32856734892`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32856734892)
- SHA-256: `03d4e5d7ea6fba389b54a8725616fd015bdc7231cd872c58850ede506327eb7f`
- Relatório: [`IPA_AUDIT_1.2.60-build-180.md`](./IPA_AUDIT_1.2.60-build-180.md)
- Versão anterior preservada: `Inter-1.2.59-build-179.ipa`

A versão 1.2.60/build 180 contém o ajuste final baseado no IMG_0059: o símbolo laranja foi alinhado ao bounding box medido da referência, mantendo praticamente o mesmo tamanho, e o fundo foi fixado em `#2D2D2D`. O laranja foi normalizado para `#F07800`.

Os assets full-color `icon.png`, `android-icon-foreground.png`, `favicon.png` e `splash-icon.png` foram sincronizados. A IPA foi gerada pela Action com sucesso e passou pelo teste de integridade do pacote, pelos metadados do `Info.plist`, pelo TypeScript e pelos testes automatizados disponíveis. A confirmação visual final no iPhone ainda depende da instalação desta nova versão pelo SideStore.
