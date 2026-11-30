# 🌐 Internet das Coisas (IoT) — 2026.2

Repositório central com atividades e projetos práticos de laboratório da disciplina de **Internet das Coisas (IoT)** do Instituto Federal da Paraíba (IFPB).

**Aluno:** Caio Lívio Leite Muniz Dantas  
**Colega de Bancada:** Rafael Berg Medeiros Miranda  
**Professor:** Dr. Alisson Vasconcelos de Brito  

---

## 🧠 Descrição Geral

Este repositório reúne a progressão prática realizada ao longo da disciplina, abrangendo microcontroladores ESP32, programação embarcada em C (ESP-IDF), protocolos de comunicação de rede (Wi-Fi, MQTT), gateways Linux embarcados, desenvolvimento web para IoT e integração com plataformas de automação em contêineres Docker.

O tema condutor de todos os projetos foi o sistema de acionamento do **Bat-Sinal do Departamento de Polícia de Gotham City (DPGC)**, evoluindo de uma comunicação ponto a ponto básica até uma central de automação industrializada.

---

## 📂 Estrutura de Projetos

| Projeto | Título | Foco / Tecnologias | Documentação |
|---|---|---|:---:|
| **Projeto 1** | [O Bat-Sinal de Gotham](Projeto%201/README.md) | Dois nós ESP32-S3 (Botão e Refletor LED) comunicando-se via MQTT local. | [README.md](Projeto%201/README.md) |
| **Projeto 2** | [O Servidor Central do DPGC](Projeto%202/relatorio.md) | Migração do broker para um Gateway Linux dedicado (Raspberry Pi) com auditoria. | [relatorio.md](Projeto%202/relatorio.md) |
| **Projeto 3** | [A Central de Inteligência de Gotham](Projeto%203/relatorio.md) | Camada em nuvem com Dashboard em React, backend Node.js e banco MySQL. | [relatorio.md](Projeto%203/relatorio.md) |
| **Projeto Final** | [A Central de Comando no Home Assistant](Projeto%20Final/README.md) | Docker Compose (Mosquitto + Home Assistant), automações táticas e Lovelace. | [relatorio.md](Projeto%20Final/relatorio.md) |

---

## 💻 Tecnologias e Ferramentas Utilizadas

* **Microcontroladores e Borda:** ESP32-S3, ESP32-C6 com framework **ESP-IDF (v5.x)** em linguagem C (FreeRTOS, `esp-mqtt`, Wi-Fi Station).
* **Linux Embarcado / Gateway:** Raspberry Pi (Raspberry Pi OS / Debian), utilitários `mosquitto` e `mosquitto-clients`.
* **Protocolo de Mensageria:** MQTT 3.1.1 / 5.0 (QoS, Retain, Last Will and Testament - LWT, Heartbeat).
* **Bancos de Dados:** MySQL (relacional) e SQLite nativo (séries temporais do Home Assistant).
* **Web & Nuvem:** Node.js, Express, Socket.IO, React, Vite.
* **Infraestrutura Servidora e Automação:** Docker, Docker Compose e **Home Assistant Core** (Dashboard Lovelace e automações orientadas a eventos).

---

## 📝 Autores

* **Caio Lívio Leite Muniz Dantas** ([@caiodantass](https://github.com/caiodantass))
* **Rafael Berg Medeiros Miranda** ([@RafaelBerg](https://github.com/RafaelBerg))
