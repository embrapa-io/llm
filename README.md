# LLM Stack — GPU Servers da Sede (hp-gpu01 / hp-gpu02)

> **Ramo `qwen4-sglang` (04/12/2026, em teste no hp-gpu02).** Troca o modelo
> para **Qwen4-35B-A3B-FP8** (1M nativo, KV FP8, MTP, tabela de N-gramas na RAM)
> e o engine padrão para o **SGLang**; o vLLM fica no profile `vllm` como
> reserva. Nome servido: `qwen4-35b-a3b`. Teste lado a lado com a `main`:
>
> ```sh
> git clone -b qwen4-sglang https://github.com/embrapa-io/llm /data/llm-qwen4
> cd /data/llm-qwen4 && cp /data/llm/.env .env   # depois ajustar o bloco do engine pelo .env.example
> ./download-model.sh                              # ~60 GB em /data/models/qwen4-35b-a3b-fp8
> (cd /data/llm && docker compose down)            # libera GPUs e portas 80/11434/11435
> docker compose up -d                             # nunca ./update.sh aqui: o prune apaga as imagens da main
> ```
>
> Voltar: `docker compose down` aqui e `docker compose up -d` em `/data/llm`.
> O restante deste README descreve a `main` (Qwen3.8-27B no vLLM).

Stack de inferência LLM dos dois GPU servers "gêmeos" do Data Center da Sede,
derivada de [embrapa-io/ollama](https://github.com/embrapa-io/ollama) (GPU
Server da GTI). Os **L40S (Ada, sm_89)** rodam **FP8 nativo + multimodal +
contexto longo** sem os workarounds de kernel do Turing. Engine padrão:
**vLLM** (TP=2). O SGLang fica sob profile: em 10/07/2026 o boot travava no
primeiro coletivo do TP=2 (GPUs em sockets distintos, topologia `SYS` sem
P2P) — retestar com `NCCL_P2P_DISABLE=1` antes de descartar.

| | |
|---|---|
| **hp-gpu01** | `hp-gpu01.nuvem.ti.embrapa.br` (192.168.180.143) — produção |
| **hp-gpu02** | `hp-gpu02.nuvem.ti.embrapa.br` (192.168.180.144) — desenvolvimento |

Os dois servidores recebem **a mesma configuração** (este repositório). A
distinção produção/desenvolvimento é só de uso e clientela.

## Hardware (idêntico nos dois)

- **Servidor:** HPE ProLiant Compute DL380 Gen12 (bare metal)
- **GPUs:** 2× NVIDIA **L40S 48 GB** (Ada Lovelace, sm_89) — 96 GB de VRAM
  por servidor, **FP8 nativo** (E4M3/E5M2); sem FP4 (exclusivo de Blackwell)
- **CPU:** 2× Intel **Xeon 6730P** (Granite Rapids) — 64 cores/128 threads,
  **AMX** (tiles INT8/BF16 — embeddings em CPU muito rápidos)
- **RAM:** 256 GB DDR5 (4× 64 GB)
- **Disco:** NVMe 447 GB (HPE NS204i-u, RAID1 de boot) — LVM expandido para
  o volume inteiro; controladora MegaRAID SAS39xx presente **sem discos**
- **SO:** Ubuntu 26.04 LTS · driver NVIDIA **R595** (`595-server-open`)

## Arquitetura

```
hp-gpu0X (256 GB RAM, 2× Xeon 6730P)
├── GPU 0 (L40S 48 GB) ──┐
│                         ├── vLLM TP=2: Qwen3.8-27B-FP8
├── GPU 1 (L40S 48 GB) ──┘   multimodal (texto+imagem+vídeo), 262K nativo
│                             (pesos ~15,5 GiB/GPU; KV a aferir no 1º boot;
│                              512K/1M via YaRN a validar)
│
└── CPU (AMX) ──── Ollama: embeddings (bge-m3, qwen3-embedding, ...)

nginx (porta 11434 — URL única para os clientes):
  /v1/*  → vLLM :8000 (OpenAI-compatible: chat, visão, tools)
  /api/* → Ollama :11434 (API nativa: embeddings)
porta 11435 → engine direto (diagnóstico)
```

