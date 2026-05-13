# Task Assignment: Update CloudWatch Alarm and Automate AMI Creation

## Objective
Update the existing CloudWatch alarm to trigger the stopping of an EC2 instance when the specified threshold is met. Additionally, configure an EventBridge rule to create an Amazon Machine Image (AMI) from the instance when it enters the stopping state, before it fully stops.

## Requirements
1. **Update CloudWatch Alarm**:
   - Modify the CloudWatch alarm to include an action that stops the EC2 instance when the alarm threshold is breached.
   - Ensure the alarm is configured for the appropriate metric (CPU utilization).

2. **Configure EventBridge Rule**:
   - Create an EventBridge rule that triggers on the EC2 instance state change to "stopping".
   - The rule should invoke a Lambda function or use Systems Manager Automation to create an AMI of the instance.
   - After creating the AMI, allow the instance to proceed to the stopped state.

## Steps
1. Navigate to the AWS CloudWatch console.
2. Locate and edit the existing alarm.
3. Add an action to stop the EC2 instance.
4. Go to the EventBridge console.
5. Create a new rule with the following:
   - Event source: EC2 instance state change.
   - Specific state: "stopping".
   - Target: A Lambda function that creates an AMI and then stops the instance (or use appropriate automation).
6. Test the setup by triggering the alarm condition.

## Deliverables
- Updated CloudWatch alarm configuration.
- EventBridge rule configuration.
- Verification that the AMI is created when the instance stops due to the alarm.

## Notes
- Ensure proper IAM permissions for CloudWatch, EventBridge, Lambda, and EC2 actions.
- Use tags or specific instance IDs to target the correct resources.