# Create CloudWatch Alarm for EC2 CPU Utilization

## Overview
This guide shows how to create a CloudWatch Alarm that monitors EC2 instance CPU Utilization and automatically reboots the instance when CPU exceeds 75%.

## Prerequisites
- AWS Account with EC2 instances running
- EC2 instance ID ready

## Steps

### 1. Create the CloudWatch Alarm via AWS Console

1. Navigate to **CloudWatch** → **Alarms** → **Create Alarm**
2. Click **Create Alarm**
3. Configure the alarm:
   - **Select Metric**: EC2 → Per-Instance Metrics → CPU Utilization
   - **Instance**: Select your EC2 instance
   - **Statistic**: Average
   - **Period**: 5 minutes
   - **Threshold**: Greater than 75
4. Click **Next**
5. **Configure Actions**:
   - Select **EC2 action**
   - Choose **Reboot this instance**
6. Review and **Create Alarm**

### 2. Create CloudWatch Alarm via AWS CLI

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "EC2-CPU-High-Utilization" \
  --alarm-description "Alert when CPU utilization exceeds 75%" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 75 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --alarm-actions arn:aws:automate:us-east-1:ec2:reboot \
  --region us-east-1
```

Replace `i-1234567890abcdef0` with your actual EC2 instance ID.

### 3. Create CloudWatch Alarm via CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'CloudWatch Alarm for EC2 CPU Utilization'

Parameters:
  InstanceId:
    Type: String
    Description: EC2 Instance ID to monitor

Resources:
  CPUUtilizationAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: EC2-CPU-High-Utilization
      AlarmDescription: Reboot EC2 when CPU exceeds 75%
      MetricName: CPUUtilization
      Namespace: AWS/EC2
      Statistic: Average
      Period: 300
      EvaluationPeriods: 2
      Threshold: 75
      ComparisonOperator: GreaterThanThreshold
      Dimensions:
        - Name: InstanceId
          Value: !Ref InstanceId
      AlarmActions:
        - !Sub 'arn:aws:automate:${AWS::Region}:ec2:reboot'
```

## Key Configuration Details

- **Threshold**: 75% CPU Utilization
- **Comparison Operator**: GreaterThanThreshold
- **Period**: 300 seconds (5 minutes)
- **Evaluation Periods**: 2 (to avoid false positives)
- **Action**: EC2 Reboot

## Testing the Alarm

Generate CPU load to test:
```bash
stress --cpu 4 --timeout 300s
```

## Verify Alarm

```bash
aws cloudwatch describe-alarms \
  --alarm-names "EC2-CPU-High-Utilization" \
  --region us-east-1
```
