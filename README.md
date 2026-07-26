# egress-cost-estimator

> Your bill says "Data Transfer Out". This says which workload.

**Status:** 🚧 In development

## Overview

Estimate data-transfer cost from VPC flow logs, attributing egress to the workloads that actually generated it rather than to a single line on the invoice.

## Features

- Parses VPC flow logs from S3 or CloudWatch Logs into per-flow byte counts
- Classifies each flow as intra-AZ, cross-AZ, inter-region, NAT gateway or internet egress, since they price differently
- Resolves private IPs back to ENIs, instances, tasks and pods, so bytes land on a workload and not on a subnet
- Applies the current transfer price book per region and rolls cost up by tag, namespace or account
- Highlights the top talkers and the share of egress that crossed a NAT gateway avoidably
- CSV and JSON output for a chargeback pipeline, plus a table for reading

## Stack

Python + boto3, click, polars for the flow-log aggregation, and rich for terminal tables.

## Usage

```bash
egress-cost-estimator --log-group /aws/vpc/flowlogs --region eu-west-1 \
  --since 30d --group-by tag:Team --format csv
```

## License

MIT
