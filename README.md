# RSSF para irrigação de precisão com MQTT

Projeto final de Redes de Computadores (UFU, Campus Monte Carmelo, Sistemas de Informação)
Implementação no Cisco Packet Tracer de uma Rede de Sensores Sem Fio (RSSF) para irrigação agrícola.

Quatro nós de campo (um por talhão) publicam umidade do solo, temperatura e umidade do ar via MQTT sobre Wi-Fi no Cisco Packet Tracer. Um gateway (sink) assina `fazenda/#`, registra o histórico e aciona a válvula de cada talhão com histerese: abre abaixo de 30% e fecha a 55% (ou após 10 ciclos abertos). A energia dos nós é estimada por um modelo analítico para cinco intervalos de envio (10 a 900 s).

## Topologia

4 nós SBC-PT (Wi-Fi, SSID `fazenda`) → Access Point → switch → broker MQTT (192.168.10.10) e gateway (192.168.10.20). Sub-rede 192.168.10.0/24.

## Resultado principal

Do intervalo de 10 s para 900 s, o consumo estimado cai de 1074,9 J/dia para 17,6 J/dia (cerca de 61 vezes), e a autonomia estimada sobe de 25 para 1536 dias, ao custo de um atraso de detecção de até 900 s.

## Limitações

Energia modelada, não medida; leituras de solo sintéticas; Wi-Fi no lugar de 802.15.4 ou LoRa; MQTT com QoS 0, sem TLS.

## Como executar

Abra o `.pkt` no Cisco Packet Tracer, ative o broker no SBC-PT correspondente, inicie os nós e o gateway e acompanhe o console do gateway (`LOG`, `IRRIGAR`, `PARAR`). O intervalo muda em `INTERVALO_S`, nos nós e no gateway.
