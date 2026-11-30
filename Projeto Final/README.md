# Projeto Final — A Central de Comando de Gotham no Home Assistant

**Disciplina:** Internet das Coisas (IoT) — 2026.2  
**Instituição:** Instituto Federal da Paraíba (IFPB)  
**Alunos:** Caio Lívio Leite Muniz Dantas e Rafael Berg Medeiros Miranda  
**Professor:** Alisson Vasconcelos de Brito  

---

## 🦇 Visão Geral

Este projeto consolida e encerra a cadeia evolutiva do sistema tático de alerta e iluminação do **Departamento de Polícia de Gotham City (DPGC)**. 

Após a criação dos nós embarcados (**Projeto 1**), a migração para um Gateway Linux dedicado (**Projeto 2**) e o desenvolvimento de uma Central de Inteligência Web com MySQL (**Projeto 3**), este **Projeto Final (Projeto 4)** industrializa toda a camada de servidor e mensageria:
- **Infraestrutura em Contêineres:** Execução do broker **Eclipse Mosquitto** e da plataforma **Home Assistant Core** via Docker Compose no notebook do grupo.
- **Persistência Integrada:** Histórico de 24 horas gravado nativamente pelo mecanismo de *recorder* do Home Assistant em banco de dados **SQLite**.
- **Dashboard Tático da Batcaverna:** Interface gráfica moderna em Lovelace com acionamento bidirecional do Bat-Sinal, monitoramento de saúde dos nós em tempo real e gráficos temporais.
- **Regras de Automação:** Autodesligamento de segurança aos 30 segundos (prevenção de superaquecimento do refletor) e notificações persistentes de emergência disparadas pelo botão físico do Comissário Gordon ou por desconexão de nós.

---

## 🔗 Repositórios do Ecossistema

O sistema completo é composto pela integração dos seguintes repositórios:

| Componente | Repositório | Descrição |
|---|---|---|
| **Central de IoT (Monorepo)** | [caiodantass/IOT](https://github.com/caiodantass/IOT) | Documentação e relatórios de todos os projetos (1 ao Final). |
| **Node A (Bat-Button)** | [caiodantass/Bat_botao](https://github.com/caiodantass/Bat_botao) | Firmware ESP32-S3 com botão físico de emergência, debounce, LWT e heartbeat. |
| **Node B (Bat-Sinal)** | [RafaelBerg/Bat_sinal](https://github.com/RafaelBerg/Bat_sinal) | Firmware ESP32-S3 atuador do refletor (LED no GPIO 10), LWT e heartbeat. |
| **Servidor e Automação (Projeto Final)** | [RafaelBerg/Iot-Projeto-Final](https://github.com/RafaelBerg/Iot-Projeto-Final) | Compose, configurações do Mosquitto e Home Assistant (YAMLs). |
| **Central Web Legada (Projeto 3)** | [RafaelBerg/IOT-Web](https://github.com/RafaelBerg/IOT-Web) | Dashboard em React com backend Node.js e banco MySQL. |

---

## 🏛️ Arquitetura do Sistema

```mermaid
flowchart TD
    subgraph Borda["Camada de Borda (Bancada)"]
        A["Node A — Bat-Button<br/>ESP32-S3 · GPIO 4"]
        B["Node B — Bat-Sinal<br/>ESP32-S3 · GPIO 10 (LED)"]
        R(("Roteador Wi-Fi<br/>MERCUSYS_7E02"))
        A <-->|Wi-Fi STA| R
        B <-->|Wi-Fi STA| R
    end

    subgraph Servidor["Camada Central (Notebook do Grupo — Docker)"]
        R <-->|Rede Local IPv4| MOSQ["Broker MQTT<br/>Eclipse Mosquitto :1883"]
        MOSQ <-->|Rede Interna Docker| HA["Home Assistant Core<br/>Porta 8123"]
        HA --> DB[("SQLite Nativo<br/>Histórico 24h")]
        HA --> AUTO["Motor de Automações<br/>(Segurança & Alertas)"]
        HA --> DASH["Dashboard Lovelace<br/>Painel da Batcaverna"]
    end
```

---

## 🚀 Como Executar

### 1. Pré-requisitos
- **Docker Desktop** instalado e em execução no computador.
- Placas **ESP32** montadas e alimentadas na mesma rede Wi-Fi do computador (`MERCUSYS_7E02`).
- Framework **ESP-IDF v5.x** configurado (para compilar e gravar os firmwares).

### 2. Subir o Servidor (Mosquitto + Home Assistant)
No terminal desta pasta (`Projeto Final`):
```powershell
docker compose up -d
```

Verifique se os dois contêineres estão ativos:
```powershell
docker compose ps
```

### 3. Configurar a Integração MQTT no Home Assistant
1. Abra o navegador em: [http://localhost:8123](http://localhost:8123)
2. Crie o primeiro usuário de administrador.
3. Vá em **Configurações ➔ Dispositivos e Serviços ➔ Adicionar Integração ➔ MQTT**.
4. Preencha os campos da conexão:
   - **Broker:** `mosquitto` (ou `localhost` se acessado fora da rede docker)
   - **Porta:** `1883`
   - **Usuário e Senha:** *(deixar em branco)*
5. Conclua a integração. Todas as entidades (`switch.bat_sinal`, `binary_sensor.node_a_bat_button`, `binary_sensor.node_b_bat_sinal`), o painel da Batcaverna e as automações serão carregados automaticamente a partir dos arquivos YAML mapeados no volume `/config`.

### 4. Gravação dos Nós ESP32
Caso precise regravar as placas com o novo IP do notebook:

* **Node A (Bat-Button):**
  ```bash
  cd Bat_botao
  idf.py menuconfig   # Configure SSID, Senha e Broker IP na aba "Bat-Button Configuration"
  idf.py -p COMx flash monitor
  ```

* **Node B (Bat-Sinal):**
  ```bash
  cd Bat_sinal
  idf.py menuconfig   # Configure SSID, Senha e Broker IP
  idf.py -p COMx flash monitor
  ```

---

## 📋 Recursos e Funcionalidades

- **Acionamento Bidirecional:** O Bat-Sinal pode ser ligado e desligado tanto pelo botão físico (Node A) quanto pelo interruptor virtual no Lovelace. O estado é sincronizado instantaneamente em ambos.
- **Persistência com Retain:** Mensagens de estado publicadas com `retain = true` garantem que o Home Assistant apresente o estado real mesmo após reiniciar.
- **Monitoramento de Saúde (LWT e Heartbeat):**
  - Cada nó envia um JSON de heartbeat a cada 30 segundos.
  - O Home Assistant expira a conectividade (`expire_after: 90s`) se perder 3 heartbeats.
  - Caso o nó seja desconectado abruptamente, o broker publica a mensagem de **Last Will and Testament (LWT)** marcando o nó imediatamente como `OFFLINE`.
- **Automação 1 (Segurança):** Apaga o refletor do Bat-Sinal automaticamente após 30 segundos de funcionamento contínuo.
- **Automação 2 (Alertas Críticos):**
  - Dispara notificação persistente quando o acionamento é de origem física (botão do Comissário Gordon via tópico `origem`).
  - Dispara notificação persistente quando qualquer um dos nós fica offline ou indisponível.

---

## 📄 Relatório Técnico Completo

Para uma descrição aprofundada dos diagramas de circuito, código-fonte comentado em ESP-IDF, contratos MQTT, arquitetura de contêineres e resultados de testes em bancada, consulte o arquivo:
👉 [**relatorio.md**](relatorio.md)
