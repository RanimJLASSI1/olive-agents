# 🫒 olive-agents

Mini-projet Big Data : un pipeline de streaming temps réel et des agents LLM
qui surveillent l'humidité du sol d'une oliveraie (6 parcelles, 24 capteurs).

## Fonctionnement

1. **Simulateur** (`simulator.py`) : envoie toutes les 10 minutes simulées une mesure
   par capteur dans le topic Kafka `soil-readings`. Scénario intégré : la parcelle P3
   se dessèche peu à peu et le capteur S18 (parcelle P5) tombe en panne (valeur 0.0).
2. **Spark Structured Streaming** (`stream_job.py`) : archive toutes les mesures en
   Parquet et calcule par fenêtre de 10 minutes et par parcelle l'humidité moyenne et
   minimale, publiées dans le topic `plot-status`.
3. **Couche sémantique** (`semantic.py`, `plots.json`, `forecast.json`) : donne un sens
   métier aux chiffres (variété, surface, plage d'humidité normale, vanne, pluie prévue)
   et classe chaque parcelle : `ok`, `dry`, `wet` ou `sensor_fault`.
4. **Agent de surveillance** (`agent_monitor.py`) : lorsqu'une parcelle change d'état,
   l'agent explique la situation à l'agriculteur et recommande une action. Les rapports
   sont envoyés dans le topic `agent-reports`. L'agent n'ouvre jamais une vanne :
   c'est l'agriculteur qui décide.
5. **Agent de questions-réponses** (`agent_qa.py`) : l'agriculteur interroge l'historique
   en langage naturel (ex. « Quelle parcelle était la plus sèche le 2026-07-01 ? »).

## Stack

Kafka 4.0 (mode KRaft) · Spark 3.5 · LangChain · Ollama (`qwen2.5:3b`) ·
Python 3.12 · Docker Compose

## Démarrage

```bash
docker compose up -d --build

# Télécharger le modèle LLM (une seule fois)
docker exec ollama ollama pull qwen2.5:3b

# Lancer le job Spark
docker exec -it spark spark-submit \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.3 /opt/work/stream_job.py

# Dans d'autres terminaux
docker exec -it python-tools python simulator.py
docker exec -it python-tools python agent_monitor.py
docker exec -it python-tools python agent_qa.py
```

## Tests

Trois scénarios (parcelle sèche, normale, capteur défaillant), sans Kafka ni Spark :

```bash
docker exec -it python-tools python tests/test_scenarios.py                  # avec Qwen
docker exec -it python-tools env FAKE_LLM=1 python tests/test_scenarios.py   # faux LLM
```
