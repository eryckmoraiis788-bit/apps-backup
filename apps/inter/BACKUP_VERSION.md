# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste: 1.2.62
- Build: 182
- Commit de origem: [`7977aa2`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/7977aa2)
- IPA correspondente: `Inter-1.2.62-build-182.ipa`
- Auditoria estrutural: AUDIT=PASS
- Validação física desta versão: pendente
- Versão de referência aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32877842471`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32877842471)
- SHA-256: `77905922f2dff18dad9d73f5f5467690e872bfdd9e0906f858da9ad8274a7a63`
- Relatório: [`IPA_AUDIT_1.2.62-build-182.md`](./IPA_AUDIT_1.2.62-build-182.md)

A versão 1.2.62/build 182 contém o primeiro lote de melhorias de baixo risco: versão dinâmica em Ajustes, atualização da permissão ao retornar ao app, cartão de imagem acionável e acessível na tela Compor, consumo dos parâmetros de uso/edição da biblioteca de Modelos, `expo-asset` como dependência peer e `expo-constants` alinhado para eliminar duplicidade nativa.

O preview web confirmou o salvamento de um modelo e seu uso para preencher a tela Compor. A IPA foi gerada pela Action com sucesso, passou pelo teste de integridade do pacote, pelos metadados do `Info.plist`, pelo TypeScript e pelos testes automatizados disponíveis. Esta versão deve ser testada no SideStore antes de substituir a 1.2.61/build 181 como referência aprovada.
