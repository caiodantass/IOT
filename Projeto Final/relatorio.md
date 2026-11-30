# Projeto Final de IoT — 2026.2: A Central de Comando de Gotham no Home Assistant

**Disciplina:** Internet das Coisas (IoT)  
**Instituição:** Instituto Federal de Educação, Ciência e Tecnologia da Paraíba (IFPB)  
**Curso:** Engenharia Elétrica / Engenharia de Computação  
**Professor:** Dr. Alisson Vasconcelos de Brito  
**Alunos:** Caio Lívio Leite Muniz Dantas e Rafael Berg Medeiros Miranda  
**Data da Entrega e Apresentação:** 01 de Dezembro de 2026  

---

## Sumário Executivo do Ecossistema de Repositórios

| Papel no Projeto | Repositório Oficial no GitHub | Descrição Técnica |
|---|---|---|
| **Central de Relatórios (Monorepo)** | [caiodantass/IOT](https://github.com/caiodantass/IOT) | Repositório central da disciplina contendo as documentações dos Projetos 1, 2, 3 e Final. |
| **Node A (Emissor do Alerta)** | [caiodantass/Bat_botao](https://github.com/caiodantass/Bat_botao) | Firmware em C/ESP-IDF para ESP32-S3 com push-button (GPIO 4), debounce, LWT e Heartbeat. |
| **Node B (Refletor do Bat-Sinal)** | [RafaelBerg/Bat_sinal](https://github.com/RafaelBerg/Bat_sinal) | Firmware em C/ESP-IDF para ESP32-S3 com atuador LED (GPIO 10), LWT e Heartbeat. |
| **Infraestrutura Servidora (Projeto Final)** | [RafaelBerg/Iot-Projeto-Final](https://github.com/RafaelBerg/Iot-Projeto-Final) | `docker-compose.yml`, configurações do Mosquitto e manifestos YAML do Home Assistant. |
| **Central Web Legada (Projeto 3)** | [RafaelBerg/IOT-Web](https://github.com/RafaelBerg/IOT-Web) | Dashboard em React com backend Node.js e banco relacional MySQL. |

---

## 1. Introdução e Contextualização

### 1.1 O Cenário Tático de Gotham City
A segurança do Departamento de Polícia de Gotham City (DPGC) depende criticamente de um meio confiável, resiliente e imune a sabotagens para a convocação do Cavaleiro das Trevas. Nas mãos do Comissário Jim Gordon, o acionamento do Bat-Sinal no topo do edifício central da polícia não pode depender de fiações físicas vulneráveis a cortes perpetrados pelos criminosos da cidade, como o Coringa ou o Charada. 

Ao longo do semestre letivo de 2026.2, o sistema foi projetado e aprimorado de forma incremental, consolidando a visão prática de uma arquitetura de Internet das Coisas (IoT) de ponta a ponta:

```
[ Projeto 1: Nós de Borda ] ──▶ [ Projeto 2: Gateway Dedicado ] ──▶ [ Projeto 3: Nuvem & MySQL ] ──▶ [ Projeto Final: Home Assistant & Docker ]
```

1. **Projeto 1 (O Bat-Sinal de Gotham):** Estabeleceu a camada física de sensoriamento e atuação com dois nós microcontrolados (ESP32-S3) comunicando-se via Wi-Fi Station pelo protocolo MQTT em um broker local de testes. Implementou-se a máquina de estados básica (`BAT_SIGNAL_ON` e `BAT_SIGNAL_OFF`) e o envio inicial de keep-alive (*heartbeat*).
2. **Projeto 2 (O Servidor Central do DPGC):** Blindou o canal de comunicação contra interferências externas através da implantação de um Gateway Linux dedicado (Raspberry Pi rodando Debian/Raspberry Pi OS) hospedando o broker Eclipse Mosquitto na rede privada cabeada e Wi-Fi da delegacia, além da criação da "Caixa-Preta" de auditoria via console (`historico_batsignal.txt`).
3. **Projeto 3 (A Central de Inteligência de Gotham):** Expandiu a solução para a camada de visualização e persistência de dados. Desenvolveu-se um ecossistema com backend em Node.js/Express, banco de dados relacional MySQL (`gotham_dpgc`) e uma interface web reativa em React/Vite com comunicação bidirecional por WebSockets (Socket.IO).

### 1.2 Objetivos do Projeto Final
O **Projeto Final** representa o ápice da maturidade do sistema de automação e controle tático. O objetivo central é **migrar e industrializar a camada de infraestrutura servidora**, substituindo o gateway embarcado e o painel customizado por uma plataforma profissional e consolidada no mercado de IoT: o **Home Assistant Core**, executado em contêineres **Docker** via **Docker Compose** no notebook do grupo.

Com esta migração, a solução passa a incorporar:
- **Centralização Local de Mensageria:** O broker Eclipse Mosquitto roda encapsulado em contêiner Docker na porta padrão 1883.
- **Plataforma de Automação Avançada:** O Home Assistant atua como cérebro central unificado, gerenciando entidades MQTT, armazenando histórico nativo em séries temporais (banco SQLite nativo do mecanismo *recorder*) e provendo uma interface operacional rica (Dashboard Lovelace).
- **Controle Bidirecional com Retenção de Estado:** Suporte integral à flag `retain = true`, garantindo que o estado visual do Bat-Sinal no painel represente a realidade física mesmo após reinicializações.
- **Monitoramento de Saúde Avançado:** Combinação de Heartbeat periódico (30 segundos) com **Last Will and Testament (LWT)** do protocolo MQTT para identificação imediata de nós desconectados.
- **Automações Táticas Orientadas a Eventos:** Criação de regras de automação declarativas em YAML no Home Assistant:
  1. *Regra de Segurança/Economia:* Autodesligamento automático do Bat-Sinal após 30 segundos contínuos para evitar a queima do refletor gigante.
  2. *Regras de Alerta Crítico:* Geração de notificações persistentes em tela quando o sinal é acionado pelo botão físico de emergência do Comissário Gordon ou quando qualquer nó de borda perde conectividade.

---

## 2. Arquitetura do Sistema e Topologia de Rede

### 2.1 Diagrama em Blocos da Solução
A arquitetura adota o modelo clássico de três camadas de IoT (Edge, Network/Transport e Central Platform), com foco em processamento local (*Edge-to-Local-Server*):

```mermaid
flowchart TB
    subgraph Borda["Camada de Borda (Bancada de Testes)"]
        direction TB
        NodeA["Node A — Bat-Button<br/>ESP32-S3 (WROOM-1)<br/>GPIO 4 (Push-Button + Pull-up)<br/>Tópicos: batsignal, origem, status, availability"]
        NodeB["Node B — Bat-Sinal<br/>ESP32-S3 (WROOM-1)<br/>GPIO 10 (LED Refletor + Resistor 220Ω)<br/>Tópicos: batsignal, status, availability"]
    end

    subgraph RedeLocal["Infraestrutura de Rede Tática (Bancada)"]
        Router(("Roteador Wi-Fi da Bancada<br/>SSID: MERCUSYS_7E02<br/>Rede: 192.168.1.0/24"))
    end

    subgraph ServidorCentral["Camada Central (Servidor Docker no Notebook do Grupo)"]
        direction TB
        subgraph DockerHost["Ambiente Docker Engine (Host IP: 192.168.1.107)"]
            Mosq["Contêiner 1: Eclipse Mosquitto v2<br/>Porta 1883:1883<br/>Broker MQTT Central"]
            HA["Contêiner 2: Home Assistant Core (Stable)<br/>Porta 8123:8123<br/>Cérebro Tático e Motor de Eventos"]
            DB[("Banco de Dados Nativo<br/>SQLite (home-assistant_v2.db)<br/>Histórico de 24h")]
            Lovelace["Dashboard Lovelace<br/>Painel da Batcaverna"]
            Engine["Motor de Automações<br/>(automations.yaml)"]
        end
    end

    NodeA <-->|Wi-Fi 802.11 b/g/n (STA)| Router
    NodeB <-->|Wi-Fi 802.11 b/g/n (STA)| Router
    Router <-->|IPv4 192.168.1.107:1883| Mosq
    Mosq <-->|Rede Interna Docker: mosquitto:1883| HA
    HA --- DB
    HA --- Lovelace
    HA --- Engine
```

### 2.2 Especificação dos Componentes
* **Node A (Bat-Button):** Módulo microcontrolado ESP32-S3 responsável pela captura dos comandos físicos de emergência emitidos pelo Comissário Gordon. Fica alocado na delegacia.
* **Node B (Bat-Sinal):** Módulo microcontrolado ESP32-S3 responsável pelo acionamento do refletor luminoso (simulado através de um LED de alto brilho no GPIO 10). Fica instalado no telhado do DPGC.
* **Roteador Wi-Fi de Bancada:** Roteador sem fio dedicado do laboratório operando na faixa de 2.4 GHz, com SSID `MERCUSYS_7E02`, fornecendo endereçamento DHCP privado para os dispositivos.
* **Notebook do Grupo (Docker Host):** Estação de trabalho onde o Docker Compose instancia os serviços de infraestrutura servidora com o IP fixado na bancada em `192.168.1.107`.
* **Broker Eclipse Mosquitto:** Intermediador de mensageria leve baseado no padrão aberto MQTT 3.1.1 / 5.0, publicado na porta `1883`.
* **Home Assistant Core:** Sistema operacional de automação executado em modo contêiner (*containerized*), encarregado da lógica de negócio, persistência, interface com usuário e regras de emergência.

---

## 3. Contrato de Mensageria e Árvore de Tópicos MQTT

### 3.1 Padronização e Nomenclatura dos Tópicos
Para garantir compatibilidade com as regras do laboratório e evitar colisões de pacotes com outros grupos, todos os tópicos foram estruturados sob o prefixo unificado `gotham/dpgc/berg_caio/`:

```
gotham/dpgc/berg_caio/
├── batsignal                       [Controle e Estado Bidirecional]
├── origem                          [Metadado de Disparo Físico]
├── status                          [Heartbeat Legado em JSON]
└── availability/
    ├── bat_button                  [Disponibilidade e LWT do Node A]
    └── bat_sinal                   [Disponibilidade e LWT do Node B]
```

### 3.2 Tabela de Contratos de Mensageria

| Tópico Completo | Publicador(es) | Assinante(s) | Payload Esperado | QoS | Retain | Função Técnica no Sistema |
|---|---|---|---|:---:|:---:|---|
| `gotham/dpgc/berg_caio/batsignal` | Node A, Home Assistant | Node A, Node B, Home Assistant | `BAT_SIGNAL_ON`<br/>`BAT_SIGNAL_OFF` | 1 | **true** | Canal primário de comando e estado do Bat-Sinal. Ambos os nós e o painel sincronizam aqui. |
| `gotham/dpgc/berg_caio/origem` | Node A (Bat-Button) | Home Assistant | `BOTAO_ON` | 1 | **false** | Publicado exclusivamente no acionamento físico do botão para disparar o Alerta do Comissário Gordon. |
| `gotham/dpgc/berg_caio/status` | Node A e Node B | Home Assistant / Monitor | `{"device":"...","status":"ONLINE","uptime_s":...}` | 0 | **false** | Telemetria de keep-alive a cada 30 segundos contendo tempo de atividade contínua. |
| `gotham/dpgc/berg_caio/availability/bat_button` | Node A (e Mosquitto via LWT) | Home Assistant | `ONLINE`<br/>`OFFLINE` | 1 | **true** | Monitoramento de conectividade do Node A. `OFFLINE` é configurado como Last Will. |
| `gotham/dpgc/berg_caio/availability/bat_sinal` | Node B (e Mosquitto via LWT) | Home Assistant | `ONLINE`<br/>`OFFLINE` | 1 | **true** | Monitoramento de conectividade do Node B. `OFFLINE` é configurado como Last Will. |

### 3.3 Análise das Flags e Mecanismos Especiais
1. **O Uso Crítico da Flag `retain = true` no `batsignal`:**
   Ao publicar o estado com retenção, a última mensagem válida permanece armazenada no broker. Quando o Home Assistant é reiniciado, ou quando uma aba do navegador é reaberta, o cliente MQTT recebe imediatamente o estado atual sem a necessidade de esperar que alguém aperte o botão novamente.
2. **A Ausência Obrigatória de Retain no Tópico `origem`:**
   O tópico `origem` é usado para distinguir o aperto físico de um clique no botão virtual. Se ele levasse a flag `retain = true`, qualquer reinicialização do Home Assistant leria a mensagem residual antiga e geraria uma notificação persistente falsa de emergência ("notificação fantasma").
3. **Mecanismo de Detecção de Queda (LWT + Timeout):**
   * **Corte abrupto:** No handshake MQTT (`CONNECT`), os ESP32 registram uma mensagem de Last Will (`OFFLINE`, QoS 1, Retain True). Se a alimentação for cortada ou o sinal Wi-Fi desaparecer sem o pacote `DISCONNECT`, o próprio broker Mosquitto injeta o `OFFLINE` no tópico de availability.
   * **Congelamento/Timeout:** O Home Assistant define `expire_after: 90` no sensor de conectividade. Caso 3 ciclos de Heartbeat (3 × 30s = 90s) deixem de chegar, a entidade é marcada como `unavailable` (indisponível).

---

## 4. Firmware dos Nós Embarcados (ESP-IDF v5.x)

Os códigos-fonte dos dois nós foram desenvolvidos utilizando o framework oficial **ESP-IDF v5.2.2** em linguagem C, aproveitando a biblioteca assíncrona `esp-mqtt`, a API de Wi-Fi Station com FreeRTOS e o manipulador de interrupções de hardware (GPIO).

### 4.1 Node A — Bat-Button (Emissor de Emergência)
Localizado no repositório [caiodantass/Bat_botao](https://github.com/caiodantass/Bat_botao):

#### A. Tratamento do Botão com Debounce e Interrupção
O push-button físico é conectado no **GPIO 4** com resistor de pull-up interno ativado. Para garantir imunidade a ruídos mecânicos (*bouncing*), uma task dedicada do FreeRTOS processa as transições:

```c
// components/bat_button/src/bat_button.c
static void bat_button_task(void *pvParameters) {
    int last_level = 1;
    for (;;) {
        int current_level = gpio_get_level(CONFIG_BAT_BUTTON_GPIO);
        // Transição de nível ALTO para BAIXO (borda de descida = botão pressionado)
        if (last_level == 1 && current_level == 0) {
            vTaskDelay(pdMS_TO_TICKS(50)); // Debounce temporal de 50ms
            if (gpio_get_level(CONFIG_BAT_BUTTON_GPIO) == 0) {
                s_signal_state = !s_signal_state;
                const char *payload = s_signal_state ? PAYLOAD_ON : PAYLOAD_OFF;

                // 1. Publica o novo estado do Bat-Sinal com QoS 1 e RETAIN = TRUE
                esp_mqtt_client_publish(s_mqtt_client, 
                                        MQTT_TOPIC_BATSIGNAL, 
                                        payload, 0, 1, 1);

                // 2. Se for acionamento para LIGAR, publica metadado de origem física
                if (s_signal_state) {
                    esp_mqtt_client_publish(s_mqtt_client, 
                                            MQTT_TOPIC_ORIGEM, 
                                            PAYLOAD_ORIGEM_BOTAO, 0, 1, 0);
                }
                ESP_LOGI(TAG, "Botao pressionado! Novo estado: %s", payload);
            }
        }
        last_level = current_level;
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}
```

#### B. Sincronização Bidirecional e Configuração do Last Will
O Node A não apenas publica, mas também **assina** o tópico `batsignal`. Quando o Home Assistant desliga o farol (seja pela automação de 30s ou por clique no painel), o Node A recebe a mensagem e atualiza sua variável interna `s_signal_state`, assegurando que o próximo aperto físico continuará invertendo o estado correto.

```c
// Configuração do cliente MQTT com LWT em components/mqtt_app/src/mqtt_app.c
esp_mqtt_client_config_t mqtt_cfg = {
    .broker.address.uri = CONFIG_BAT_MQTT_BROKER_URI,
    .session.last_will = {
        .topic = "gotham/dpgc/berg_caio/availability/bat_button",
        .msg = "OFFLINE",
        .msg_len = 7,
        .qos = 1,
        .retain = 1,
    },
};
```

### 4.2 Node B — Bat-Sinal (Atuador do Refletor)
Localizado no repositório [RafaelBerg/Bat_sinal](https://github.com/RafaelBerg/Bat_sinal):

O Node B atua como elemento executor, controlando o LED do refletor conectado no **GPIO 10** (com resistor limitador de 220 Ω). 

```c
// Manipulador de Eventos MQTT no Node B
static void mqtt_event_handler(void *handler_args, esp_event_base_t base, 
                               int32_t event_id, void *event_data) {
    esp_mqtt_event_handle_t event = event_data;
    switch (event->event_id) {
        case MQTT_EVENT_CONNECTED:
            ESP_LOGI(TAG, "Conectado ao Mosquitto do DPGC!");
            // Notifica presenca retida ONLINE
            esp_mqtt_client_publish(event->client, 
                                    "gotham/dpgc/berg_caio/availability/bat_sinal", 
                                    "ONLINE", 0, 1, 1);
            // Assina o topico de controle
            esp_mqtt_client_subscribe(event->client, 
                                      "gotham/dpgc/berg_caio/batsignal", 1);
            break;

        case MQTT_EVENT_DATA:
            if (strncmp(event->data, "BAT_SIGNAL_ON", event->data_len) == 0) {
                gpio_set_level(CONFIG_BAT_SINAL_LED_GPIO, 1); // Acende o LED
                ESP_LOGW(TAG, "[ALERTA] Bat-Sinal Ativado! O Cavaleiro das Trevas foi convocado.");
            } else if (strncmp(event->data, "BAT_SIGNAL_OFF", event->data_len) == 0) {
                gpio_set_level(CONFIG_BAT_SINAL_LED_GPIO, 0); // Apaga o LED
                ESP_LOGI(TAG, "[INFO] Bat-Sinal Desativado.");
            }
            break;
        default:
            break;
    }
}
```

### 4.3 Abstração Dinâmica via Kconfig (Menuconfig)
Conforme atualizado recentemente no commit `9f07021`, removeu-se o acoplamento rígido de credenciais e endereços IP no código-fonte em C. O arquivo `main/Kconfig.projbuild` adicionou o menu interativo **"Bat-Button Configuration"**, permitindo definir:
* `CONFIG_BAT_WIFI_SSID`: Nome da rede Wi-Fi da bancada (`MERCUSYS_7E02`).
* `CONFIG_BAT_WIFI_PASSWORD`: Senha da rede Wi-Fi.
* `CONFIG_BAT_MQTT_BROKER_URI`: URI do broker central (`mqtt://192.168.1.107:1883`).
* `CONFIG_BAT_BUTTON_GPIO`: Pino do botão (Padrão: 4).

---

## 5. Infraestrutura em Contêineres (Docker Compose)

Toda a infraestrutura do servidor é orquestrada através do arquivo [docker-compose.yml](docker-compose.yml) localizado na pasta do projeto.

### 5.1 Especificação do Compose
```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    container_name: gotham-mosquitto
    restart: unless-stopped
    ports:
      - "1883:1883"
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log

  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    container_name: gotham-homeassistant
    restart: unless-stopped
    platform: linux/amd64
    depends_on:
      - mosquitto
    ports:
      - "8123:8123"
    volumes:
      - ./homeassistant:/config
    environment:
      TZ: America/Sao_Paulo
```

### 5.2 Configuração do Eclipse Mosquitto (`mosquitto.conf`)
Para viabilizar a comunicação com os nós de bancada sem bloqueios por padrão de fábrica do Mosquitto 2.0:
```conf
listener 1883 0.0.0.0
allow_anonymous true
persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log
```
* `listener 1883 0.0.0.0`: O broker aceita conexões externas originadas de qualquer interface de rede do notebook (incluindo a placa Wi-Fi com IP `192.168.1.107`).
* `allow_anonymous true`: Dispensa credenciais de usuário/senha na rede isolada da bancada.

### 5.3 Comunicação e Rede Interna
Dentro do ecossistema do Docker, o contêiner `homeassistant` comunica-se com o broker utilizando o DNS interno do Docker: **`mosquitto:1883`**. Isso garante que a comunicação entre o cérebro de automação e o servidor de mensageria seja direta, rápida e não sofra interferências mesmo que o endereço IP externo da máquina física sofra alterações temporárias.

---

## 6. Configuração e Dashboards no Home Assistant

O Home Assistant Core foi configurado inteiramente através de arquivos declarativos em formato YAML mapeados no volume `./homeassistant` (`/config`).

### 6.1 Mapeamento de Entidades MQTT (`configuration.yaml`)
No arquivo `homeassistant/configuration.yaml`, foram declaradas as três entidades principais do sistema:

```yaml
homeassistant:
  name: Central de Gotham
  country: BR
  time_zone: America/Sao_Paulo
  unit_system: metric

default_config:

lovelace:
  mode: yaml

automation: !include automations.yaml

mqtt:
  switch:
    - name: Bat-Sinal
      unique_id: gotham_bat_sinal
      state_topic: gotham/dpgc/berg_caio/batsignal
      command_topic: gotham/dpgc/berg_caio/batsignal
      payload_on: BAT_SIGNAL_ON
      payload_off: BAT_SIGNAL_OFF
      state_on: BAT_SIGNAL_ON
      state_off: BAT_SIGNAL_OFF
      retain: true
      qos: 1
      optimistic: false

  binary_sensor:
    - name: Node A Bat-Button
      unique_id: gotham_node_a_bat_button
      state_topic: gotham/dpgc/berg_caio/availability/bat_button
      payload_on: ONLINE
      payload_off: OFFLINE
      device_class: connectivity
      expire_after: 90

    - name: Node B Bat-Sinal
      unique_id: gotham_node_b_bat_sinal
      state_topic: gotham/dpgc/berg_caio/availability/bat_sinal
      payload_on: ONLINE
      payload_off: OFFLINE
      device_class: connectivity
      expire_after: 90
```

* **`optimistic: false` no Switch:** Garante que o interruptor virtual só altere sua posição visual no dashboard após receber a confirmação de publicação no tópico de estado, evitando inconsistências.
* **`device_class: connectivity` nos Sensores:** Permite ao Home Assistant reconhecer automaticamente as entidades como dispositivos de rede, renderizando ícones de conexão e os estados padronizados "Conectado" e "Desconectado".

### 6.2 O Painel Tático Lovelace (`ui-lovelace.yaml`)
O painel foi estruturado em duas visualizações principais:

1. **Aba Principal ("Batcaverna"):**
   * *Cabeçalho Tático:* Banner em Markdown caracterizando o sistema do DPGC.
   * *Botão Virtual de Acionamento:* Cartão do tipo `button` vinculado ao `switch.bat_sinal`, com ícone dinâmico `mdi:spotlight-beam` que se ilumina em amarelo/aceso ao ser acionado.
   * *Cartão de Conectividade:* Lista com o status em tempo real do Node A, Node B e Atuador.
   * *History Graph Rápido:* Gráfico temporal na escala de 1 hora para visualização precisa dos pulsos de acionamento.
   * *Logbook de Auditoria:* Histórico de eventos e disparos ocorridos nas últimas 4 horas.
2. **Aba de Auditoria ("Histórico 24h"):**
   * Gráficos temporais de séries temporais de 24 horas gerados nativamente pelo mecanismo de *recorder* sobre o banco `home-assistant_v2.db` (SQLite).

---

## 7. Regras de Automação Baseadas em Eventos

O arquivo `homeassistant/automations.yaml` implementa as regras de negócio exigidas pelo Departamento de Polícia de Gotham:

```yaml
# Automação 1: Segurança e Economia do Refletor
- id: batsignal_auto_off
  alias: Seguranca - desligar Bat-Sinal apos 30s
  description: Apaga o refletor se ele permanecer ligado por 30 segundos.
  mode: single
  triggers:
    - trigger: state
      entity_id: switch.bat_sinal
      to: "on"
      for: "00:00:30"
  actions:
    - action: switch.turn_off
      target:
        entity_id: switch.bat_sinal

# Automação 2A: Alerta Crítico por Acionamento Físico
- id: batsignal_alerta_botao
  alias: Alerta critico - botao fisico
  description: Notificacao persistente quando o Comissario Gordon aperta o botao.
  mode: queued
  triggers:
    - trigger: mqtt
      topic: gotham/dpgc/berg_caio/origem
      payload: BOTAO_ON
  actions:
    - action: persistent_notification.create
      data:
        title: Alerta critico
        message: Bat-Sinal acionado pelo botao fisico do Comissario Gordon.
        notification_id: gotham_botao

# Automação 2B: Alerta Crítico por Queda de Conectividade
- id: batsignal_alerta_offline
  alias: Alerta critico - no offline
  description: Notificacao persistente quando um ESP32 fica offline.
  mode: queued
  triggers:
    - trigger: state
      entity_id:
        - binary_sensor.node_a_bat_button
        - binary_sensor.node_b_bat_sinal
      to:
        - "off"
        - "unavailable"
  actions:
    - action: persistent_notification.create
      data:
        title: No tatico offline
        message: "{{ trigger.to_state.name }} ficou {{ trigger.to_state.state }}."
        notification_id: "gotham_offline_{{ trigger.entity_id }}"
```

### 7.1 Funcionamento Detalhado das Automações
* **Proteção contra Superaquecimento (30s):** Utiliza o temporizador nativo `for: "00:00:30"` acoplado ao gatilho de transição de estado para `"on"`. Quando atingido, invoca `switch.turn_off`, disparando a publicação de `BAT_SIGNAL_OFF` para o Mosquitto, desligando fisicamente o LED no Node B e alinhando o estado interno do Node A.
* **Segregação do Alerta de Botão:** Ao monitorar o tópico auxiliar `origem`, garante-se que apenas toques físicos reais no hardware da delegacia disparem a notificação tática de emergência. Acionamentos manuais feitos pelo operador através do dashboard não poluem o painel com alertas desnecessários.
* **Notificações Persistentes:** As notificações são criadas no banco do Home Assistant e persistem no canto superior da tela com identificadores exclusivos (`notification_id`), podendo também ser encaminhadas para celulares conectados via *Home Assistant Companion App*.

---

## 8. Metodologia e Resultados dos Testes na Bancada

Os testes foram conduzidos na bancada do laboratório com a presença dos dois módulos ESP32-S3 e do notebook executando o Docker Engine.

### 8.1 Matriz de Casos de Testes Executados

| ID | Cenário de Teste | Procedimento Executado | Resultado Esperado | Resultado Obtido | Status |
|:---:|---|---|---|---|:---:|
| **CT01** | Inicialização dos Contêineres | Execução de `docker compose up -d` no notebook. | Mosquitto (:1883) e Home Assistant (:8123) ativos e sem erros de permissão. | Contêineres `gotham-mosquitto` e `gotham-homeassistant` em estado *healthy/running*. | **Aprovado** |
| **CT02** | Reconhecimento de Conectividade | Inicialização dos dois nós ESP32 na rede `MERCUSYS_7E02`. | Envio de `ONLINE` retido nos tópicos de disponibilidade; cartões do Lovelace indicando "Conectado". | Entidades `binary_sensor` reconhecidas como ativas no painel em menos de 5 segundos. | **Aprovado** |
| **CT03** | Acionamento Físico de Emergência | Pressionamento do push-button no Node A (GPIO 4). | Transmissão de `BAT_SIGNAL_ON` e `BOTAO_ON`; LED no Node B acende; switch no HA liga; notificação criada. | LED acendeu imediatamente; card do HA ficou ativo; notificação do Comissário Gordon gerada. | **Aprovado** |
| **CT04** | Comando Virtual Reverso | Clique no botão virtual do Bat-Sinal no painel Lovelace. | Publicação de comando pelo HA; LED no Node B liga/desliga; nenhuma notificação de botão físico é gerada. | LED acompanhou perfeitamente os comandos de ligar e desligar sem disparar falsos alertas de botão. | **Aprovado** |
| **CT05** | Temporizador de Autodesligamento | Deixar o Bat-Sinal ligado continuamente por mais de 30s. | Após 30 segundos, a automação 1 deve desligar o farol automaticamente. | Aos 30s cravados, o switch desligou no HA, o LED apagou na bancada e o log registrou a ação. | **Aprovado** |
| **CT06** | Histórico Nativo de 24h | Consulta à aba de histórico após sucessivos testes de acionamento. | O History Graph deve desenhar a linha do tempo precisa das alternâncias de estado. | Gráfico renderizado com dados provenientes do banco SQLite sem engasgos ou perda de pontos. | **Aprovado** |
| **CT07** | Queda Abrupta de Nó (Last Will) | Desconexão súbita da alimentação USB do Node A. | O Mosquitto deve publicar `OFFLINE`; o HA deve marcar o nó como desconectado e alertar. | Notificação *"Node A Bat-Button ficou off"* exibida no painel após queda de conexão. | **Aprovado** |

### 8.2 Evidências de Logs do Monitor Serial (ESP-IDF)
Durante a execução do caso de teste CT03, o monitor serial do **Node A** registrou:
```text
I (14205) bat_button: Botao pressionado! Novo estado: BAT_SIGNAL_ON
I (14210) esp-mqtt: Publish event: topic=gotham/dpgc/berg_caio/batsignal, msg=BAT_SIGNAL_ON, qos=1, retain=1
I (14215) esp-mqtt: Publish event: topic=gotham/dpgc/berg_caio/origem, msg=BOTAO_ON, qos=1, retain=0
```
Simultaneamente, o monitor serial do **Node B** registrou a atuação:
```text
W (14218) bat_sinal: [ALERTA] Bat-Sinal Ativado! O Cavaleiro das Trevas foi convocado.
I (14220) gpio: GPIO[10]| Output Level: 1
```
E após 30 segundos, a automação do Home Assistant enviou o comando de corte:
```text
I (44222) bat_sinal: [INFO] Bat-Sinal Desativado.
I (44225) gpio: GPIO[10]| Output Level: 0
```

---

## 9. Análise Crítica: Segurança, Limitações e Trabalhos Futuros

### 9.1 Vulnerabilidades Identificadas no Ambiente Acadêmico
1. **Ausência de Criptografia no Tráfego (MQTT Plaintext):**
   A porta 1883 trafega pacotes sem encriptação TLS. Qualquer analisador de pacotes (*Wireshark*) operando no mesmo canal Wi-Fi é capaz de capturar os payloads e decodificar os comandos.
2. **Acesso Anônimo Aberto (`allow_anonymous true`):**
   Como o broker não exige credenciais, qualquer dispositivo que descubra o endereço IP do notebook pode injetar mensagens arbitrárias no tópico de controle.
3. **Dependência de Endereçamento IPv4 Estático no Firmware:**
   Apesar do menuconfig facilitar a alteração, a mudança de IP do servidor ainda exige recompilação ou reinicialização com gravação.

### 9.2 Propostas de Hardening para Implantação Real
Para um ambiente de produção definitivo do DPGC, recomenda-se:
* **Habilitação de MQTTS com TLS na Porta 8883:** Utilização de certificados de autoridade certificadora (CA) privada nos nós ESP32 para autenticação mútua.
* **Controle de Acesso Baseado em Listas (ACLs):** Criação de credenciais de usuário com senhas em hash no Mosquitto (`mosquitto_passwd`), delimitando permissões de publicação e subscrição por tópico.
* **Uso de Protocolo mDNS / mDNS Discovery:** Configuração de resolução de nomes locais (ex: `gotham-broker.local`), eliminando o acoplamento com endereços IP específicos de redes Wi-Fi.

---

## 10. Conclusão e Matriz de Rastreabilidade

O **Projeto Final** alcançou com êxito todos os requisitos pedagógicos e operacionais estipulados pela disciplina de Internet das Coisas (2026.2). A transição para contêineres Docker e Home Assistant provou ser substancialmente superior em manutenibilidade, robustez e capacidade de escala em comparação com as soluções artesanais anteriores.

### Matriz de Cumprimento dos Requisitos

| Requisito do Edital / PDF do Professor | Status de Implementação | Evidência no Projeto |
|---|:---:|---|
| **Contêineres Docker:** Subida do Mosquitto e Home Assistant via Compose | **100% Concluído** | [docker-compose.yml](docker-compose.yml) e contêineres em execução. |
| **Integração MQTT Nativa:** Conexão do Home Assistant ao broker | **100% Concluído** | Integração nativa via interface e [configuration.yaml](homeassistant/configuration.yaml). |
| **Reendereçamento dos Nós:** Apontar para o IP do computador Docker | **100% Concluído** | Firmware em C atualizado e parametrizado via `menuconfig`. |
| **Retenção de Estado (Retain):** Garantir exibição correta pós-boot | **100% Concluído** | Publicação e subscrição com flag `retain = true` no tópico `batsignal`. |
| **Monitoramento de Saúde (LWT / Heartbeat):** Status ONLINE/OFFLINE | **100% Concluído** | Tópicos de `availability` com LWT e `expire_after: 90` no Home Assistant. |
| **Dashboard Lovelace:** Botão virtual, status dinâmico e cartões de nós | **100% Concluído** | [ui-lovelace.yaml](homeassistant/ui-lovelace.yaml) com visão da Batcaverna. |
| **Persistência de 24 Horas:** Gráfico histórico sem banco externo | **100% Concluído** | History Graph alimentado pelo SQLite nativo do Home Assistant. |
| **Automação 1 (Segurança):** Desligar Bat-Sinal após tempo limite (30s) | **100% Concluído** | Automação `batsignal_auto_off` em [automations.yaml](homeassistant/automations.yaml). |
| **Automação 2 (Alerta Crítico):** Notificação de botão físico e queda de nó | **100% Concluído** | Automações `batsignal_alerta_botao` e `batsignal_alerta_offline`. |
| **Relatório Técnico Detalhado:** Introdução, arquitetura, códigos e testes | **100% Concluído** | Este relatório técnico completo com todas as seções obrigatórias. |
