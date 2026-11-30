# WaterInBox.esp32

Status: Projeto finalizado.

Repositório dedicado aos arquivos do projeto WaterInBox, desenvolvido e finalizado na disciplina de Performance em Sistemas Ciberfísicos do curso de Engenharia de Software da Pontifícia Universidade Católica do Paraná (PUCPR), sob orientação do Prof. Fabio Garcez Bettio no primeiro semestre de 2026.

## Sobre o Projeto

O WaterInBox é um sistema ciberfísico de monitoramento para caixas d'água criado para evitar o desperdício causado por vazamentos silenciosos. Construído sobre o microcontrolador ESP32, o dispositivo acompanha continuamente a entrada e a saída de água, além do nível do reservatório, combinando atuação automática de segurança com controle e visualização em tempo real por meio de uma interface web embarcada.

## Funcionalidades

### Monitoramento de Entrada, Saída e Nível com ESP32

- Medição contínua da vazão de entrada e de saída por meio de sensores de fluxo conectados a interrupções de hardware nos pinos GPIO 32 para entrada e GPIO 33 para saída.
- Aferição do nível da caixa d'água com sensor ultrassônico HC-SR04 conectado aos pinos GPIO 5 para Trigger e GPIO 18 para Echo, utilizando um pipeline de filtragem digital composto por coleta de múltiplas amostras, clusterização por moda, limitador de taxa, média móvel exponencial e histerese para estabilizar as leituras.
- Exibição local do nível percentual em um display LCD I2C 16x2 ligado ao barramento I2C nos pinos GPIO 26 e GPIO 27.

### Detecção de Fluxo Contínuo e Bloqueio Automático ou Manual

- Análise contínua do escoamento de saída para identificar fluxo prolongado característico de vazamento.
- Acionamento automático do bloqueio da passagem de água por meio de um módulo relé conectado ao pino GPIO 25 quando o fluxo contínuo ultrapassa o limite configurado pelo usuário, publicando imediatamente o novo estado da válvula.
- Possibilidade de realizar o bloqueio ou a abertura da válvula de forma manual diretamente pelo dashboard web.

### Integração com Dashboard Web em Tempo Real

- Interface web hospedada no próprio ESP32 via `ESPAsyncWebServer` e sistema de arquivos `LittleFS`, acessível pelo endereço IP local obtido após a configuração inicial de rede pelo portal cativo do `WiFiManager` na rede `WaterInBox_Config`.
- Comunicação em tempo real via protocolo MQTT utilizando o broker `broker.hivemq.com`, atualizando indicadores e gráficos de nível, entrada e saída em Chart.js nos tópicos `cps/caixa/nivel`, `cps/caixa/fluxo_entrada`, `cps/caixa/fluxo` e `cps/caixa/valvula`.
- Persistência periódica e sob demanda do histórico de consumo na memória Flash, no arquivo `/historico.json`, com visualização por tempo real, dia, semana e mês.
- Aba de diagnóstico e performance do ESP32, servida na rota `/performance.json`, exibindo memória RAM livre (heap), uso de Flash, frequência da CPU, intensidade do sinal Wi-Fi (RSSI), margem de stack do FreeRTOS e tempos de execução das rotinas em microssegundos.
- Exportação de relatório de diagnóstico e logs pela rota `/logs.txt`, gravação imediata na Flash por `/salvar_agora` e redefinição de credenciais Wi-Fi por `/reset_wifi`.

## Arquitetura e Tecnologias

- **Hardware**: ESP32 na placa `esp32dev`, dois sensores de fluxo de água, sensor ultrassônico HC-SR04, módulo relé para controle de válvula e display LCD I2C 16x2.
- **Firmware**: C++ com framework Arduino gerenciado pelo PlatformIO e configurado em `platformio.ini`.
- **Sistema Operacional e Concorrência**: FreeRTOS com tasks distribuídas entre os dois núcleos do ESP32, divididas em `TaskSensores`, `TaskPersistencia`, `TaskRede` e `TaskDisplay`, sincronização por mutex via `mutexVolume`, sincronização horária via NTP e gerenciamento de energia com Light Sleep usando `esp_pm`.
- **Bibliotecas Principais**: `PubSubClient`, `ArduinoJson`, `WiFiManager`, `ESPAsyncWebServer`, `AsyncTCP`, `LittleFS` e `LiquidCrystal_I2C`.
- **Frontend**: HTML5, CSS3, JavaScript, Chart.js, Lucide Icons e cliente MQTT via WebSocket.

## Estrutura do Repositório

- `src/main.cpp`: firmware principal do ESP32, configuração de pinos, filtragem DSP do ultrassom, detecção de vazamento, servidor HTTP, cliente MQTT e tasks do FreeRTOS.
- `data/index.html`, `data/script.js`, `data/style.css`: arquivos da interface web embarcados no `LittleFS`.
- `platformio.ini`: configuração do ambiente PlatformIO, placa alvo `esp32dev`, sistema de arquivos `littlefs` e dependências.

## Compilação e Upload

Com o PlatformIO instalado via extensão no VS Code ou CLI `pio`, execute os comandos abaixo na raiz do repositório:

1. Compilar e enviar o firmware para o ESP32:

```bash
pio run --target upload
```

2. Enviar os arquivos do dashboard web para o sistema de arquivos LittleFS do ESP32:

```bash
pio run --target uploadfs
```

3. Acompanhar a saída serial a 115200 bps para visualizar o endereço IP atribuído ao dispositivo:

```bash
pio device monitor
```

Na primeira inicialização, conecte-se à rede Wi-Fi `WaterInBox_Config` com senha `12345678` para configurar as credenciais da rede local.

## Integrantes

- Daniel de Castro Felix
- Gabriel Teodoro da Silva
- Gianluca Capote
- Mateus Canatto Campos
- Murilo Caxambu Monteiro
