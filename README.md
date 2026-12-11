# Monitoramento Inteligente de Salas de Escritório (IoT)

Sistema de monitoramento ambiental e de ocupação para salas de escritório utilizando **ESP32 LoRa (Heltec)**, sensores de temperatura/umidade (**DHT11/DHT22**), controle de acesso por **RFID (RC522)** e dashboard em nuvem via **Node-RED**.

## Arquitetura do Sistema

1. **Nó Externo (ESP LoRa Transmissor)**
   - Mede a **temperatura externa** através do sensor DHT.
   - Envia periodicamente os dados de temperatura via rádio **LoRa (915 MHz)** para os nós localizados dentro das salas de escritório.

2. **Nós Internos — Salas de Escritório (ESP LoRa Receptor + RFID + Sensor Interno)**
   - Recebem a **temperatura externa** enviada pelo ESP LoRa externo.
   - Medem a **temperatura interna** da sala.
   - Controlam a entrada e saída de pessoas via leitura de crachás **RFID (MFRC522)**, armazenando os UIDs presentes em uma lista dinâmica em memória e exibindo continuamente no **Monitor Serial** a quantidade atual de pessoas na sala.
   - Enviam para a **nuvem** os dados consolidados da sala:
     - Quantidade de pessoas na sala
     - Temperatura externa
     - Temperatura interna

3. **Nuvem e Interface (Node-RED)**
   - Recebe e armazena o histórico de ocupação e temperaturas de cada sala.
   - Disponibiliza uma interface gráfica construída em **Node-RED** para visualização em tempo real.

## Estrutura do Repositório

### Firmwares Integrados (Prototipagem Final)

Na raiz do repositório encontram-se os códigos completos e integrados de cada nó:

- [`esp-externo.cpp`](./esp-externo.cpp): Firmware do nó externo. Realiza leituras periódicas do sensor DHT11/DHT22 (pino 19), transmite pacotes contínuos com dados meteorológicos via LoRa (915 MHz) e exibe o status no display OLED onboard da placa Heltec ESP32.
- [`esp-interno.cpp`](./esp-interno.cpp): Firmware do nó interno. Realiza:
  - Arquitetura **Dual-SPI por Hardware** (ESP32-S3): controlador `HSPI` exclusivo para o RFID RC522 (pinos 47, 4, 48, 33 e RST no pino 21) via biblioteca `MFRC522v2`, permitindo coexistência perfeita e sem colisões com o rádio LoRa SX1262 (que utiliza o `FSPI` nativo da Heltec);
  - Controle de ocupação por crachá RFID RC522 (idêntico à lógica de `modularizacao/cracha-rfid.cpp`), gerenciando entradas e saídas de pessoas na sala;
  - Medição de temperatura/umidade interna com sensor DHT (pino 34);
  - Recepção contínua da temperatura externa transmitida via rádio LoRa (915 MHz);
  - Cálculo inteligente da **temperatura ideal para o ar-condicionado** considerando carga térmica humana, temperatura externa e padrões de ergonomia (NR-17);
  - Comunicação **MQTT via PubSubClient** (com chave configurável `#define USAR_WIFI_MQTT`; use `false` para testes em bancada sem bloqueio) publicando:
    * `sala/pessoas`: Contagem atual de ocupantes da sala;
    * `sala/temperatura_indicada`: Temperatura recomendada para o ar-condicionado;
    * `sala/temperatura_interna`: Temperatura medida no ambiente interno;
    * `sala/temperatura_externa`: Temperatura do nó externo recebida por LoRa;
    * `sala/telemetria`: Payload consolidado em formato JSON para dashboard Node-RED.
  - Exibição de todas as informações em tempo real no display OLED Heltec (128x64) e Monitor Serial.

### Bibliotecas Necessárias no Arduino IDE

