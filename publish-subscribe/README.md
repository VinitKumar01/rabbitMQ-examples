# Run rabbitmq via docker

docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management

# Publish message to Exchange

bun emit_log.ts

# Consume message from exchange (can use multiple consumers and will receive same msg on all of them)

bun receive_logs.ts
