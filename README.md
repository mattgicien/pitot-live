# Sonde Pitot en direct

Dashboard web des mesures de la soufflerie (projet Sonde Pitot, CMI IMSAT).

Chaîne : sonde de Pitot + LM35 → ADS1115 → Raspberry Pi (`traitement.py`, `envoi.py`) → relais MQTT public (HiveMQ) → cette page (GitHub Pages).

Le Pi publie une mesure par seconde en JSON sur le sujet MQTT ; la page s'y abonne en WebSocket et affiche vitesse, ΔP, température, ρ, V0 et la courbe des 30 dernières secondes.
