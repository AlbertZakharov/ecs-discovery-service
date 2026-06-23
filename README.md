# Prometheus Amazon ECS Discovery

Prometheus has native Amazon EC2 discovery capabilities, but it does not support discovering ECS tasks for scraping. This program is a Prometheus **File Service Discovery** (`file_sd_config`) integration that bridges that gap.

## Features

- Discovers all running ECS tasks across one or more AWS regions
- Supports both EC2 and Fargate launch types
- Writes a separate discovery file per region: `ecs_file_sd-{region}.yml`
- Multi-region scraping via the `AWS_REGIONS` environment variable

## Supported Regions

The service scrapes all regions listed in the `AWS_REGIONS` environment variable (comma-separated). If `AWS_REGIONS` is not set, it falls back to the region resolved by the AWS SDK (`AWS_REGION`, config file, or instance metadata).

```
AWS_REGIONS=us-east-1,eu-west-1,ap-southeast-1
```

## Docker Labels

Add the following labels to your ECS container definitions to control how Prometheus discovers and scrapes them:

| Label | Required | Default | Description |
|---|---|---|---|
| `PROMETHEUS_EXPORTER_PORT` | Yes | — | Container port to scrape. Without this label the container is skipped. |
| `PROMETHEUS_EXPORTER_PATH` | No | `/metrics` | HTTP path for the metrics endpoint. |
| `PROMETHEUS_EXPORTER_JOB_NAME` | No | — | Prometheus job name assigned to this target. |
| `PROMETHEUS_EXPORTER_SERVER_NAME` | No | Container IP | Hostname to use instead of the container IP address. |
| `PROMETHEUS_EXPORTER_SCHEME` | No | `http` | Scheme (`http` or `https`). |
| `PROMETHEUS_DYNAMIC_EXPORT` | No | — | Set to `1` to enable dynamic host-port detection (requires `-config.dynamic-port-detection`). |

### Example task definition

```json
{
  "containerDefinitions": [
    {
      "name": "my-service",
      "image": "my-service:latest",
      "dockerLabels": {
        "PROMETHEUS_EXPORTER_PORT": "9090",
        "PROMETHEUS_EXPORTER_PATH": "/metrics",
        "PROMETHEUS_EXPORTER_JOB_NAME": "my-service"
      }
    }
  ]
}
```

## Command Line Flags

Run `prometheus-ecs-discovery --help` for the full list. Key flags:

| Flag | Default | Description |
|---|---|---|
| `-config.cluster` | _(all clusters)_ | Name of a specific cluster to scrape. |
| `-config.scrape-interval` | `1m` | Interval between AWS API scrapes. |
| `-config.scrape-times` | `0` | Number of scrapes before exiting (`0` = infinite). |
| `-config.write-to` | `ecs_file_sd.yml` | Base path for the output files. The region name is appended automatically. |
| `-config.role-arn` | — | ARN of an IAM role to assume (supports cross-account access). |
| `-config.dynamic-port-detection` | `false` | If enabled, only containers with `PROMETHEUS_DYNAMIC_EXPORT=1` are scraped, using the dynamically assigned host port. |
| `-config.port-label` | `PROMETHEUS_EXPORTER_PORT` | Docker label name for the scrape port. |
| `-config.path-label` | `PROMETHEUS_EXPORTER_PATH` | Docker label name for the scrape path. |
| `-config.job-name-label` | `PROMETHEUS_EXPORTER_JOB_NAME` | Docker label name for the job name. |
| `-config.server-name-label` | `PROMETHEUS_EXPORTER_SERVER_NAME` | Docker label name for the server name. |
| `-config.filter-label` | — | Require this Docker label (and optionally a value) to scrape a container: `LABEL[=VALUE]`. |

## IAM Permissions

The AWS credentials used must have the following permissions:

```
ecs:ListClusters
ecs:ListTasks
ecs:DescribeTasks
ecs:DescribeTaskDefinition
ecs:DescribeClusters
ecs:DescribeContainerInstances
ec2:DescribeInstances
```

## Usage

### 1. Build

```bash
go build -o prometheus-ecs-discovery .
```

### 2. Run

```bash
export AWS_REGIONS=us-east-1,eu-west-1
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...

./prometheus-ecs-discovery \
  -config.write-to /etc/prometheus/ecs_file_sd.yml \
  -config.scrape-interval 1m
```

The program will write one file per region to the directory of `-config.write-to`:

```
/etc/prometheus/ecs_file_sd-us-east-1.yml
/etc/prometheus/ecs_file_sd-eu-west-1.yml
```

### 3. Configure Prometheus

```yaml
scrape_configs:
  - job_name: ecs
    file_sd_configs:
      - files:
          - /etc/prometheus/ecs_file_sd-*.yml
        refresh_interval: 10m
    metric_relabel_configs:
      - regex: task_arn
        action: labeldrop
```
