# Log de Calibração e Alterações — ESP 04

**Projeto:** Medidor Monofásico Inteligente (ESP32)  
**Pasta:** `medidor_monofasico_completo_final_esp_04/`  
**Arquivo principal:** `medidor_monofasico_completo_final_esp_04.ino`  
**Wi-Fi AP:** `LAB_MED_ELET_04` (Canal `8`)

---

## Alteração #1 — Migração para `EmonLibESP32` (12 bits) e correções estruturais

**Data:** 2026-11-17  
**Motivo:** Atualizar o firmware legado (10 bits `EmonLib`) com todas as correções validadas nos ESPs 03 e 01, deixando a unidade pronta para calibração em bancada.

### O que foi aplicado
- Adicionados os arquivos locais `EmonLibESP32.h` e `EmonLibESP32.cpp`:
  - Resolução nativa de 12 bits no ADC do ESP32 (`0–4095`).
  - Pré-calibração de offset DC por 20 ms na inicialização.
  - Filtro passa-baixas simétrico (`LPF_ALPHA = 0.10`) em tensão e corrente.
  - Buffer circular `vRing[32]` para atraso fracionário estável mesmo com `PHASECAL <= 1.0`.
  - Proteção contra `NaN` e divisão por zero.
- Atualizado `medidor_monofasico_completo_final_esp_04.ino`:
  - Migração para `EnergyMonitorESP32`, medição de frequência 60 Hz com histerese, exibição de tensão mesmo sem carga, gravação condicional em NVS, limpeza do flag de interrupção do botão e telemetria serial.
  - Preservados `ssid = "LAB_MED_ELET_04"` e `wifi_channel = 8`.
- Pré-ajuste proporcional (4x da escala 10 bits original para 12 bits) como ponto de partida antes da calibração em bancada:
  - `V_CAL`: `229.5` -> `918.0`
  - `I_CAL`: `1.15` -> `4.6`
  - `PHASECAL`: `-4.9` -> `-4.9`

**Status:** Pronto para ajuste do trimpot (se necessário) e calibração em bancada (`V_CAL`, `I_CAL`, `PHASECAL`).

---

## Alteração #2 — Calibração final em bancada aprovada

**Data:** 2026-11-18  
**Trimpot ZMPT101B:** Ajustado no ponto médio (`~1300`, faixa `400–2200`).  
**Parâmetros finais (fonte externa 5 V vs calibrador):**
- `V_CAL = 537.2`
- `I_CAL = 4.79`
- `PHASECAL = -5.3`

**Resultado:** Leituras aprovadas em bancada.

---

## Alteração #3 — Backup, `analogReadMilliVolts()` e suavização EMA (pós-divisor 10k/10k)

**Data:** 2026-12-18  
**Backup salvo em:** `medidor_monofasico_completo_final_esp_04_backup_antes_ema_mv/`  
**Referência residencial registrada:** Tensão `200 V`, Corrente `3,17 A` (divisor resistivo `10 kΩ / 10 kΩ` no `GPIO 34`).  

### O que foi alterado
- `EmonLibESP32.cpp`: substituído `analogRead()` por `readCalibratedCounts()` baseado em `analogReadMilliVolts() * (ADC_COUNTS / 3300.0)` (calibração de fábrica eFuse do ESP32, mantendo a mesma escala interna `0–4095`).
- `medidor_monofasico_completo_final_esp_04.ino`: adicionada média móvel exponencial (`EMA_ALPHA = 0.30f`) em `V`, `I` e `P` com reset instantâneo em degraus `> 15%` (ou perda de sinal/carga) e recálculo consistente de `S`, `Q` e `FP` a partir dos valores filtrados.

### Resultado final aprovado (2026-12-18)
- `V_CAL = 551.0`
- `I_CAL = 4.70`
- `PHASECAL = -5.3`
- Leituras estáveis e aprovadas em bancada (`200 V`, `3,17 A`).
