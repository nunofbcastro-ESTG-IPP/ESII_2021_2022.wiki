![Logo ESTG](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/images/logo_estg.png?raw=true)
**Note: This wiki is a copy of the school repository, so it may contain links that do not work.**

**1. Grupo da equipa no Teams:**
---
- [Link para entrar no grupo](https://teams.microsoft.com/l/team/19%3aFxhqIg33XmqpJikKmUf_wma4y-BfQcV90Z85u-3WWKE1%40thread.tacv2/conversations?groupId=b004fd8b-7d88-4fb6-8e2a-9d0e4bd08585&tenantId=d51de596-45a0-4aa5-a0d8-47d1c958aa32)

**2. User stories:**
---
- [Calcular o número médio de encomendas por dia](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/3)
- [Adicionar encomenda](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/5)
- [Calcular número médio de produtos por transação](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/6)
- [Calcular o total de custos de envio num determinado período de tempo](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/10)
- [Calcular o custo de envio de uma determinada encomenda](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/4)
- [Calcular o valor médio das transações](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/7)
- [Calcular o valor médio de vendas e compras por distrito](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/8)
- [Atribuir encomendas a contentores](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/11)
- [Cancelar encomenda](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/22)

**3. Requisitos:**
---
- [Página dos Requisitos](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/requirements_management/requirements)

**4. Desenho Estruturado:**
---
- [Desenho Estruturado para o Módulo transações](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/12)
- [Desenho Estruturado para o Módulo de cálculo de custos](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/24)
- [Desenho Estruturado para o Módulo de Expedições](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/32)

**5. Desenho Detalhado:**
---
- [Desenho Detalhado para o Módulo transações](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/13)
- [Desenho Detalhado para o módulo de cálculo de custos](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/25)
- [Desenho Detalhado para o Módulo de expedição](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/issues/33)

**6. Black Box:**
---
1. Classe GestaoEncomendas
    1. [Método addEncomenda](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/GestaoEncomendas/addEncomenda.xlsx)    
    1. [Método cancelarEncomenda](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/GestaoEncomendas/cancelarEncomenda.xlsx)
    1. [Método findEncomenda](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/GestaoEncomendas/findEncomenda.xlsx) 
1. Classe Estatisticas
    1. [Método getNumMedioEncomendasPorDia](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Estatisticas/getNumMedioEncomendasPorDia.xlsx)
    1. [Método getNumMedioProdutosPorTransacao](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Estatisticas/getNumMedioProdutosPorTransacao.xlsx)
    1. [Método getValorMedioTransacoes](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Estatisticas/getValorMedioTransacoes.xlsx)
    1. [Método getTotalCustosEnvio](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Estatisticas/getTotalCustosEnvio.xlsx)
    1. [Método getValorMedioVendasComprasPorDistrito](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Estatisticas/getValorMedioVendasComprasPorDistrito.xlsx)
1. Classe TransactionEncomenda 
    1. [Método addTransactionLine](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/TransactionEncomenda/addTransactionLine.xlsx)
1. Classe Custos
    1. [Método calculaCustoEnvio](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Custos/calculaCustoEnvio.xlsx)  
1. Classe Custos
    1. [Método assignEncomendas](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Analise_ECP_BVA/Expedições/assignEncomendas.xlsx)

**7. White Box:**
---
- [V1](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/5e4533c400a6eee21984dfbc3dd13f9cb84089f9/Documentação/WhiteBoxReport/WhiteBoxTests_Report.pdf)
- [V2](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/4025405e88a337f88d67b5a465e5560f99579efa/Documentação/WhiteBoxReport/WhiteBoxTests_Report.pdf)
- [V3](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/WhiteBoxReport/WhiteBoxTests_Report.pdf)

![](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/images/PipelineWiki.png?raw=true)

**8. Test Case Specification:**
---
- [V1](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/15b46dff2c3d6f359a5a385e13fd9c78a6736157/Documentação/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)
- [V2](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/0029203e0a4e789959d725665234ab75384f949c/Documentação/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)
- [V3](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/832aab15ce1b9c99186d99f1ab22b64af19461d9/Documentação/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)
- [V4](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/4fb15178e2cc11c7a3ed8149de3a3f7a0dbc622e/Documentação/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)
- [V5](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/04e9a8da9a65b037979dc508b4886b5ba63f746f/Documentação/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)
- [V6](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/810dccd60c6517b9cc34ffd6b9b3b99d70bdfd6a/Documenta%C3%A7%C3%A3o/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)
- [V7](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/TestCaseReports/TestCaseSpecification/TestCaseSpecification.pdf)

**9. Test Case Outline:**
---
- [V1](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/832aab15ce1b9c99186d99f1ab22b64af19461d9/Documentação/TestCaseReports/TestCaseOutline/TestCaseOutline.docx.pdf)
- [V2](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/4fb15178e2cc11c7a3ed8149de3a3f7a0dbc622e/Documentação/TestCaseReports/TestCaseOutline/TestCaseOutline.pdf)
- [V3](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/a2117328cb6c388b957dc563b5f3dd674c882d9b/Documentação/TestCaseReports/TestCaseOutline/TestCaseOutline.pdf)
- [V4](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/bbee4386cb816c63594c029e3e29bcd2a99e1035/Documentação/TestCaseReports/TestCaseOutline/TestCaseOutline.pdf)
- [V5](https://gitlab.estg.ipp.pt/esii.grupo1213/esii-grupo1213-tp2/-/blob/4025405e88a337f88d67b5a465e5560f99579efa/Documentação/TestCaseReports/TestCaseOutline/TestCaseOutline.pdf)
- [V6](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/TestCaseReports/TestCaseOutline/TestCaseOutline.pdf)

**10. Structure Diagram:**
---
- [Pasta com o Structure Diagram](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/tree/main/Documentação/StructureDiagram)

**11. SCM PLAN:**
---
- [Página do SCM PLAN](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/SCM_PLAN/SCM_PLAN.pdf)

**12. Relatório:**
---
- [Página do Relatório](https://github.com/nunofbcastro-ESTG-IPP/ESII_2021_2022/blob/main/Documentação/Relatório/Relatório.pdf)