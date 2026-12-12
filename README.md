# LYRA-L

**LYRA — Hybrid Cognitive Architecture**

Camada cognitiva independente do ecossistema Phoenix, desenvolvida para compreender contexto, organizar memória, raciocinar sob incerteza e elaborar planos revisáveis com modelos locais.

> **PHOENIX GOVERNA. LYRA PENSA. THE HANDS EXECUTA.**

## Arquitetura

| Componente | Responsabilidade |
| --- | --- |
| Phoenix | Governança, autorização e políticas |
| LYRA | Contexto, memória, raciocínio, planejamento e revisão |
| The Hands | Execução de ações sob autorização |

LYRA combina inferência por modelos de linguagem com mecanismos determinísticos. Uma proposta gerada pelo modelo é um rascunho, não uma autorização de execução.

## Capacidades em desenvolvimento

- Memória persistente SQLite com escopo lógico, consentimento explícito, correção e esquecimento lógico.
- Seleção de contexto, identificação de contradições e invalidação de histórico após mudanças observadas na memória.
- Consulta estruturada e análise de alternativas sem consumo de tokens.
- Planejamento com dependências, orçamento abstrato e condições booleanas positivas e negativas.
- Análise de até 256 cenários condicionais e priorização de informações relevantes.
- Geração de alternativas com Ollama, autocrítica estruturada e reformulação limitada.
- Interface textual experimental e diagnóstico de inferência local.

## Estado do desenvolvimento

**Fase L9 — experimental.** O último checkpoint qualificado no ambiente Windows é `449f55203d9713889ae253aeb2a06e0fc98bf631` (636 testes aprovados, 1 ignorado, Ruff PASS na suíte selecionada). A candidata L9-043 obteve 651 testes aprovados no Linux e ainda aguarda qualificação Windows e Ruff.

Esses números se referem aos ambientes de desenvolvimento e não a uma execução de CI neste repositório. A publicação do código-fonte qualificado é uma etapa separada da documentação.

## Limites e segurança

- A memória contém informações relatadas, não fatos verificados externamente.
- Custos e alternativas gerados por IA são estimativas e hipóteses.
- Contagens de cenários não são probabilidades.
- O escopo lógico da memória não é uma fronteira de autenticação.
- A interface Qt e a confiabilidade semântica do planejamento com modelos reais ainda exigem validação.
- Integração operacional L10: **HOLD**. Não há autorização de execução nem implantação operacional.

## Tecnologias

Python · SQLite · Ollama · Qwen · HTTPX · pytest · Ruff

## Roadmap

| Fase | Escopo |
| --- | --- |
| L0–L3 | Isolamento, contexto, memória e preferências |
| L4–L6 | Planejamento, autocrítica e simulação sem execução |
| L7–L9 | Inferência local, interface experimental e avaliação |
| L10 | Integração governada, sujeita à qualificação conjunta |

Projeto em desenvolvimento independente. Não é um sistema operacional completo nem um assistente operacional pronto para produção.
