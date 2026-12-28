<!-- README.md | Vitalia Kit v0.0.1 | 28-12-2026 07:30(GMT-04:00) -->
**README.md | Vitalia Kit v0.0.1 | 28-12-2026 07:30(GMT-04:00)**

# 🧠 Painel de Contexto — test_lumi

![Status](https://img.shields.io/badge/Status-Ativo-green?style=flat-square)
![Semáforo](https://img.shields.io/badge/Sem%C3%A1foro-Sincronizado-green?style=flat-square)
![Modo](https://img.shields.io/badge/Modo-dual--repo-blue?style=flat-square)
![Sync](https://img.shields.io/badge/Sync-28--12--2026%2007%3A30%3A39%28GMT--04%3A00%29-informational?style=flat-square)
![Grounding](https://img.shields.io/badge/Grounding-OK-green?style=flat-square)

> **Vitalia Kit v0.0.1 — Ledger de Memória Persistente e Orquestração Multi-Máquina.**  
> Este repositório armazena o histórico distribuído, decisões arquiteturais, aprendizados consolidados e projeções de grounding das sessões de trabalho do Vitalia Kit.

---

## 📡 Topologia de Shards & Sincronização

<div align="center">

```mermaid
flowchart TD
    HUB["test_lumi (Session Ledger)"]
    SHARD_1["servido — Conclusao do ciclo SDD specs/002-resilience-and-p1"]
    HUB --> SHARD_1
```

</div>

---

## 🖥️ Máquinas e Status Atual

<table>
  <thead>
    <tr>
      <th align="left">Máquina / ID</th>
      <th align="left">Tarefa Atual</th>
      <th align="center">Ambiente</th>
      <th align="center">Status</th>
      <th align="left">Último Sync</th>
      <th align="left">Próximo Passo (P0)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>servido</code> (72a556ad)</td><td>Conclusao do ciclo SDD specs/002-resilience-and-p11-compliance (Zero Defaults P11, HTTP 303 Same-Origin, portao 0-tokens, acesso LAN multi-maquina, Fast-Boot Modal vLLM 0.35.0), bugfix TDD IndexError/TimeoutError no Modal e higienizacao do .gitignore</td><td align="center"><code>sdd_002_and_release</code></td><td align="center">completed</td><td>28-12-2026 07:30:39(GMT-04:00)</td><td>Executar modal deploy infra/modal/lumi_vllm_app.py e backend/.venv/bin/python infra/modal/smoke_check_modal.py para validar ao vivo o endpoint BF16 com Fast-Boot e testar o frontend a partir de outra maquina na LAN</td></tr>
  </tbody>
</table>

---

## 🎯 Sessão Ativa em Destaque

- **Máquina:** `servido` (`72a556ad`)
- **Shard ID:** `72a556ad_28122026073039_634468`
- **Tarefa:** Conclusao do ciclo SDD specs/002-resilience-and-p11-compliance (Zero Defaults P11, HTTP 303 Same-Origin, portao 0-tokens, acesso LAN multi-maquina, Fast-Boot Modal vLLM 0.35.0), bugfix TDD IndexError/TimeoutError no Modal e higienizacao do .gitignore
- **Status:** `completed` | **Último Sync:** `28-12-2026 07:30:39(GMT-04:00)`
- **Próximo Passo (P0):** Executar modal deploy infra/modal/lumi_vllm_app.py e backend/.venv/bin/python infra/modal/smoke_check_modal.py para validar ao vivo o endpoint BF16 com Fast-Boot e testar o frontend a partir de outra maquina na LAN

---

## 📚 Histórico, Decisões, Aprendizados & Guard Rails

<details>
<summary><strong>🔍 Clique para expandir o Histórico Completo de Sessões</strong></summary>

<br/>

- **`28-12-2026 07:30:39(GMT-04:00)`** — `servido` (`72a556ad_28122026073039_634468`): Conclusao do ciclo SDD specs/002-resilience-and-p11-compliance (Zero Defaults P11, HTTP 303 Same-Origin, portao 0-tokens, acesso LAN multi-maquina, Fast-Boot Modal vLLM 0.35.0), bugfix TDD IndexError/TimeoutError no Modal e higienizacao do .gitignore *(Próximo: Executar modal deploy infra/modal/lumi_vllm_app.py e backend/.venv/bin/python infra/modal/smoke_check_modal.py para validar ao vivo o endpoint BF16 com Fast-Boot e testar o frontend a partir de outra maquina na LAN)*
</details>

<details>
<summary><strong>⚖️ Clique para expandir as Decisões Arquiteturais Consolidadas</strong></summary>

<br/>

| Máquina (ID) | Decisão Arquitetural | Impacto / Racional |
| :--- | :--- | :--- |
| `72a556ad` | Adotar Zero Defaults Absoluto (P11) com fonte unica .env na raiz alimentando FastAPI, Next.js (next.config.ts), Docker Compose (${VAR:?...}) e Modal (modal.Image.env). | Elimina 14 pontos de hardcoding e garante deteccao fail-fast imediata de variaveis ausentes ou divergencia dimensional EMBEDDING_DIM != vector(N). |
| `72a556ad` | Ignorar todo o conteudo de .vitalia/* no repositorio de codigo principal e manter specs/ versionada no GitHub. | A memoria/governanca de .vitalia/ possui repositorio remoto proprio (test-lumi-cntxt.git), enquanto specs/ documenta o historico SDD do produto. |
</details>

<details>
<summary><strong>💡 Clique para expandir os Aprendizados Consolidados</strong></summary>

<br/>

| Máquina (ID) | Categoria | Aprendizado | Racional |
| :--- | :---: | :--- | :--- |
| `72a556ad` | `PROJETO` | No Modal, o codigo do script e montado em /root/<arquivo>.py no container remoto e reimportado integralmente no startup do worker; chamadas de leitura de .env no escopo de modulo devem usar load_dotenv=bool(modal.is_local()) e nunca assumir profundidade fixa Path(__file__).parents[2]. | Evita IndexError: 2 em crash-loop na hidratacao do container quando as variaveis ja foram injetadas na imagem via modal.Image.env(). |
| `72a556ad` | `PROJETO` | Web Functions do Modal emitem HTTP 303 See Other (POST -> GET) na janela de 150s e devem ser seguidas com restricao estrita Same-Origin usando headers Modal-Key e Modal-Secret (alem de Authorization: Bearer), com deadline total wall-clock. | Preserva credenciais em redirects sem risco de vazamento cross-origin (P06/P12) e evita respostas silenciosas de 0 tokens durante cold start. |
| `72a556ad` | `PROJETO` | Sob Next.js 15 + FastAPI acessados via LAN em WSL2, combinar allowedDevOrigins derivado de FRONTEND_ORIGINS, bind 0.0.0.0 e resolucao de host via window.location.hostname:NEXT_PUBLIC_API_PORT evita hardcode de localhost e curinga CORS '*'. | Permite testes simultaneos locais e remotos na rede local mantendo conformidade estrita com P11 e P13. |
</details>

<details>
<summary><strong>🛡️ Clique para expandir os Guard Rails de Grounding e Domínios</strong></summary>

<br/>

| Projeção | Status | Domínios Projetados | Pendentes de Curadoria HITL |
| :--- | :---: | :--- | :---: |
| [GROUNDING_DOMAINS.md](./GROUNDING_DOMAINS.md) | Ativo | `security_practices`, `software_architecture`, `design_patterns`, `general_web`, `clinical_safety`, `regulations_compliance`, `python_packages`, `provedores_de_ia`, `web_frameworks`, `javascript_ecosystem`, `devops_ci`, `cloud_services` (+4) | `0` pendentes |

</details>

<details>
<summary><strong>🗄️ Clique para expandir o Resumo Numérico da Camada 3 (`data_storage`)</strong></summary>

<br/>

| Categoria | Itens Registrados |
| :--- | :---: |
| `context` | 41 |
| `handoffs` | 14 |
| `diagnostics` | 1 |
| `research` | 3 |
| `backups` | 0 |
| `telemetry` | 1 |
| `grounding_decisions` | 0 |
</details>

---

<sub>Painel gerado automaticamente pelo motor de contexto do Vitalia Kit (<code>vitalia_context_engine.py --action consolidate</code>).</sub>

