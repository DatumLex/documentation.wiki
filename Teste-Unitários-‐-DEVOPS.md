# DevOps no DatumLex

## Introdução

Este documento estabelece os parâmetros e requisitos técnicos de Testes Unitários dentro da dimensão de DevOps da equipe Legacy Tech.

## Primeira dimensão: DevOps

Os Testes Unitários atuam como a primeira validação de funcionamento e o principal Quality Gate automatizado dentro da esteira de Integração Contínua (CI). Eles têm o papel de validar isoladamente as menores unidades de código manipuláveis do sistema, como funções de importação e coleta de dados, testes de pipeline, NLP, integridade com o banco, métodos de serviços de API e componentes visuais individuais. O objetivo é garantir que a lógica do sistema determinada, seja seguida, ao automaticamente a cada alteração, os testes unitários fornecem mensagens e relatório de testes aos desenvolvedores, impedindo que defeitos lógicos ou regressões de bugs antigos alcancem os ambientes de homologação e produção, reduzindo drasticamente o custo de manutenção do software.

## Onde estão os testes e porque existem? 

| Etapa da aplicação | Onde encontrar os testes | O que verificam e por quê |
| --- | --- | --- |
| Coleta e importação | [Pipeline](../backend/tests/test_pipeline.py) e [DataJud](../backend/tests/test_datajud_timeout.py) | Simulam falhas e atrasos da fonte para conferir se a coleta trata erros e respeita o tempo limite. |
| Processamento de linguagem natural (NLP) | [Anotações](../backend/tests/test_annotation_contract.py) e [evidências](../backend/tests/test_nlp_evidence.py) | Comparam trechos citados com o texto original para detectar evidências incorretas. |
| API Django | [Contas](../backend/tests/test_accounts.py) e [contexto analítico](../backend/tests/test_analytical_context.py) | Conferem permissões, tribunais e datas para evitar consultas fora do escopo autorizado. |
| Interface React | [Testes unitários](../frontend/tests/unit/) | Verificam a formatação do número CNJ e o resumo das teses para preservar zeros à esquerda, negações e condições. |
| Navegador | [Filtros](../frontend/tests/dashboard-filters.mjs) e [exportação em PDF](../frontend/tests/pdf-export.mjs) | Simulam ações do usuário para detectar falhas ao filtrar resultados ou exportar relatórios. |
| Ferramentas auxiliares | [Validação de NLP](../tools/nlp_validation/) e [doutrina](../tools/doctrine/) | Conferem a revisão das anotações e a preservação dos documentos originais para manter a rastreabilidade das fontes. |

<div align="center">
  <img width="800" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/456e5cfd-b1c9-4771-9d90-4e0fd09f633f">
</div>

## Parâmetros e Condições de Funcionamento
- **Ecossistema Frontend:** A infraestrutura de testes utiliza o executor nativo do Node.js (node:test), responsável pela execução dos testes unitários da aplicação React/JavaScript. Para simulação das interações do usuário no navegador, utiliza-se o Playwright. A análise de cobertura é realizada pelo mecanismo nativo de cobertura do Node.js.
- **Ecossistema Backend:** O ambiente utiliza o framework pytest, integrado ao pytest-django, juntamente com o executor nativo do Django (manage.py test). A integração contínua utiliza Python 3.13. O rastreamento de cobertura é realizado pelo pacote Coverage.py, responsável por identificar as linhas e ramificações de código executadas durante os testes.
- **Análise Estática e Métricas:** A aplicação utiliza o Ruff para análise estática do código Python e o ESLint para o frontend. Possui configuração para o SonarQube local e um mecanismo próprio de consolidação das métricas de cobertura, através do script test-report.py, que gera relatórios em formato HTML contendo os resultados dos testes e os indicadores de cobertura.
- **Ambiente de Execução (CI):** A orquestração automatizada é realizada pelo GitHub Actions, utilizando executores windows-latest e ubuntu-latest. Para o isolamento dos testes, são utilizados SQLite em memória e PostgreSQL 17 em contêiner temporário, permitindo a validação das funcionalidades sem interferir no banco de dados de produção. Os fluxos são acionados automaticamente em pull requests e atualizações da branch main.