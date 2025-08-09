# Data Engineering Project with Airflow and Kafka

This project sets up Apache Airflow and Apache Kafka using Astro CLI (running on Podman) for local development.

## Prerequisites

- [Astro CLI](https://docs.astronomer.io/astro/cli/get-started) installed
- [Podman](https://podman.io/getting-started/installation) installed and running

## Project Structure

```
data_eng/
├── .astro/                     # Astro CLI configuration (UI exposed via api-server)
├── .dockerignore               # Docker ignore rules for builds
├── .env                        # Optional local environment overrides
├── .gitignore                  # Git ignore rules
├── .venv/                      # Local Python virtual environment
├── airflow_settings.yaml       # Airflow connections, variables, pools
├── dags/                       # Your DAGs (empty by default)
├── docker-compose.override.yml # Kafka, Zookeeper, Kafka UI
├── Dockerfile                  # Astro Runtime base image
├── include/                    # Mounted into Airflow (kept empty by default)
├── packages.txt                # OS packages (empty by default, required by build)
├── plugins/                    # Airflow plugins (kept empty by default)
├── README.md                   # This file
└── requirements.txt            # Python dependencies
```

## Quick Start

```bash
astro dev start
```

- **Airflow UI**: http://localhost:8085
- **Kafka UI**: http://localhost:8084
- **Kafka Broker**: localhost:9092
- **Zookeeper**: localhost:2181
- **Postgres (Airflow metadata DB)**: localhost:5433

## Configuration

### Airflow Connections

The project includes pre-configured Kafka connections:

- `kafka_default`: For internal communication (kafka:29092)
- `kafka_local`: For external access (localhost:9092)

### Airflow Variables

- `kafka_bootstrap_servers`: kafka:29092
- `kafka_topic_prefix`: airflow_
- `kafka_consumer_group`: airflow_consumer_group

## Adding your own DAGs

Place your DAG files in `dags/`. They will be auto-detected and reloaded by Airflow while `astro dev start` is running.

## Development Workflow

### 1. Making Changes to DAGs

```bash
# DAGs are automatically reloaded when you save changes
# No need to restart Airflow
```

### 2. Adding New Dependencies

```bash
# Add packages to requirements.txt
# Then restart the Astro project
astro dev restart
```

### 3. Testing DAGs

```bash
# Test DAG syntax
astro dev parse

# Run specific DAG
astro dev run <dag_id> <task_id>
```

## Monitoring

### Kafka UI

Access the Kafka UI at http://localhost:8084 to:
- View topics and partitions
- Monitor message flow
- Check consumer groups
- Browse message contents

### Airflow UI

Access the Airflow UI at http://localhost:8085 to:
- Monitor DAG runs
- View task logs
- Manage connections and variables
- Trigger DAGs manually

## Troubleshooting

### Common Issues

1. **Port Conflicts**: If ports are already in use, modify ports in `.astro/config.yaml` (Airflow UI via `api-server.port`) and `docker-compose.override.yml` (Kafka/Kafka UI)

2. **Kafka Connection Issues**: Ensure Kafka and Zookeeper are running before starting Airflow

3. **Podman Issues**: If using Podman, ensure it's running and configured properly

### Useful Commands

```bash
# Check service status
astro dev status

# View logs
astro dev logs

# Restart services
astro dev restart

# Stop all services
astro dev stop

# Clean up volumes (WARNING: This will delete all data)
astro dev kill
```

## Production Considerations

For production deployment:

1. **Security**: Configure SSL/TLS for Kafka
2. **Authentication**: Set up SASL authentication
3. **Monitoring**: Add Prometheus and Grafana
4. **Backup**: Configure Kafka topic replication
5. **Scaling**: Use multiple Kafka brokers

## Additional Resources

- [Astro CLI Documentation](https://docs.astronomer.io/astro/cli/get-started)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Kafka Python Client](https://kafka-python.readthedocs.io/)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.
