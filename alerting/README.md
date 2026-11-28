# Alerting como código

Regras, mute timings, templates e inibição do Grafana Alerting (Grafana 13.3.0). O Git é a fonte da verdade para essas peças. **Roteamento e destinatários ficam na UI**: as regras só publicam labels, e a notification policy padrão (editada na UI) decide quem recebe.

| Pasta | Conteúdo | Como chega ao Grafana | Editável na UI |
|---|---|---|---|
| `rules/` | Grupos e regras de alerta, um arquivo por área | Provisionamento por arquivo | Não |
| `notifications/` | Mute timings e templates | Provisionamento por arquivo | Não (mas usáveis na UI) |
| `inhibition/` | Regras de inibição (`InhibitionRule`) | App Platform API | Não existe UI |
| — | Notification policies e contact points | UI | Sim |

Contratos em `contracts/alerts/`:

- `labels.yml`: labels obrigatórios (`alert_code`, `severity`, `area`, `scope`), chaves de dependência (`dep_hypervisor`, `dep_vm`), chave canônica e receitas de consulta.
- `codes.yml`: catálogo de códigos (código → UID, título, severidade, scope, runbook).
- `notifications.yml`: o que vem do repositório e o que fica na UI, e os labels disponíveis para roteamento.
- `docs.yml`: padrão da documentação de cada alerta (`docs/alerts/`).

## Cobertura

As regras ficam na pasta INFRA do Grafana, um grupo por arquivo; a fila do TiFlux (`atendimento.yaml`) fica na pasta ATENDIMENTO. O catálogo completo está em `contracts/alerts/codes.yml`.

| Arquivo | Grupo | Cobre |
|---|---|---|
| `hypervisor.yaml` | `hypervisor-1m`, `storage-1m`, `hypervisor-extra-1m` | Hosts Hyper-V (métricas, heartbeat, disco, F: de backup, memória, CPU, serviços vmms/vmcompute, horário e desligamento inesperado pelo Event Log), estado das VMs, VM travada, checkpoint antigo, latência de disco virtual, inventário, VMs sem agente |
| `windows.yaml` | `windows-1m` | Servidores Windows convidados: sem métricas, serviços do AD, de aplicação e em curadoria, reinício, horário (Event Log), disco, memória, commit, CPU |
| `linux.yaml` | `linux-1m` | Servidores Linux: sem métricas, systemd, reinício, OOM killer (journal), filesystem (uso, previsão de 24 h, somente leitura, inodes), memória, swap, CPU, relógio |
| `containers.yaml` | `containers-1m` | Containers Docker: sumiu, unhealthy, loop de reinício, OOM, coleta parada |
| `servicos.yaml` | `servicos-1m` | Uptime Kuma: serviços por criticidade, externos (15 min de tolerância), certificados (sem Tiflux e Sispcard, de terceiros), Kuma sem métricas |
| `monitoramento.yaml` | `monitoramento-5m` | Prometheus: configuração inválida, falha de compactação |
| `sqlanywhere.yaml` | `sqlanywhere-1m` | SQL Anywhere: banco inacessível, reinício, cache sem página livre, memória de consulta negada, coleta parada, fila de requisições, thread deadlock |
| `mysql.yaml` | `mysql-1m` | MySQL: inacessível, reinício, conexões perto do limite, coleta parada, consultas esperando lock de tabela |
| `backups.yaml` | `backups-1m` | Backups (`integrations/backup`, qualquer produtor): atrasado e muito atrasado, falha, degradado, tamanho caiu, estado não lido, backup que sumiu, leitor com erro, backup esperado não reportado, lentidão |
| `atendimento.yaml` | `atendimento-1m` | Fila de chat do TiFlux (`integrations/tiflux`, tiflux-exporter), por departamento: caixa de entrada, triagem, cliente aguardando resposta (não lida e lida), sem movimentação; coletor sem métricas, falhando e leitura de mensagens atrasada |

**Decisões que estão nas consultas** (mude aqui quando mudar a operação):

