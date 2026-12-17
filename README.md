# AirLog — Monitoramento de CO₂ em tempo real com ESP32

Dispositivo embarcado autônomo para monitoramento em tempo real de dióxido de carbono (CO₂), temperatura e umidade relativa em salas de aula, desenvolvido na FATEC Botucatu e publicado nos anais da **15ª Jornada Científica e Tecnológica da FATEC Botucatu (nov/2026)**.

## Hardware
- Microcontrolador ESP32
- Sensor fotoacústico Sensirion SCD40 (I²C)
- Display TFT ILI9341 (SPI)
- Gabinete modelado em 3D (Tinkercad) e impresso em PETG (Bambu Lab A1)

## Firmware
- Bibliotecas Adafruit_ILI9341 e SensirionI2cScd4x
- Temporização não bloqueante; leituras a cada 5 s
- Interface gráfica tipo gauge (400–2000 ppm) com faixas de alerta verde/amarela/vermelha

## Ensaio de campo
Em sala de aula da FATEC Botucatu (03/09/2026), o CO₂ subiu de 696 ppm (19h) para 1495 ppm (20h) com a porta fechada e caiu para 643 ppm (22h) após a abertura da porta, com taxa aparente de renovação do ar de ~0,76 h⁻¹ (estimativa exploratória).

## Autores
João Luís Buesso Filho e Ricardo Rall (FATEC Botucatu)