1. **Heltec ESP32 Dev-Boards** (Board package oficial Heltec)
2. **MFRC522v2** (por *GithubCommunity / miguelbalboa* — instale a versão v2 pelo Gerenciador de Bibliotecas)
3. **DHT sensor library** (por *Adafruit*) + **Adafruit Unified Sensor**
4. **PubSubClient** (por *Nick O'Leary*)

### Atualização Remota de Firmware (OTA)

O nó interno se atualiza pela internet a partir das Releases deste repositório ([`atualizacao-remota.h`](./atualizacao-remota.h)). O nó externo não tem Wi-Fi e continua sendo gravado por USB.

**Primeira gravação (USB):** coloque `atualizacao-remota.h` na mesma pasta do sketch, preencha `WIFI_SSID`/`WIFI_PASSWORD`, escolha um *Partition Scheme* com duas partições de aplicação (OTA) e grave. A placa guarda as credenciais.

**Publicar uma versão:**

1. Aumente `FIRMWARE_VERSAO` (ex.: `1.1.0`) e deixe `WIFI_SSID`/`WIFI_PASSWORD` vazios (`""`), pois o `.bin` é público.
2. No Arduino IDE: *Sketch > Exportar Binário Compilado*. Renomeie o `.ino.bin` (não o `merged` nem o `bootloader`) para `firmware-interno.bin`.
3. Crie `versao.txt` contendo só `1.1.0`.
4. Crie a Release com a tag `v1.1.0`, anexe os dois arquivos e marque-a como *latest*.

**Atualizar:** publique `atualizar` em `sala/ota/comando` (sem *retain*), por exemplo com um botão do Node-RED. Acompanhe em `sala/ota/status`.

**Segurança e confiabilidade:** HTTPS com certificado validado e URL fixa; só aceita versão maior; o firmware antigo permanece até o novo ser gravado; a ocupação da sala é preservada; sem MQTT estável em 3 minutos, o bootloader volta à versão anterior (requer bootloader com rollback habilitado).

### Módulos Separados (Base)

A pasta [`modularizacao/`](./modularizacao) contém os módulos base utilizados individualmente nos testes de bancada:

- [`comunicacao-lora-transmissor.cpp`](./modularizacao/comunicacao-lora-transmissor.cpp): Envio de pacotes via LoRa (915 MHz) na placa Heltec ESP32.
- [`comunicacao-lora-receptor.cpp`](./modularizacao/comunicacao-lora-receptor.cpp): Recepção de pacotes via LoRa (915 MHz).
- [`cracha-rfid.cpp`](./modularizacao/cracha-rfid.cpp): Leitura de tags RFID via SPI (MFRC522), controle dinâmico de entrada/saída de pessoas na sala e impressão periódica da lotação no Monitor Serial (`115200 bps`).
- [`sensor-temp-umidade.cpp`](./modularizacao/sensor-temp-umidade.cpp): Leitura de temperatura e umidade com o sensor DHT11/DHT22.

---

## Como Montar o Projeto do Zero

Este guia descreve todo o processo de replicação do sistema, desde a fabricação da placa de circuito impresso (PCB) e montagem física até a gravação dos firmwares, impressão da casca 3D e visualização dos dados no Node-RED.

### 1. Desenvolvimento e Fabricação da PCB (Nó Interno)

Os arquivos do esquemático e da PCB de face simples (camada `F.Cu`) do **Nó Interno** estão na pasta [`pcb-e-casca3d/`](./pcb-e-casca3d). A placa integra a **Heltec WiFi LoRa 32 V3**, o leitor **RFID RC522**, o sensor **DHT11** e o resistor de pull-up.

#### 1.1. Abrir o projeto e gerar a imagem/PDF no KiCad

> **Atalho:** os PDFs prontos das trilhas ([`projetoiotGALG-F_Cu.pdf`](./pcb-e-casca3d/projetoiotGALG-F_Cu.pdf)) e do contorno de corte ([`projetoiotGALG-Edge_Cuts.pdf`](./pcb-e-casca3d/projetoiotGALG-Edge_Cuts.pdf)) já estão disponíveis em [`pcb-e-casca3d/`](./pcb-e-casca3d). Caso queira modificá-los ou gerá-los novamente:

1. Abra o arquivo [`pcb-e-casca3d/projetoiotGALG.kicad_pro`](./pcb-e-casca3d/projetoiotGALG.kicad_pro) no **KiCad**.
2. Revise o esquemático (`projetoiotGALG.kicad_sch`) e abra o **Editor de PCI** (`projetoiotGALG.kicad_pcb`).
3. No Editor de PCI, acesse **Arquivo > Plotar...** (*File > Plot...*):
   - **Formato de plotagem:** `PDF` (ou `SVG`, se preferir editar antes de imprimir).
   - **Camadas incluídas:** selecione `F.Cu` (trilhas de cobre) e `Edge.Cuts` (contorno da placa).
   - **Escala:** `1:1` (100% — tamanho real).
   - **Cor:** selecione **Preto e branco** (*Black and white*) para garantir máximo contraste.
   - **Espelhamento:** marque **Plotar espelhado** (*Mirrored plot*) se for transferir as trilhas pelo método térmico (como o desenho está em `F.Cu`, ao virar o papel sobre o cobre o layout precisa ficar na orientação correta da soldagem).
4. Clique em **Plotar** para gerar o arquivo final.

#### 1.2. Impressão em papel fotográfico e transferência térmica

1. Imprima o PDF gerado em **papel fotográfico glossy** (ou papel couchê) utilizando obrigatoriamente uma **impressora a laser** (impressoras a jato de tinta não funcionam para transferência térmica).
2. Nas configurações da impressora:
   - Defina a escala como **100% / Tamanho real** (desmarque *"Ajustar à página"* para não distorcer o espaçamento dos pinos).
   - Configure a qualidade/densidade de toner no **máximo** e desative o modo econômico.
3. **Preparo da placa cobreada:** corte a placa de fenolite ou fibra de vidro no tamanho do contorno (`Edge.Cuts`), lixe suavemente o cobre com lixa d'água fina (ou esponja abrasiva) até ficar brilhante e limpe bem com álcool isopropílico para remover gordura.
4. **Transferência do toner:** posicione a face impressa do papel fotográfico em contato direto com o cobre e aplique calor e pressão uniformes com um **ferro de passar roupas** (temperatura alta, sem vapor) ou laminadora por alguns minutos, insistindo nas bordas e trilhas finas.
5. **Remoção do papel:** deixe a placa esfriar levemente, mergulhe-a em água morna com um pouco de detergente por alguns minutos e remova o papel cuidadosamente esfregando com os dedos até restar apenas o toner preto aderido ao cobre. Se alguma trilha falhar, retoque com caneta permanente de ponta fina.
6. **Corrosão e acabamento:**
   - Mergulhe a placa em solução de **percloreto de ferro** (em recipiente plástico e local ventilado, usando luvas), agitando suavemente até todo o cobre exposto desaparecer.
   - Lave a placa em água corrente e remova o toner restante com acetona ou álcool isopropílico.
   - Faça a furação dos pads com broca fina (ex.: `0,8 mm` a `1,0 mm`) e solde os conectores (barras de pinos fêmea para encaixar a Heltec e o RC522, além do DHT11 e do resistor).

> [!WARNING]
> **Atenção — Erro de mapeamento no esquemático/footprint da PCB e adaptação física (jumper):**
> Na versão atual do projeto no KiCad, o mapeamento de pinos entre o esquemático e o footprint da Heltec estava incorreto e acabou ligando a **`GPIO 26`** ao pino **`MISO`** do leitor RFID RC522.
> Caso fabrique a placa diretamente a partir dos arquivos atuais sem corrigir o layout no KiCad, será necessário fazer a mesma adaptação física feita no protótipo:
> 1. **Serrar/interromper a trilha de cobre** que liga a `GPIO 26` ao pino `MISO` do RFID;
> 2. **Puxar um fio (jumper)** soldado da **`GPIO 4`** da Heltec diretamente até o pino **`MISO`** do leitor RFID (compatível com `#define MISO_PIN 4` em [`esp-interno.cpp`](./esp-interno.cpp)).
>
> ![Adaptação física na PCB: corte da trilha da GPIO 26 e jumper da GPIO 4 para o MISO do RFID](./pcb-e-casca3d/gambiarra.jpg)

---

### 2. Montagem do Nó Externo na Protoboard (ESP32 LoRa + DHT11)

O **Nó Externo** é montado em uma **protoboard** utilizando uma segunda placa **Heltec WiFi LoRa 32 V3** e um sensor **DHT11**.

1. Siga o passo a passo de ligação do sensor DHT11 no tutorial do Eletrogate:
   👉 **[Sensores DHT11 e DHT22 — Blog Eletrogate](https://blog.eletrogate.com/sensores-dht11-dht22/)**
2. Encaixe a placa Heltec WiFi LoRa 32 V3 e o sensor DHT11 na protoboard, adaptando as conexões do tutorial para os pinos corretos do firmware [`esp-externo.cpp`](./esp-externo.cpp):
   - **VCC (alimentação do DHT11):** conectar ao pino `3V3` da Heltec.
   - **GND:** conectar ao pino `GND` da Heltec.
   - **DATA (sinal do DHT11):** conectar ao pino **`GPIO 19`** da Heltec (`#define DHTPIN 19` no código).
   - *Observação:* se estiver usando o componente DHT11 avulso (4 pinos), adicione o resistor de pull-up de `10 kΩ` entre `VCC` e `DATA` conforme mostrado no tutorial. Se estiver usando o módulo DHT11 de 3 pinos (com placa integrada), o resistor já vem embutido.
3. **Importante:** conecte sempre a **antena LoRa (915 MHz)** no conector da placa antes de ligá-la na USB ou bateria, para evitar danos ao rádio SX1262.

---

### 3. Gravação dos Firmwares nas Placas (Arduino IDE)

Antes de gravar, certifique-se de instalar no **Arduino IDE** o pacote de placas **Heltec ESP32 Dev-Boards** e todas as bibliotecas listadas em [Bibliotecas Necessárias no Arduino IDE](#bibliotecas-necessárias-no-arduino-ide).

#### 3.1. Gravando o Nó Externo (`esp-externo.cpp`)

1. No Arduino IDE, crie um novo sketch (ex.: `esp_externo`) e substitua o conteúdo pelo código de [`esp-externo.cpp`](./esp-externo.cpp).
2. Conecte a placa Heltec externa via cabo USB ao computador.
3. Em **Ferramentas > Placa**, selecione **WiFi LoRa 32(V3)** (da família Heltec ESP32) e selecione a **Porta COM** correspondente.
4. Clique em **Carregar (Upload)**.
5. Abra o **Monitor Serial** em `115200 bps` e verifique se a temperatura do DHT11 (pino 19) está sendo lida e transmitida em pacotes LoRa (915 MHz).

#### 3.2. Gravando o Nó Interno (`esp-interno.cpp`)

1. Crie um novo sketch no Arduino IDE (ex.: `esp_interno`), copie o código de [`esp-interno.cpp`](./esp-interno.cpp) para o `.ino` e copie o arquivo [`atualizacao-remota.h`](./atualizacao-remota.h) para a **mesma pasta** do sketch.
2. No início do código, verifique/edite as configurações de rede:
   - Mantenha `#define USAR_WIFI_MQTT true`.
   - Preencha `WIFI_SSID` e `WIFI_PASSWORD` com os dados da sua rede Wi-Fi 2,4 GHz.
   - O broker já vem configurado como `broker.hivemq.com` na porta `1883`.
3. Em **Ferramentas**:
   - **Placa:** `WiFi LoRa 32(V3)`
   - **Partition Scheme:** escolha um esquema com suporte a duas partições OTA (ex.: *Default 4MB with spiffs* ou *Minimal SPIFFS*).
   - **Porta:** selecione a porta COM da placa interna.
4. Conecte a antena LoRa, clique em **Carregar (Upload)** e abra o **Monitor Serial** em `115200 bps` para confirmar:
   - Diagnóstico do RC522 (`0x91` ou `0x92` indica comunicação SPI OK);
   - Recepção da temperatura externa via LoRa;
   - Conexão ao Wi-Fi e ao broker MQTT (`[MQTT] Conectado ao broker com sucesso!`).

---

### 4. Impressão 3D da Casca (Case do Nó Interno)

Os modelos 3D da caixa protetora (base e tampa) estão na pasta [`pcb-e-casca3d/`](./pcb-e-casca3d):

![Modelagem 3D da casca do nó interno](./pcb-e-casca3d/casca-3d.jpg)

- **Arquivos STL (para fatiar em qualquer impressora):** [`base.stl`](./pcb-e-casca3d/base.stl) e [`topo.stl`](./pcb-e-casca3d/topo.stl).
- **Projetos 3MF (UltiMaker Cura):** `base-iot-casca.3mf`, `topo-iot-casca.3mf`, `base-fatiada.3mf` e `topo-fatiado.3mf`.
- **G-codes de referência já fatiados:** `CFFFP_base.gcode` e `topo.gcode` (gerados no Cura 5.14.0 com altura de camada `0,15 mm`, primeira camada `0,3 mm`, bico a `250 °C` e mesa a `100 °C` — perfil ABS/PETG).

#### Passo a passo para impressão

1. Abra o **UltiMaker Cura** (ou outro fatiador compatível com sua impressora 3D).
2. Importe [`base.stl`](./pcb-e-casca3d/base.stl) e [`topo.stl`](./pcb-e-casca3d/topo.stl) posicionando as faces planas externas apoiadas na mesa de impressão.
3. Configure os parâmetros recomendados para sua impressora e filamento:
   - **Altura de camada:** `0,15 mm` a `0,20 mm` (primeira camada `0,30 mm`).
   - **Preenchimento (Infill):** `15%` a `20%`.
   - **Temperaturas:** ajuste conforme o filamento utilizado (ex.: **PLA** ~200 °C bico / 60 °C mesa; **ABS** ~240–250 °C bico / 100 °C mesa).
   - **Suportes:** habilite apenas se o fatiador indicar necessidade nos recortes dos conectores/display.
4. Fatie os arquivos, salve os `.gcode` no cartão SD/pendrive da impressora e imprima a base e o topo.
5. Após a impressão, remova eventuais rebarbas/suportes, encaixe a PCB montada na **base** alinhando o display OLED, o leitor RFID e a abertura USB, e feche com a peça **topo**.

---

### 5. Configuração do Node-RED e Recebimento dos Dados

Para visualizar as leituras em tempo real no computador e controlar atualizações OTA, utilize o fluxo pronto em [`fluxo-nodered.json`](./fluxo-nodered.json).

#### 5.1. Instalar e iniciar o Node-RED

1. Com o **Node.js** instalado no computador, instale o Node-RED (caso ainda não tenha):
   ```bash
   npm install -g --unsafe-perm node-red
   ```
2. Inicie o servidor executando:
   ```bash
   node-red
   ```
3. Abra o navegador e acesse **`http://localhost:1880`**.

#### 5.2. Instalar os pacotes necessários no Node-RED

1. No canto superior direito do Node-RED, clique no menu **☰** > **Manage palette** (*Gerenciar paleta*).
2. Na aba **Install**, pesquise e instale:
   - `@flowfuse/node-red-dashboard` *(obrigatório para os medidores, gráficos e botão OTA do dashboard)*
   - `node-red-node-mysql` *(opcional, usado caso queira gravar o histórico em um banco MySQL local)*

#### 5.3. Importar o fluxo JSON do projeto

1. No Node-RED, clique no menu **☰** (canto superior direito) > **Import** (ou pressione `Ctrl + I`).
2. Clique em **select a file to import** e selecione o arquivo [`fluxo-nodered.json`](./fluxo-nodered.json) deste repositório *(ou abra o arquivo, copie todo o conteúdo JSON e cole na caixa de texto)*.
3. Clique em **Import** para carregar a aba **Fluxo 3** com todos os nós MQTT, Debug, Dashboard e OTA.
4. Clique no botão vermelho **Deploy** (canto superior direito) para ativar o fluxo.

#### 5.4. Visualizar os dados chegando no computador

- **Conexão MQTT:** todos os nós `mqtt in` já vêm configurados para o broker público **`broker.hivemq.com`** na porta **`1883`**, escutando automaticamente os tópicos publicados pelo `esp-interno.cpp`:
  - `sala/pessoas`
  - `sala/temperatura_interna`
  - `sala/temperatura_externa`
  - `sala/temperatura_indicada`
  - `sala/telemetria`
  - `sala/ota/status`
- **Aba Debug:** com o ESP interno conectado ao Wi-Fi/MQTT, abra a aba **Debug** (ícone do inseto na barra lateral direita do Node-RED) para ver cada mensagem chegando em tempo real no computador.
- **Dashboard Web:** acesse **`http://localhost:1880/dashboard/page1`** no navegador para acompanhar os medidores de temperatura (interna, externa e ideal), a quantidade de pessoas na sala, o gráfico de evolução térmica e o botão **Atualizar firmware** (OTA).

> **Sobre o nó MySQL (opcional):** o fluxo inclui um nó `mysql` configurado para gravar os pacotes de `sala/telemetria` no banco local `iot_sala` (`127.0.0.1:3306`). Se você não for usar banco de dados local, o dashboard e a aba Debug funcionam normalmente sem ele (basta ignorar o aviso de conexão ou remover/desativar o nó `mysql`). Caso queira ativá-lo, configure usuário/senha no nó e crie a tabela abaixo no MySQL:
> ```sql
> CREATE DATABASE IF NOT EXISTS iot_sala;
> USE iot_sala;
> CREATE TABLE IF NOT EXISTS registros_sala (
>     id INT AUTO_INCREMENT PRIMARY KEY,
>     pessoas INT NOT NULL,
>     temp_interna FLOAT NOT NULL,
>     temp_externa FLOAT NOT NULL,
>     temp_indicada FLOAT NOT NULL,
>     criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP
> );
> ```
