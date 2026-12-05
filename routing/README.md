# Run RabbitMQ via Docker

docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management

# Start worker (run in multiple terminals to test fair dispatch)

bun emit_direct_logs.ts info "This is an info message"
bun emit_direct_logs.ts warning "This is an warning message"
bun emit_direct_logs.ts error "This is an error message"

# Send task to queue (each "." simulates 1 second of work)

bun receive_direct_logs.ts info - to receive only info
bun receive_direct_logs.ts warning - to receive only warning
bun receive_direct_logs.ts error - to receive only error

bun receive_direct_logs.ts info warning error - to receive all.
