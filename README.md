# Financial Architecture Benchmark

Repositório de dados e código do Trabalho de Conclusão de Curso **"Arquiteturas monolítica e de microsserviços com IA para desenvolvimento de aplicações financeiras"** (MBA em Engenharia de Software – USP/ESALQ, 2026), de Juan Esteban Nino Rodriguez, sob orientação do Prof. Dr. Eduardo Fernando Mendes.

O estudo compara o desenvolvimento assistido por agentes de IA de uma mesma aplicação financeira simulada, inspirada no exercício [C$50 Finance](https://cs50.harvard.edu/x/2025/psets/9/finance/) do curso CS50 (Harvard), em duas arquiteturas: monolítica e de microsserviços. O experimento foi conduzido em três etapas, com automação e controle crescentes. Este repositório guarda o código gerado, os contratos, os prompts, o orquestrador e todos os artefatos usados no TCC.

> **Onde estão os resultados do TCC:** a análise principal usa as quatro execuções elegíveis da etapa 3, em `multiagent-provider-experiment/runs/` (ver [Execuções elegíveis](#execuções-elegíveis-da-análise-principal)).

---

## Visão geral das etapas

| Etapa | Diretório | Como foi feita | Papel no TCC |
|---|---|---|---|
| 1 | `legacy-chatpt/` | ChatGPT (GPT-5.6 Sol) via chat; o autor criou os arquivos e executou os comandos manualmente | Exploratória e origem das *baselines* |
| — | `tcc-financeiro/` | Claude com quatro papéis de agente, com o autor mediando as conversas, sem orquestração automática | Referência histórica, não usada na análise |
| 2 | `multiagent-experiment/` | Claude Code com um orquestrador em Python, *baselines* congeladas e contratos estruturados | Amadurecimento do instrumento |
| 3 | `multiagent-provider-experiment/` | Protocolo *provider-neutral* v1.2 com Claude Code, Codex CLI e Antigravity | Análise quantitativa principal |

Os papéis de cada diretório também estão descritos em `multiagent-experiment/reference/experiment_cohorts.yaml`.

---

## Estrutura do repositório

```
financial-architecture-benchmark/
├── legacy-chatpt/                     Etapa 1 — desenvolvimento com ChatGPT
│   ├── monolith/                      código do monólito (Spring Boot + PostgreSQL)
│   ├── microservices/                 código dos microsserviços (gateway, Eureka, 3 serviços, e2e-tests)
│   └── experiment/
│       ├── prompts/                   prompts por arquitetura (históricos e reconstruídos)
│       ├── metrics/                   development.csv e development-errors.md (erros e correções manuais)
│       └── results/                   CSVs do Lizard, resultados dos testes e master-results.md
│
├── tcc-financeiro/                    Protótipo multiagente mediado manualmente (não usado na análise)
│   ├── multiagente/                   código monólito/microsserviços e saídas do Graphify
│   ├── infra/                         docker-compose e scripts dos agentes 1–4
│   └── metrics/                       logs dos agentes e relatórios PMD/SpotBugs
│
├── multiagent-experiment/             Etapa 2 — Claude + orquestrador
│   ├── acceptance-tests/              suíte black-box de 12 casos (imutável para o agente)
│   ├── baselines/                     esqueletos monolith/ e microservices/ derivados da etapa 1
│   ├── contracts/                     requisitos, API pública e contratos de arquitetura
│   ├── prompts/                       builder*.md (A1) e refactor*.md (A3)
│   ├── policies/                      limites de qualidade (Lizard) e segurança (Trivy)
│   ├── protocol/                      protocolos congelados, environment locks e adjudicações
│   ├── docker/                        imagens do Graphify e do analisador de qualidade
│   ├── scripts/                       orquestrador (run_experiment.py) e scripts auxiliares
│   └── runs/                          P000x = pilotos; R000x = execuções oficiais da etapa 2
│
├── multiagent-provider-experiment/    Etapa 3 — protocolo provider-neutral v1.2 (análise principal)
│   ├── acceptance-tests/              suíte black-box de 12 casos + contrato e hash
│   ├── baselines/                     esqueletos congelados + BASELINE_MANIFEST.json
│   ├── contracts/                     requirements.md, public_api_v1.md, architecture_*.md
│   ├── prompts/                       prompts de A1 e A3 (ver "Prompts utilizados")
│   ├── providers/                     adaptadores de Claude, Codex e Antigravity + sandbox (bwrap)
│   ├── policies/                      quality_policy.json e security_policy*.json
│   ├── docker/quality/                quality_analyzer.py (Lizard) e Dockerfile
│   ├── protocol/                      protocolo oficial, environment locks, adjudicações e evidências de isolamento
│   ├── scripts/                       run_experiment.py (orquestrador) e utilitários
│   └── runs/                          execuções RH/RC/RA (uma pasta por provedor e arquitetura)
│
├── scripts/                           audit_tcc_results*.py — conferem os números do TCC contra os artefatos
├── tcc-audit/, tcc-audit-v2/          relatórios gerados por esses scripts (v2: 64 PASS, 1 WARN, 0 FAIL)
├── docs/chat/                         conversa com o ChatGPT exportada em HTML (etapa 1)
└── *.zip, *.tar.gz                    pacotes intermediários usados durante o desenvolvimento do instrumento
                                       (histórico; não são necessários para reproduzir os resultados)
```

---

## Aplicação e requisitos

A aplicação expõe a mesma API REST nas duas arquiteturas (`contracts/public_api_v1.md`):

- `POST /api/users`
- `GET /api/quotes/{symbol}`
- `POST /api/trades/buy`
- `POST /api/trades/sell`
- `GET /api/users/{userId}/portfolio`
- `GET /api/users/{userId}/trades`

As regras estão em `contracts/requirements.md`:

- **Cotações:** fixas, para AAPL, MSFT, GOOGL, AMZN e NVDA.
- **Usuários:** saldo inicial de 10.000,00 e nome de usuário único.
- **Operações:**
  - quantidade sempre maior que zero;
  - compra exige saldo suficiente;
  - venda limitada à posição disponível;
  - usuário inexistente retorna HTTP 404.

Ficam fora do escopo:

- *frontend*;
- autenticação;
- cotações externas;
- novas funcionalidades.

### Arquiteturas

**Monólito** (`baselines/monolith/docker-compose.yml`)

- Serviços: `app`, que é a única aplicação Spring Boot, e `postgres`. Há também um `postgres-test` auxiliar.
- Porta pública: 8080.

**Microsserviços** (`baselines/microservices/docker-compose.yml`)

- **`api-gateway`** (Spring Cloud Gateway): porta pública 8080, roteia para os serviços.
- **`discovery-server`** (Eureka): porta 8761.
- **`user-service`**: usuários, saldo e posições, com banco próprio `user_db` (`user-postgres`).
- **`market-service`**: catálogo fixo de cotações, sem banco.
- **`trade-service`**: compra, venda e histórico, com banco próprio `trade_db` (`trade-postgres`). Chama `user-service` e `market-service` via OpenFeign e publica `trade.completed` em `financial.exchange` (RabbitMQ).
- **`rabbitmq`**: mensageria.

Não há banco compartilhado entre serviços.

### Baselines

Cada *baseline* foi derivada do código da etapa 1. O registro está em `BASELINE_MANIFEST.json`.

- **Mantido:** topologia Docker Compose, `pom.xml`, `application.yml` e classes principais (`*Application.java`).
- **Removido:**
  - controladores, serviços e repositórios;
  - DTOs e clientes internos;
  - mensageria e testes.

O agente implementa as regras de negócio dentro dessa topologia fixa.

---

## Como funciona o orquestrador (etapa 3)

O orquestrador está em `multiagent-provider-experiment/scripts/run_experiment.py`. A execução é **sequencial**, com repetição apenas dentro de A1 e de A3:

```
A1 Implementação ──► A2 Qualidade + A4 Segurança ──► A3 Refatoração ──► A2 + A4 (medição final)
 (até 3 iterações)        (uma vez)                (só se houver achados;   (não reinicia o ciclo)
                                                     até 2 tentativas)
```

1. **A1:** o agente recebe o prompt de implementação, junto com os contratos de arquitetura, API e requisitos. O orquestrador, que é o único com acesso ao Docker:
   1. compila e sobe a aplicação;
   2. roda os 12 testes em `http://localhost:8080`;
   3. se algo falhar, reenvia ao agente a evidência e o contexto do Graphify (`builder_feedback`).

   O limite é `a1_max_iterations = 3`.
2. **A2 + A4:**
   - o Lizard 1.24.0 mede LOC, NLOC, funções e complexidade ciclomática (`docker/quality/quality_analyzer.py`);
   - o Trivy 0.74.0 procura vulnerabilidades, *secrets*, *misconfigurations* e achados HIGH/CRITICAL;
   - o resultado fica em `runs/<execução>/analysis_before*`.
3. **A3:** é executada só quando há achados; sem achados, termina com `SKIPPED_NO_FINDINGS`.
   - Os achados são enviados ao agente como objetivo da refatoração.
   - Cada tentativa é seguida dos 12 testes, até `1 + a3_max_repair_attempts = 2` tentativas.
   - Termina na primeira tentativa aprovada em 12/12.
4. **Medição final:** A2 e A4 rodam outra vez, só para medir (`a3/analysis_after/`, `a3/before_after.json`).

Os limites estão em `protocol/official_protocol_provider_v1.json` (protocolo `official_finance_architecture_provider_experiment_v1_2`).

### Controles

**Arquitetura congelada.** Após cada iteração, o orquestrador compara o hash do `docker-compose.yml` e o conjunto de serviços com os da *baseline*. Se houver divergência, a execução termina com `ARCHITECTURE_VIOLATION`.

**Isolamento.** O agente roda em sandbox (`providers/bwrap_sandbox.py`) e só pode ler e escrever na própria área de trabalho. Docker, rede e ferramentas web são proibidos e auditados no trace. As provas de isolamento estão em `protocol/provider_isolation_probe_*`.

**Ambiente travado.** `protocol/environment_lock_provider_v1_2.json` registra:
- versões e imagens das ferramentas;
- hashes dos prompts, contratos e *baselines*.

Todas as execuções elegíveis têm o mesmo hash de protocolo.

**Adjudicações.** `protocol/adjudications/*.json` documenta por que uma execução foi excluída.

### Prompts utilizados

| Fase | Monólito | Microsserviços |
|---|---|---|
| A1 | `prompts/builder.md` | `prompts/builder_microservices.md` |
| A3 | `prompts/refactor.md` | `prompts/refactor_microservices.md` |

Os arquivos `*_claude_v3_reference.md` pertencem a execuções de referência anteriores, só com Claude, e **não** foram usados na análise principal. Isso pode ser conferido pelos hashes registrados no *environment lock* v1.2.

---

## Execuções elegíveis da análise principal

| Execução | Provedor / modelo | Arquitetura | A1 | A3 |
|---|---|---|---|---|
| `runs/RH0003_claude_monolith` | Claude Code 2.1.286 / claude-sonnet-5-5 | Monólito | 12/12 (1 iteração) | sem achados |
| `runs/RH0003_claude_microservices` | Claude Code 2.1.286 / claude-sonnet-5-5 | Microsserviços | 12/12 (1 iteração) | 1 achado (CC 12 em `TradeController.execute`); 2 tentativas; CC máx. 7 |
| `runs/RC0003_codex_monolith` | Codex CLI 0.160.0 / gpt-6-sol | Monólito | 12/12 (1 iteração) | sem achados |
| `runs/RC0003_codex_microservices` | Codex CLI 0.160.0 / gpt-6-sol | Microsserviços | 12/12 (1 iteração) | sem achados |

O prefixo indica o provedor: `RH` = Claude, `RC` = Codex, `RA` = Antigravity.

**Execuções preservadas, mas excluídas:**

| Execução | Motivo da exclusão |
|---|---|
| `RA0003_*` (Antigravity) | No monólito, violou a política ao chamar `docker --version`. Nos microsserviços, parou por `RESOURCE_EXHAUSTED` (falta de cota). |
| `RH0001_*` | Protocolo v1. A auditoria acusou um falso positivo com a palavra "docker" em `docker-compose.yml`. |
| `RH0002_*` | Protocolo v1.1, substituído pelo v1.2 antes das execuções comparáveis. |

### O que há em cada pasta de execução

```
runs/<execução>/
├── run_config.json            provedor, modelo, hashes de protocolo e políticas
├── a1_iteration_NN/           trace do agente, uso, runtime e resultado dos 12 testes
├── a1_summary.json            iterações, tempos e chamadas de ferramenta
├── analysis_before/           quality_before.json (A2)
├── analysis_before_v2/        findings.json, security_before.json, A2_A4_REPORT.md (A2 + A4)
├── a3/                        a3_summary.json; se houve A3: attempt_NN/, analysis_after/, before_after.json
├── workspace/                 código final gerado pelo agente
├── FINAL_SUMMARY.json
└── FINAL_REPORT.md
```

---

## Como conferir os números do TCC

```bash
python3 scripts/audit_tcc_results_v2.py --repo-root . --out-dir tcc-audit-v2
```

O script compara os valores das tabelas do TCC com os artefatos de cada execução. O relatório gerado está em `tcc-audit-v2/audit_report.md`.

## Como reexecutar a etapa 3

**Requisitos:**
- Docker Engine 29.4.3 e Docker Compose v5.1.3;
- Python 3;
- `bwrap` (bubblewrap);
- as CLIs dos provedores nas versões registradas no protocolo, autenticadas.

```bash
# preparar e validar o ambiente sem chamar nenhum provedor
python3 multiagent-provider-experiment/scripts/run_experiment.py \
  --architecture both --provider claude --seq 4 --prepare-only

# executar
python3 multiagent-provider-experiment/scripts/run_experiment.py \
  --architecture both --provider claude --seq 4
```

Use `--provider codex` ou `--provider antigravity` para os outros provedores. A execução recusa iniciar se o *environment lock* não corresponder ao ambiente local.

---

## Como citar

Nino Rodriguez, J.E. 2026. Financial architecture benchmark. GitHub. Disponível em: <https://github.com/jeninor/financial-architecture-benchmark>.
