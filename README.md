# Portfólio Técnico | PCM - Planejamento de Materiais e PCP Ferroviário

Repositório dedicado à documentação de metodologias, estudos de caso e estruturas de planejamento aplicadas à **manutenção ferroviária (locomotivas e vagões)** e à **gestão de oficinas de componentes**, consolidando **6 anos e 10 meses** de experiência prática na cadeia de suprimentos e produção de manutenção.

> **Nota de Confidencialidade e Anonimização:** Todos os estudos de caso, fluxos e modelos apresentados neste repositório foram anonimizados para preservar a propriedade intelectual e dados sensíveis operacionais. Os indicadores numéricos refletem resultados reais consolidados, enquanto códigos de materiais, sistemas e planilhas de exemplo são ilustrativos.

---
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/f225a7aa-3624-4b09-9c50-e266b1033db1" />


## Trajetória e Escopo de Atuação

### 1. Gestão do PCP — Planejamento e Controle da Produção de Componentes (2 anos)
Gestão da programação fabril da oficina de componentes ferroviários, conectando a demanda da manutenção de frota à capacidade produtiva interna e externa:
- **Aderência de Produção:** Alcance e sustentação de **aderência acima de 90%** na linha de componentes por meio do alinhamento contínuo entre demanda, capacidade instalada e disponibilidade de insumos.
- **Sequenciamento de Ordens de Produção:** Priorização e programação de ordens de reparação de componentes conforme criticidade operacional da frota e disponibilidade de recursos.
- **Balanceamento de Carga e Capacidade:** Distribuição da demanda entre postos de trabalho e equipes da oficina para evitar gargalos e sobrecarga em etapas críticas.
- **Redução de Lead Time Interno:** Otimização do fluxo entre desmontagem, recuperação, testes e liberação, reduzindo o tempo total de ciclo na reforma de componentes.
- **Implantação de Reparo Externo (Cost Avoidance):** Estruturação e implantação do fluxo de reparação externa de válvulas de freio de vagões (contornando a restrição de capacidade interna na gaveta), viabilizando a recuperação de **~180 válvulas/ano** e gerando **economia superior a R$ 200 mil** em custo evitado com aquisição de conjuntos novos.

### 2. Planejamento de Materiais e Componentes de Médio Prazo (4 anos e 10 meses)
Planejamento estratégico e tático do abastecimento de materiais críticos para manutenção preventiva, corretiva e reformas pesadas de locomotivas e vagões:
- **Planejamento de Médio Prazo:** Estruturação da previsão de demanda nos horizontes **Mapa 52 Semanas** e **M+3**, garantindo previsibilidade no abastecimento das oficinas.
- **Recuperação de Disponibilidade de Frota:** Liberação de **3 locomotivas paradas há mais de 1 ano** aguardando recursos, mapeando e destravando o fornecimento de itens críticos junto às áreas de apoio.
- **Projetos de Recuperação e Reparo Pesado:** Planejamento e abastecimento de itens estruturais e específicos para projetos de reforma de vagões acidentados e de reparo pesado.
- **Interface Operacional e KPIs:** Otimização da comunicação entre **Manutenção, Suprimentos e Armazém** e monitoramento contínuo de **Cobertura de Materiais** e **Locomotivas Paradas Aguardando Recursos**, conduzindo planos preventivos contra rupturas.

---

## Resumo de Impacto (Desafio → Ação → Resultado)

| Frente | Desafio Operacional | Ação Estruturada | Resultado Alcançado |
| :--- | :--- | :--- | :--- |
| **PCP / Reparo Externo** | Falta de capacidade interna para recuperação de gavetas de válvulas de freio | Desenho e implantação do fluxo de reparo externo com controle de qualidade e retorno | **~180 válvulas/ano** recuperadas e **> R$ 200 mil** em custo evitado |
| **PCP / Oficina** | Variação de demanda, gargalos entre postos e lead time longo de reforma | Sequenciamento por criticidade, balanceamento carga × capacidade e otimização do ciclo | **Aderência de produção > 90%** na linha de componentes |
| **Materiais / Frota** | Locomotivas imobilizadas por falta de componentes críticos | Mapeamento de pendências, priorização e destravamento junto a Suprimentos e apoio | **3 locomotivas liberadas** (paradas há > 1 ano) |
| **Materiais / Médio Prazo** | Risco de ruptura no abastecimento de oficinas e reformas pesadas | Previsão em **Mapa 52 Semanas / M+3** e gestão ativa de cobertura de estoque | Cumprimento de cronogramas de reforma e redução de rupturas |

---

## Conexão com Dados, IA e Engenharia
Essa base operacional também fundamenta minha atuação acadêmica e analítica em **Gestão da Manutenção (MBA)**, **Análise de Dados** e **Inteligência Artificial aplicada à manutenção preditiva** (como a redução de descarte prematuro de ativos).

---

## Estrutura do Repositório

```text
portfolio-pcm-pcp-ferroviario/
├── README.md                                        # Visão geral, trajetória e resumo de impacto
├── 01-gestao-pcp-componentes/
│   ├── estudo-caso-reparo-externo-valvulas.md       # Fluxo externo de válvulas (~180/ano, > R$ 200 mil)
│   ├── gestao-aderencia-producao-90.md              # Alinhamento demanda × capacidade × insumos (> 90%)
│   └── sequenciamento-capacidade-e-lead-time.md     # Priorização de ordens, carga × capacidade e ciclo
├── 02-planejamento-materiais-frota/
│   ├── estudo-caso-locomotivas-paradas.md           # Destravamento de 3 locomotivas (> 1 ano paradas)
│   ├── estudo-caso-reparo-externo-e-disponibilidade.md # Reparo externo, materiais e disponibilidade da frota
│   └── metodologia-52-semanas-e-kpis.md             # Horizonte 52 semanas/M+3, cobertura e KPIs
└── templates-anonimizados/
    ├── checklist-liberacao-materiais.md             # Critérios para liberação de kits e ordens
    └── modelo-acompanhamento-cobertura-pcp.md       # Estrutura ilustrativa de controle de cobertura e carga
