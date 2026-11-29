# bigdata-tarea3-kafka-spark

# Procesamiento Batch y Streaming en Tiempo Real (Apache Kafka y PySpark)

Repositorio de la actividad de Big Data desarrollada en una máquina virtual Ubuntu (`vboxuser@BIGDATA`) conectada mediante PuTTY. Incluye el flujo de procesamiento en tiempo real con Apache Kafka y Spark Structured Streaming, junto con el procesamiento por lotes (`batch`).

## Arquitectura y componentes

- **ZooKeeper y Apache Kafka (`/opt/Kafka`):** Coordinación y broker de mensajería en `localhost:9092` utilizando el topic `sensor_data`.
- **`kafka_producer.py`:** Productor en Python que genera lecturas simuladas de sensores (`sensor_id`, `temperature`, `humidity`, `timestamp`) y las publica continuamente en `sensor_data`.
- **`spark_streaming_consumer.py`:** Consumidor en PySpark Structured Streaming que lee el stream desde Kafka y calcula promedios en tiempo real (`avg(temperature)` y `avg(humidity)`) por ventana de tiempo.
- **`tarea3.py`:** Script de procesamiento `batch` con PySpark para inspección de esquema, estadísticas descriptivas, filtrado y ordenamiento de datos.

## Pasos de ejecución

### 1. Iniciar ZooKeeper y Kafka
En terminales separadas dentro de la VM:

```bash
sudo /opt/Kafka/bin/zookeeper-server-start.sh /opt/Kafka/config/zookeeper.properties
