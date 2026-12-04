<div align="center">

# EvidentGraph

**Análise de impacto de mudanças com evidência rastreável em APIs, dados, sistemas e agentes.**  
*Traceable, evidence-based change impact analysis across APIs, data, systems, and agents.*

[![Live Demo](https://img.shields.io/badge/Demo-evidentgraph.vercel.app-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://evidentgraph.vercel.app)
[![Repository](https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/evidentgraph/evidentgraph.github.io)
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/evidentgraph/evidentgraph.github.io)

</div>

---

### O Problema & Nossa Tese | The Problem & Our Thesis

**PT-BR:**  
Antes de aprovar uma mudança em produção, equipes de software e plataforma precisam responder a três perguntas críticas: **o que mudou, quais integrações podem ser afetadas e o que ainda falta verificar**. Documentação estática e suposições falham quando sistemas escalam.

A **EvidentGraph** reúne configuração, catálogos, contratos de API, políticas de autorização, *lineage* e registros de execução em um único grafo navegável para separar o que foi **configurado**, o que foi **efetivamente observado** e o que permanece **não verificado**.

**EN:**  
Before approving a production change, software and platform teams must answer three critical questions: **what changed, which integrations may be affected, and what remains unverified**. Static documentation and guesswork break down at scale.

**EvidentGraph** unifies configuration, catalogs, API contracts, authorization policies, lineage, and runtime execution logs into a single navigable graph to clearly distinguish what is **configured**, what has been **actually observed**, and what remains **unverified**.

---

### Como Funciona | How It Works

```text
┌─────────────────────────┐      ┌──────────────────────────┐      ┌─────────────────────────┐
│   Fontes de Evidência   │      │      EvidentGraph        │      │    Decisão Auditável    │
├─────────────────────────┤      ├──────────────────────────┤      ├─────────────────────────┤
│ • Contratos OpenAPI     │ ───▶│ • Grafo de Dependências  │ ───▶ │ • Impacto Mapeado       │
│ • Catálogos & Config    │      │ • Rastreio de Lineage    │      │ • Lacunas de Verificação│
│ • Logs & OpenTelemetry  │      │ • Assistente com Fontes  │      │ • Evidência Rastreável  │
└─────────────────────────┘      └──────────────────────────┘      └─────────────────────────┘

```

---

### Experimente na Prática | Interactive Demos

Explore nossa demonstração pública em **[evidentgraph.vercel.app](https://www.google.com/url?sa=E&source=gmail&q=https://evidentgraph.vercel.app)** através de três cenários guiados:

| Experiência | O que você investiga |
| --- | --- |
| **Caso Stripe** | Remoção de campos em contratos públicos (*Acacia* vs. *Basil*), comportamento de consumidores simulados e lacunas de execução (`UNKNOWN` / `NOT_VERIFIED`). |
| **Grupo Aurora** | Navegação em um catálogo com **240 ativos e 512 relações**, inspeção de impacto de mudanças, evidências e exportação de recortes. |
| **Governança de IA** | Auditoria de acesso e revogação de leitura, indisponibilidade de modelos e divergências entre configuração e execução observada. |

---

### Ecossistema & Repositórios | Ecosystem & Repositories

* **[evidentgraph.github.io](https://github.com/evidentgraph/evidentgraph.github.io)** — Aplicação principal, motor de análise de contratos, laboratório experimental (L1–L7), suítes de avaliação e documentação arquitetural.
* **Demonstrador Web** — Interface interativa hospedada na Vercel com revisão manual e Assistente de IA baseado exclusivamente nas evidências recortadas.

---

### Sobre o Projeto | About

Iniciativa de pesquisa aplicada e desenvolvimento de produto originada na **Residência em TIC (SiDi)**, focada em transformar engenharia de plataforma, governança de APIs e observabilidade de agentes de IA em processos verificáveis e auditáveis.

> **Quer colaborar, testar ou discutir arquitetura?**
> Acesse o [repositório principal](https://github.com/evidentgraph/evidentgraph.github.io), explore os casos na demo ou abra uma [Issue](https://www.google.com/search?q=https://github.com/evidentgraph/evidentgraph.github.io/issues).

```

```
