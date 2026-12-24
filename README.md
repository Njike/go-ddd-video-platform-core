# Go DDD Video Platform Core

Sanitized core from a full video platform I'm building.
GitHub: https://github.com/Njike

Stack: Go-Chi, DDD, MySQL, Redis, RabbitMQ, Docker Compose

What it does:
- REST APIs for uploads, workspaces, videos, notifications
- Chunked, resumable upload with manifest validation
- Background workers with RabbitMQ for assembly, thumbnails, search indexing
- Migrated queue from AWS SQS to self-hosted RabbitMQ to cut cost

Currently building in private. Public core coming soon.

Contact: via GitHub - https://github.com/Njike
