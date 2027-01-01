# Concepts Reviewed

Write-ups of concepts covered in study sessions, including questions missed on the first attempt.

## Amazon RDS — stopping an instance

- Stopping an RDS instance pauses compute billing, but provisioned storage, backup storage, and snapshots continue to be charged.
- An instance can stay stopped for up to 7 days; AWS then starts it automatically.
- Lesson: "stopped" is not "free" — storage costs run until the instance and its storage are actually deleted.

## Amazon SQS — poison-pill messages and DLQs

- A message that repeatedly fails processing is a poison-pill message.
- Configure a redrive policy with `maxReceiveCount`: after that many failed receives, SQS moves the message to a dead-letter queue (DLQ) instead of redelivering it forever.
- The DLQ preserves the failed message for inspection and debugging without blocking the main queue.

## VPC endpoints — gateway vs. interface

- Gateway endpoints (S3, DynamoDB): free, configured in the route table, no ENI.
- Interface endpoints (PrivateLink): hourly charge plus per-GB data processing, provisioned as ENIs in your subnets and controlled with security groups.
- Choose a gateway endpoint when one exists for the service; use interface endpoints for everything else that supports PrivateLink.
