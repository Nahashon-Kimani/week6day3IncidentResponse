# Installing Stress on AWS EC2 Ubuntu Instance

## Prerequisites
- AWS EC2 Ubuntu instance already launched and running
- SSH access to your instance
- Ubuntu 18.04 or later

## Step-by-Step Installation Guide

### 1. Connect to Your EC2 Instance
```bash
ssh -i /path/to/your/key.pem ubuntu@your-ec2-public-ip
```

### 2. Update System Packages
```bash
sudo apt update
sudo apt upgrade -y
```

### 3. Install Stress Tool
```bash
sudo apt install stress -y
```

### 4. Verify Installation
```bash
stress --version
```

## Using Stress Tool

### Basic Syntax
```bash
stress [options]
```

### Common Options
- `--cpu N` - Spawn N workers spinning on sqrt()
- `--io N` - Spawn N workers spinning on sync()
- `--vm N` - Spawn N workers spinning on malloc()/free()
- `--vm-bytes B` - Allocate B bytes per vm worker
- `--timeout T` - Run for T seconds (e.g., 60s, 5m)
- `--verbose` - Enable verbose output

### Example: Stress CPU for 1200 seconds
```bash
stress --cpu 8 --timeout 1200s --verbose
```

### Example: Stress Memory for 30 minutes
```bash
stress --vm 2 --vm-bytes 256M --timeout 2m
```

### Example: Stress I/O for 30 seconds
```bash
stress --io 2 --timeout 30s
```

### Example: Combined Stress Test
```bash
stress --cpu 2 --io 1 --vm 1 --vm-bytes 128M --timeout 5m
```

## Monitoring Stress Impact

Open a new terminal session and monitor system resources:
```bash
# Monitor CPU and memory usage
top

# Or use htop for better visualization
sudo apt install htop -y
htop
```

## Stopping Stress

Press `Ctrl+C` to stop the stress test immediately.

## Notes
- Stress tool will consume CPU, memory, and I/O resources as specified
- Use appropriate values to avoid overwhelming your instance
- Monitor CloudWatch metrics in AWS Console for EC2 instance performance