- **Classificação de hosts, VMs, servidores e containers:** no `catalogo.yml` (ver [Catálogo](#catálogo-de-monitoramento)), nunca nas regras.
- **Limites da fila do TiFlux (TFX-401 a 405):** no `catalogo.yml`, seção `atendimento` (minutos, padrão e por departamento). Cada alerta compara o pior chat do departamento com o limite dele. Horário de atendimento no mute timing `fora-expediente-atendimento` (seg-sex, 08:00-18:00, America/Cuiaba): fora dele os alertas ficam ativos no Grafana e só notificam quando o expediente começa.
- **Volume F: do srv-host01 (backups):** fora de HYP-201/202; tem limite próprio em GiB livres (HYP-203 < 200, HYP-204 < 100).
- **Serviços Windows:** WIN-110 (AD, critical), WIN-111 (aplicação, warning) e WIN-112 (em curadoria, info) têm listas fixas por servidor. Serviço automático parado fora dessas listas não alerta.
- **Estações Windows (sem alertas):** máquinas descartáveis publicam em `integrations/windows-desktop` e `windows-desktop-eventlog` (perfil estação do Alloy). Nenhuma regra usa esses jobs, e como toda consulta fixa o job, elas nunca entram nos alertas de servidor. Não crie regras para eles. Ao converter um servidor em estação, marque-o como `ignorar` em `servidores:` no catálogo até passarem os 7 dias do WIN-102.
- **Excluídos de propósito:** unidades `fwupd*` (LIN-110), o container `grafana-alerting-temp` do deploy (CTR) e a memória total dos hosts Hyper-V (em host, use HYP-205).
- **Deixados de fora de propósito:** erros do armazenamento virtual do Hyper-V (o contador sobe em todos os discos, é ruído de base) e saúde do Loki (se ele cair, as regras de log entram em erro e o Grafana gera `DatasourceError` com os labels da regra).
- **Backups são genéricos:** nenhuma regra cita servidor, sistema ou horário; as regras comparam série a série (`instance`, `service`, `backup_id`) com o que cada backup publica. Com prazo do próximo sucesso (`backup_success_due_timestamp_seconds`): atrasado (BKP-102) depois do prazo + 30 min + 1,5 × duração da última tentativa, muito atrasado (BKP-101) depois disso + um intervalo. Sem prazo, pelo intervalo (`backup_expected_interval_seconds`): acima de intervalo × 1,1 + 30 min e de 2 × intervalo. Sem nenhum dos dois, não há alerta de atraso. Backup novo não exige mudança aqui.
- **Backups de log no BKP-120:** séries com `kind="log"` no `backup_info` (log de transações acumulado desde o último completo) ficam fora do BKP-120: o tamanho delas cai a cada completo e cresce ao longo do dia por natureza. Atraso, falha e coleta continuam valendo para elas.
- **Criticidade dos backups:** `criticality=baixa` no `backup_info` desce um nível a severidade de BKP-101, 102, 110, 111 e 120 (template sobre o label, como a severidade dos containers). Ausente ou `alta`, vale a severidade padrão.
- **"Sem métricas" e "container sumiu"** comparam com o que existia nos últimos 7 dias e 24 horas: servidor ou container desativado de propósito para de alertar depois desse prazo (ou silencie antes).

## Padrão das regras

- **Título:** `[HYP-101] Host Hyper-V sem métricas`. O código é permanente; o UID da regra também nunca muda.
- **Labels:**

  ```yaml
  labels:
    alert_code: HYP-111
    alvo: '{{ with $$labels.vm }}{{ . }}{{ end }}{{ with $$labels.instance }} ({{ . }}){{ end }}'   # SRV-WEB (srv-host01)
    severity: critical        # critical | warning | info
    area: hypervisor          # domínio do alvo (define o prefixo do código)
    scope: vm                 # hypervisor | vm | guest | service | external | collection
    dep_hypervisor: '{{ with $$labels.instance }}{{ . | toLower | reReplaceAll "[^a-z0-9_]" "_" }}{{ end }}'
    dep_vm: '{{ with $$labels.vm }}{{ . | toLower | reReplaceAll "[^a-z0-9_]" "_" }}{{ end }}'
  ```

- **`alvo`:** o que está com problema, em texto curto (`srv-apps · shlink`, `srv-contabil-ass · C:`, `Outline`). Aparece na tabela de alertas do Visão geral e na linha do tempo. Padrões em `contracts/alerts/labels.yml`; partes ausentes somem (`with`), nunca dão erro.
- **Annotations:** `summary`, `description` e `runbook_url` (link do documento do alerta, igual ao `runbook` do catálogo). O painel vinculado vem de `__dashboardUid__` e `__panelId__` (texto).
- **Destino:** nunca `notification_settings` (envio direto a um contact point). O destino sai da policy.
- **Faixas de código:** 1xx disponibilidade, 2xx capacidade, 3xx saúde da coleta, 4xx desempenho.

### Armadilhas do provisionamento (verificadas no 13.3.0)

| Situação | Efeito | Regra |
|---|---|---|
| `$labels` num **label** | O provisionamento interpola variáveis de ambiente: vira `{{ .x }}` e quebra | Em labels escrever `$$labels`. Em annotations e consultas, `$labels` (não são interpoladas) |
| Template de label com label ausente (`DatasourceNoData`) | Erro de template | Envolver em `{{ with $$labels.x }}...{{ end }}` |
| Campos `dashboardUid`/`panelId` na regra | Ignorados sem aviso | Usar as annotations `__dashboardUid__`/`__panelId__` |
| Subpastas em `provisioning/alerting/` | Ignoradas (só aviso no log) | O deploy achata os arquivos |
| Arquivo inválido ou ilegível na pasta de provisionamento | **O Grafana não sobe** | O deploy ensaia antes e restaura sozinho se a produção não subir |
| Reload pela API (`/api/admin/provisioning/alerting/reload`) | Exige admin do servidor; token de service account recebe 403 | O deploy reinicia o container |
| Inibição: label ausente e vazio são iguais no `equal` | Um `DatasourceNoData` (chave vazia) inibiria todo alvo sem chave | Exigir `dep_* =~ .+` nos dois lados (o validador cobra) |

## Dependências e inibição

**Regra de ouro:** só existe dependência quando o alvo depende 100% do outro. Host → VM → serviço que roda inteiro naquela VM. Serviço em mais de uma VM (balanceado, failover) e serviço de terceiros não recebem chave.

A chave canônica é a mesma em métricas, alertas e tags do Uptime Kuma: minúsculas e todo caractere fora de `[a-z0-9_]` vira `_` (`SRV-WEB` → `srv_web`). O Kuma remove `-` dos valores de tag, e a inibição compara por igualdade exata. O inventário publica `vm_key` com essa chave.

| Regra (`inhibition/hypervisor.yaml`) | Origem | Inibe | `equal` |
|---|---|---|---|
| `hyp-host-indisponivel` | `HYP-101`, `HYP-102` (host sem métricas / sem heartbeat) | `scope` vm, guest, service, collection | `dep_hypervisor` |
| `hyp-vm-indisponivel` | `HYP-110`–`HYP-113` (VM fora ou em estado crítico) | `scope` guest, service | `dep_vm` |

Com o host fora, as métricas das VMs somem e os alertas de VM não disparam. Por isso quem tem `dep_vm` tem também `dep_hypervisor`, e o alerta do host inibe toda a cadeia. `scope: external` nunca é inibido.

| Uptime Kuma | Tag | Scope |
|---|---|---|
| Push `heartbeat-<host>` do hipervisor | nenhuma (a chave sai do nome) | `hypervisor`, é origem |
| Push `heartbeat-<host>` de VM (opcional) | nenhuma (o nome casa com `guest_host` do inventário) | `guest` |
| Serviço que roda inteiro numa VM | `vm:<chave>` (ex. `vm:srv_web`); o hipervisor vem do inventário | `service` |
| Serviço em mais de uma VM | nenhuma | `service`, sem chave |
| `grupo=externo` | nenhuma | `external` |

Tag nova no Kuma exige reiniciar o container dele. As consultas prontas estão em `contracts/alerts/labels.yml` (`recipes`).

Alertas inibidos continuam visíveis no Grafana (estado `suppressed`); só a notificação deixa de sair. A API é `v1beta1` e pode mudar.

## Notificações (na UI)

Monte a policy padrão pelos labels (`contracts/alerts/notifications.yml`, `routing_labels`). Recomendado:

- Rota `severity = info` com um mute timing de dia inteiro (hoje o `mute-info`, criado na UI): o alerta aparece no Grafana e nunca notifica.
- Agrupamento por `area` e `dep_hypervisor`: a queda de um host vira uma notificação só.
- Template `infra` (vem do repositório): no contact point, assunto `{{ template "infra.subject" . }}` e mensagem `{{ template "infra.message" . }}`.
- Rota `area = atendimento` com o mute timing `fora-expediente-atendimento` (vem do repositório): a fila do TiFlux só notifica no expediente. Coloque o contact point da equipe de atendimento nessa rota.
- Manutenção pontual: silence na UI.

## Catálogo de monitoramento

`catalogo.yml`, na raiz do repositório, é a única lista que classifica o que é monitorado. As regras não têm nomes fixos: usam marcadores que o build expande a partir do catálogo.

| Seção | Chave | Classes | Efeito |
|---|---|---|---|
| `hosts` | instance do host Hyper-V | `critica`, `importante`, `informativa`, `ignorar` | Classe padrão das VMs do host que não estão em `vms`. A lista de hosts também alimenta HYP-101/102/130/131/140/201-206 e as exclusões dos hosts nas regras Windows |
| `vms` | nome da VM no Hyper-V | `critica`, `importante`, `informativa`, `ignorar` | VM desligada: HYP-111 (critical), HYP-112 (warning), HYP-113 (info, não notifica) ou nada |
| `servidores` | instance do Alloy | `critico`, `normal` (padrão), `ignorar` | Servidor sem métricas: LIN/WIN-101 (critical), LIN/WIN-102 (warning) ou nada |
| `containers` | nome do container | `importante` (padrão), `secundario`, `ignorar` | CTR-101 a 104 em warning, em info (não notifica) ou fora dos alertas e das contagens dos dashboards |
| `backups` | instance → lista `service/backup_id` | — | Backups esperados (opt-in): item sem série com o servidor enviando métricas gera BKP-304. Só o que você quer garantir; servidor sem backup interno não entra |
| `atendimento` | `padrao` e `departamentos` (label `department`) | minutos ou `ignorar` | Limite de TFX-401 a 405 por departamento; quem não está em `departamentos` usa o padrão |

Desligar uma VM não exige mudar o catálogo: a classe só define o quanto o desligamento importa. Tudo o que roda numa VM desligada (servidor, containers, serviços do Kuma com a tag `vm`) fica inibido enquanto o alerta da VM estiver ativo (ver [Dependências e inibição](#dependências-e-inibição)).

**Mudar uma classe:** edite `catalogo.yml` (o editor do GitHub serve), faça o merge e rode `sudo grafana-alerting deploy`.

**Conferir:** `sudo grafana-alerting catalogo` (ou opção `c` do menu) compara o arquivo com o que a produção reportou nos últimos 7 dias: classe efetiva de cada VM (e se está ligada), servidores, containers (rodando ou parado), backups esperados e reportados, e nomes do catálogo que não existem mais.

Marcadores nas regras (expansão em `scripts/catalogo.py`; o resultado é uma alternância de regex com os nomes escapados):

| Marcador | Vira |
|---|---|
| `@catalogo:vms=critica@` | VMs listadas como `critica` |
| `@catalogo:vms!=critica@` | VMs listadas com outra classe |
| `@catalogo:hosts@` | todos os hosts |
| `@catalogo:backups@` | expressão PromQL com uma série (`instance`, `service`, `backup_id`) por backup esperado, entre parênteses |
| `@catalogo:atendimento=<limite>@` | expressão PromQL com o limite em segundos de cada departamento (`caixa_entrada`, `triagem`, `cliente_nao_lida`, `cliente_lida`, `sem_movimentacao`), entre parênteses; departamento com `ignorar` fica sem série |

A severidade de CTR-101 a 104 usa um template com `match` sobre o nome do container (`@catalogo:containers=secundario@`), conferido no Grafana 13.3.0. Os dashboards não passam pelo build (o Git Sync lê o JSON direto): quando o catálogo muda, o workflow `catalogo` regrava o filtro de containers ignorados nos dashboards e faz o commit na mesma branch, sozinho.

Lista vazia vira `""`: `=~""` não casa com nada e `!~""` não exclui nada. Para conferir uma regra expandida: `python scripts/catalogo.py --render alerting/rules/hypervisor.yaml`.

## Deploy (manual, no servidor)

A ferramenta `grafana-alerting` (`deploy/`) mantém tudo em **`/opt/grafana-alerting`** e não toca em mais nada de `/opt`:

| Caminho | Conteúdo |
|---|---|
| `repo/` | Clone local (só a branch, sem histórico de blobs). Cada execução faz `git fetch` e a ferramenta se atualiza sozinha |
| `live/` | Arquivos achatados que o Grafana lê, montados em `/etc/grafana/provisioning/alerting` |
| `packages/` | Pacotes `.tar.gz` de cada deploy e backups de `live/` (últimos 20 de cada) |
| `config.json`, `token`, `state.json` | URL, container e branch; token da service account (`0600`); o que está aplicado |

### Instalar (uma vez)

```bash
(
  set -e
  dir=$(mktemp -d)
  trap 'rm -rf "$dir"' EXIT
  curl -fsSL https://raw.githubusercontent.com/DEV-ASSESSORIA-TECH/grafana/main/deploy/setup.sh -o "$dir/setup.sh"
  sudo bash "$dir/setup.sh"
)
```

O setup instala `git`, `python3` e `python3-yaml` se faltarem, clona o repositório, instala o comando `/usr/local/sbin/grafana-alerting`, pergunta a URL do Grafana (padrão `https://mon.assessoriatech.com/grafana`) e o token. O token é de uma service account com papel **Admin**, criada em *Administration → Users and access → Service accounts*. O container de produção é encontrado pelas labels do compose (`observability`/`grafana`).

**Mount (você faz, uma vez):** o Grafana precisa ler `/opt/grafana-alerting/live`. O mount de provisioning atual é somente leitura, então o Docker não cria o ponto de montagem sozinho:

1. Ponto de montagem vazio:

   ```bash
   sudo mkdir /opt/observability/grafana/provisioning/alerting
   ```

2. No `compose.yaml`, serviço `grafana`, em `volumes`, depois do mount de provisioning:

   ```yaml
   - /opt/grafana-alerting/live:/etc/grafana/provisioning/alerting:ro
   ```

3. Recrie o container:

   ```bash
   cd /opt/observability && sudo docker compose up -d grafana
   ```

`sudo grafana-alerting setup` confere o mount e o token a qualquer momento. Enquanto o mount não existir, o deploy recusa aplicar.

### Usar

Sem argumentos, `sudo grafana-alerting` abre um menu. Comandos diretos:

| Comando | O que faz |
|---|---|
| `status` | O que está aplicado, o que mudou na branch desde então, container, mount e token |
| `deploy [--ref REF]` | Fetch → validação → pacote → **ensaio** → backup → aplicação → inibição → conferência |
| `deploy --skip-test` | Igual, **sem o ensaio** (aplicação direta) |
| `test [--ref REF]` | Só valida, empacota e ensaia; não toca na produção |
| `package [--ref REF]` | Só valida e gera o pacote |
| `apply PACOTE [--skip-test]` | Aplica um pacote existente (também serve para outro servidor) |
| `rollback` | Aplica de novo o pacote do deploy anterior |
| `catalogo` | Compara o `catalogo.yml` com o que a produção reporta (ver [Catálogo](#catálogo-de-monitoramento)) |
| `list` | Pacotes e backups |
| `cleanup` | Remove o container e a rede temporários, se sobrarem |

`--yes` pula a confirmação. `--no-update` não atualiza a ferramenta antes de executar. `--ref` aceita branch, tag ou commit.

**Ensaio:** sobe um container `grafana-alerting-temp` com a **mesma imagem da produção**, numa rede própria `grafana-alerting-temp` (fora das redes do compose). Carrega o pacote, aplica a inibição, confere tudo com `scripts/alerting_check.py` e remove o container e a rede no fim, mesmo se falhar.

**Aplicação:**
1. Guarda `live/` em `packages/live-backup-*.tar.gz` e copia os arquivos novos.
2. Reinicia o container de produção, **só se** os arquivos mudaram.
3. Aplica a inibição pela API com `--prune`: o repositório é a fonte de todas as regras de inibição.
4. Confere a produção.

Se a produção não subir (o loop de crash do `restart: unless-stopped` é detectado em segundos) ou a conferência falhar, a ferramenta restaura o backup, reinicia de novo e reaplica a inibição do pacote anterior.

### Primeira aplicação (regras criadas na UI)

O provisionamento assume as regras atuais pelo UID: mesma pasta INFRA, mesmos grupos, consultas, limiares, `for` e estados. Elas passam a ser somente leitura na UI. Policies e contact points não são tocados. Efeitos esperados:

- Título e labels mudam a identidade do alerta: o que estiver disparando resolve e dispara de novo uma vez.
- Silences que filtram pelo título antigo (`alertname`) deixam de valer.

### Remover uma regra

Tirar a regra do arquivo **não** a apaga do Grafana. Mova o código para `status: retired` no catálogo e declare a exclusão num arquivo de `rules/` até ela sumir de todos os ambientes:

```yaml
apiVersion: 1
deleteRules:
  - orgId: 1
    uid: <uid>
```

## Documentação dos alertas

Cada código tem um documento curto em [`docs/alerts/`](../docs/alerts/README.md): cabeçalho gerado (severidade, tempo até disparar, quem inibe e quem é inibido, notificação e links) e três seções escritas à mão: **O que significa**, **Verificar** e **Resolver**. O padrão está em `contracts/alerts/docs.yml`.

Toda regra publica `runbook_url` com o link do documento. Ele aparece no alerta da UI e, com o template `infra`, no e-mail ("Procedimento"). Hoje o link aponta para o GitHub; quando a documentação for para o Outline, muda só a URL.

Ao criar ou alterar uma regra:

```bash
python scripts/alert_docs.py --write
```

O comando atualiza os cabeçalhos e o índice e cria o documento de códigos novos com as seções em "A preencher.". Preencha as seções; o CI (`--check`) falha enquanto houver seção vazia ou cabeçalho desatualizado.

## Histórico de estado e dashboard Visão geral

O dashboard **Visão geral** (`dashboards/overview/`) é a página inicial:

| Linha | O que mostra |
|---|---|
| Áreas | Por área (Linux, Windows, Hyper-V, Serviços, Containers, Bancos), em Canvas: alvos reportando sobre o total (laranja quando falta algum), chips de críticos e avisos e borda na cor do pior alerta. Clique no título abre o dashboard |
| Alertas | Blocos de fundo sólido (críticos, avisos, pendentes, info, próximo certificado) e a tabela **Alertas ativos**: severidade, código (abre a documentação), alvo, alerta (abre a regra), estado e área. Silences pelo link no topo |
| Sem dados | Alvos que reportaram nos últimos 7 dias e pararam, com "sem dados há" e "última vez visto" |
| Atenção | Discos que enchem primeiro (sem o F: de backup do srv-host01), CPU e RAM top 5 |
| Histórico de alertas | Linha do tempo por ocorrência: vermelho crítico, laranja aviso, azul pendente |
| Informativos (recolhida) | Tabela dos alertas info |

Ele conta e desenha os alertas pela métrica `GRAFANA_ALERTS`, que o Grafana grava no Prometheus a cada mudança de estado. O mesmo histórico vai para o Loki e alimenta as telas de histórico do Grafana (hoje elas só mostram o histórico de uma regra por vez). Para ligar, no `compose.yaml`, serviço `grafana`, em `environment`:

```yaml
GF_UNIFIED_ALERTING_STATE_HISTORY_ENABLED: "true"
GF_UNIFIED_ALERTING_STATE_HISTORY_BACKEND: "multiple"
GF_UNIFIED_ALERTING_STATE_HISTORY_PRIMARY: "loki"
GF_UNIFIED_ALERTING_STATE_HISTORY_LOKI_REMOTE_URL: "http://loki:3100"
GF_UNIFIED_ALERTING_STATE_HISTORY_SECONDARIES: "prometheus"
GF_UNIFIED_ALERTING_STATE_HISTORY_PROMETHEUS_TARGET_DATASOURCE_UID: "prometheus"
```

Depois, `cd /opt/observability && sudo docker compose up -d grafana`. O Prometheus já aceita remote write (`--web.enable-remote-write-receiver`). Testado num Grafana 13.3.0: a série chega com todos os labels das regras (contrato `contracts/prometheus/grafana-alerts.yml`). O datasource Prometheus precisa de `jsonData.prometheusType: Prometheus`: sem ele o Grafana grava num endereço errado (404 no log `ngalert.state.historian`). Sem o histórico, as contagens de alerta mostram 0 e a tabela e a linha do tempo ficam vazias; o resto funciona.

## Validar

```bash
python scripts/validate_alerting.py
```

O CI (`.github/workflows/alerting.yml`) também sobe um Grafana 13.3.0, carrega o build, aplica a inibição e confere tudo com `scripts/alerting_check.py`.
