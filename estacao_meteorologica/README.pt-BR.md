# 🌦️ Mini Estação Meteorológica com Arduino

[🇺🇸 English](README.md) | 🇧🇷 Português

![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-Arduino-00599C?logo=cplusplus&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> 🥉 **3º lugar no 13º Circuito de Ciências das Escolas Públicas do Distrito Federal (2024)**

## 📖 Sobre o projeto

Estação meteorológica compacta e de baixo custo, criada para a pesquisa **"Os impactos da arborização urbana no conforto térmico do Paranoá e entorno"**, do Centro Educacional 01 do Itapoã, desenvolvida por uma equipe de estudantes com orientação de professores.

**Pergunta da pesquisa:** como a falta de arborização afeta o conforto térmico no Paranoá e no Itapoã?

**Meu papel:** desenvolvi o sistema de medição com Arduino.

![Protótipo em uma caixa de madeira](images/prototipo.jpg)

## 🗓️ Linha do tempo

| Quando | O que aconteceu |
|---|---|
| Agosto de 2024 | Equipamento em funcionamento e medições em campo (30/08) |
| 2024 | 3º lugar no 13º Circuito de Ciências |
| Janeiro de 2025 | Primeira publicação no GitHub |
| Dezembro de 2026 | Reorganização do repositório, novo diagrama e reconstrução do trecho do LCD |

## 📊 Resultados em campo

Os locais foram escolhidos por imagens de satélite e observação da vegetação. Com o equipamento, medimos seis pontos:

![Temperatura e umidade nos seis pontos](images/medicoes.png)

| Ponto | Local | Temperatura | Umidade |
|---|---|---|---|
| 1 | Itapoã, área urbana | 28 °C | 45% |
| 2 | Floresta dos Pinheiros | 24 °C | 50% |
| 3 | Parque Ecológico Vivencial do Paranoá | 24 °C | 49% |
| 4 | Área desmatada ao lado do Paranoá Parque | 28 °C | 43% |
| 5 | Paranoá Parque | 28 °C | 41% |
| 6 | Paranoá, Quadra 25 | 30 °C | 40% |

Os dois locais arborizados ficaram de **4 a 6 °C mais frescos** e com umidade **4 a 10 pontos percentuais maior** que os demais. Como solução, o trabalho propôs o replantio de árvores nativas do Cerrado.

## ⚙️ Como funciona

1. O LCD mostra o nome da escola e depois "Iniciando...".
2. A cada 5 segundos, o sensor **DHT22** mede temperatura e umidade.
3. O LCD exibe a temperatura em cima e a umidade embaixo.
4. Os dados também vão para o monitor serial e, por **Bluetooth (HC-05)**, para o celular.

| LED (pino) | Significado |
|---|---|
| 6 | Aguardando a primeira medição |
| 13 | Pisca a cada tentativa de leitura |
| 5 | Primeira medição concluída |

<img src="images/app-bluetooth.jpg" alt="Leituras no aplicativo Android" width="260">

## 🧰 Componentes

- Arduino UNO
- Sensor DHT22
- Módulo Bluetooth HC-05
- Display LCD 16x2 com adaptador I2C
- LEDs, resistores, protoboard e jumpers

## 🔌 Circuito

![Diagrama de ligações](images/circuito.png)

| Componente | Pino do Arduino |
|---|---|
| DHT22 (dados) | 2 |
| HC-05 TXD | 10 |
| HC-05 RXD (com divisor de tensão) | 11 |
| LCD SDA / SCL | A4 / A5 |
| LEDs | 13, 6 e 5 |

> O diagrama foi redesenhado em 2026 para corresponder ao código. O trecho do LCD no código também foi reconstruído em 2026, a partir do comportamento do equipamento original.

## 🚀 Como reproduzir

1. Instale a [Arduino IDE](https://www.arduino.cc/en/software).
2. Instale as [bibliotecas](docs/bibliotecas.md).
3. Abra `estacao_meteorologica/estacao_meteorologica.ino`.
4. Selecione a placa **Arduino UNO** e a porta, e envie o código.
5. Abra o monitor serial em **9600 baud**.
6. No Android, pareie o HC-05 e abra o app **"DHT11 with Bluetooth"**.

## 📁 Estrutura

```
├── estacao_meteorologica/
│   └── estacao_meteorologica.ino
├── docs/
│   └── bibliotecas.md
├── images/
├── LICENSE
├── README.md
└── README.pt-BR.md
```

## 🔭 Próximos passos

- [ ] Registrar automaticamente o histórico das medições

## 📰 Na mídia

- [Invivo/Fiocruz sobre projetos do Circuito de Ciências](https://www.invivo.fiocruz.br/cienciaetecnologia/circuito-de-ciencias-8/)

## 👤 Autor

**Adalberto dos Santos Silva** · [GitHub](https://github.com/Ad4lberto)

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).