⚠️ **Topologia crítica**: cada L40S pende de um socket (domínios PCI
`0000`/`0001`, NUMA 0/1, interligação `SYS`, sem NVLink/P2P). Todo engine
com TP=2 precisa de `NCCL_P2P_DISABLE=1` e all-reduce custom desabilitado —
sem isso o primeiro coletivo trava com GPU a 100% até o watchdog matar o
processo (diagnóstico de 10/07/2026, idêntico em SGLang e vLLM).

## Modelo servido nas GPUs

**[Qwen/Qwen3.8-27B-FP8](https://huggingface.co/Qwen/Qwen3.8-27B-FP8)**
(agosto/2026, Apache 2.0, ~31 GiB):

- **Denso 27B, 64 camadas** — único open-weights "local" da família Qwen3.8
  (o irmão é o 2.4T-A95B); no SWE-bench Pro (61,7) passa o Opus 4.6 Max
- **VLM nativo**: texto + imagem + **vídeo** no mesmo modelo (OSWorld 84,3)
- **Atenção híbrida GDN** (48× Gated DeltaNet + 16× full attention) — KV
  cache leve, o que torna 512K–1M de contexto viável em 96 GB
- **MTP embutida** (multi-token prediction) — decodificação especulativa sem
  draft externo (aceitação ~0,77 em FP8; ativada no compose)
- **FP8 fine-grained oficial da Qwen** — nativo em Ada, qualidade ~idêntica
  ao BF16 com metade da VRAM
- Contexto **262K nativo**; 512K/1M via YaRN (configurado no `.env`)
- Thinking **ligado por default** — desligar por request
  (`chat_template_kwargs.enable_thinking`) ou calibrar com
  `reasoning_effort`; tool calling (`qwen3_coder`)

Racional da troca (agosto/2026, análise completa na nota "Análise — Upgrade
para Qwen3.8" do Obsidian): salto grande de qualidade sobre o
Qwen3.6-35B-A3B anterior (+8 a +29 pontos nos benchmarks agênticos vs o
3.6-27B, irmão de qualidade do 35B-A3B), ao custo de decode mais pesado
(27B densos vs 3B ativos — o MTP recupera ~2×). Modelo anterior:
`Qwen/Qwen3.6-35B-A3B-FP8` (rollback = reverter `.env` + `download-model.sh`).

## Setup de um servidor do zero

```bash
# 1. Provisionar (driver NVIDIA, Docker CE oficial, NVIDIA Container Toolkit)
sudo bash setup/provision.sh
sudo reboot

# 2. Clonar a stack
sudo mkdir -p /data && sudo chown embrapa:embrapa /data
git clone https://github.com/embrapa-io/llm.git /data/llm
cd /data/llm
cp .env.example .env    # revisar valores

# 3. Rede externa do compose (compartilhável com outras stacks do host)
docker network create llm

# 4. Baixar o modelo (~31 GiB)
./download-model.sh

# 5. Subir
docker compose up -d --build
docker compose logs -f vllm     # boot ~100 s (medido em 10/07/2026)
```

No boot do vLLM, anotar `GPU KV cache size` (tokens) e `Maximum concurrency`
— referência do modelo anterior (Qwen3.6-35B-A3B, 10/07/2026): 2.168.929
tokens e 8,27× com requests de 262K. Re-anotar no 1º boot do Qwen3.8 (pesos
menores → KV maior) e conferir a aceitação do MTP nas métricas
`vllm:spec_decode_num_{accepted,draft}_tokens_total`.

## Endpoints

| Uso | URL |
|---|---|
| Chat/visão/tools (OpenAI-compatible) | `http://hp-gpu0X.nuvem.ti.embrapa.br/v1` |
| Embeddings (API nativa Ollama) | `http://hp-gpu0X.nuvem.ti.embrapa.br/api/embed` |
| Embeddings (formato OpenAI, servido pelo Ollama) | `http://hp-gpu0X.nuvem.ti.embrapa.br/v1/embeddings` |
| Engine direto (diagnóstico) | `http://hp-gpu0X.nuvem.ti.embrapa.br:11435/v1` |

A porta 80 é o padrão (URL sem porta, HTTP puro — intranet do DC, sem TLS
por decisão da ata GTI de 03/07/2026; terminação TLS futura fica no Kong).
A 11434 segue mapeada por compatibilidade com o padrão do server da GTI.

- Clientes OpenAI usam key dummy (ex.: `sk-local`).
- Thinking: **ligado por default no Qwen3.8** — desligar por request com
  `"chat_template_kwargs": {"enable_thinking": false}` ou calibrar a
  profundidade com `reasoning_effort`; no vLLM o raciocínio volta no campo
  `reasoning` (no SGLang seria `reasoning_content`) — mesmo comportamento do
  server da GTI.
- Endpoints de administração do Ollama (`/api/pull`, `/api/delete`, ...) são
  bloqueados no nginx (403) — usar `docker compose exec ollama ollama pull ...`.

## Modelos Ollama (CPU — embeddings)

Curadoria mínima (mesma do server GTI):

```bash
docker compose exec ollama ollama pull bge-m3              # principal (RAG pt-BR)
docker compose exec ollama ollama pull qwen3-embedding:0.6b
docker compose exec ollama ollama pull embeddinggemma:300m
docker compose exec ollama ollama pull granite-embedding:278m
docker compose exec ollama ollama pull nomic-embed-text    # mantido a pedido de um colega
# EmbeddingGemma 2 (05/12/2026; exige Ollama ≥ 0.40): 768 dimensões (MRL até 128), 8K de contexto
docker compose exec ollama ollama pull embeddinggemma-2:270m   # só texto
docker compose exec ollama ollama pull embeddinggemma-2:440m   # texto e imagem
docker compose exec ollama ollama pull embeddinggemma-2:740m   # texto e imagem (latest)
```

Nada é removido ao entrar modelo novo: algum processo automático pode depender do antigo.

**Embeddings também no formato OpenAI (`/v1/embeddings`).** Desde 05/12/2026 o nginx manda essa
rota exata ao Ollama (o resto do `/v1/*` segue no motor de chat). Antes ela caía no vLLM/SGLang e
falhava com qualquer modelo do Ollama, o que fazia parecer que o `qwen3-embedding` «não funcionava»
em clientes OpenAI (LangChain `OpenAIEmbeddings`, credencial OpenAI do n8n, SDK).

## Relógio (NTP)

O Ubuntu 26.04 vem com o chrony apontado para os servidores NTS da Canonical, bloqueados na
nuvem da Sede: o relógio deriva sem aviso (110 s e 189 s em 05/12/2026). Usar o NTP interno:

```bash
echo "server 192.168.183.254 iburst" | sudo tee /etc/chrony/sources.d/sede.sources
sudo mv /etc/chrony/sources.d/ubuntu-ntp-pools.sources{,.disabled}
sudo systemctl restart chrony && chronyc tracking   # Reference ID = fw-int.nuvem.ti.embrapa.br
```

## Operação

```bash
./update.sh                      # git pull + rebuild + prune (rotina de update)
./monitor.sh                     # nvidia-smi em loop (via container)
sudo bash setup/dcgm.sh          # monitoramento das GPUs (DCGM exporter + Alloy)
./tunnel.sh hp-gpu01             # da estação: 11434/11435 locais → servidor
docker compose logs -f sglang    # logs do engine
```

### Teste do SGLang (profile)

O serviço `sglang` fica sob profile (mesma porta do vLLM — não rodam juntos).
Antes de testar, garantir `NCCL_P2P_DISABLE=1` (já default no compose) e
trocar o upstream do nginx para `sglang:30000`:

```bash
docker compose stop vllm
docker compose --profile sglang up -d sglang
```

No vLLM o YaRN para >262K é configurado via `--hf-overrides` (usar
`VLLM_EXTRA_ARGS`); no SGLang, via `--json-model-override-args` +
`SGLANG_ALLOW_OVERWRITE_LONGER_CONTEXT_LEN=1` (ver `.env.example`).

## Validação de contexto longo

Antes de fixar 512K/1M em produção, rodar needle-in-haystack (chave secreta no
meio de um prompt de ≥100K tokens) e conferir recuperação — receita completa na
nota do Obsidian dos GPU Servers da Sede. Com `--kv-cache-dtype fp8_e4m3`
(Ada) a capacidade de KV dobra; validar qualidade antes de adotar.
