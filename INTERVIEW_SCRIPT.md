# SentientGate — Short Interview Script

“SentientGate is a runtime security layer for microservices. A request first
passes through our Spring Cloud Gateway, which checks Redis for an active
temporary block and forwards allowed traffic to the target service. The gateway
also sends request logs and, for error responses, security alerts to Kafka
without holding up the user’s response.

The Logging Service stores the activity in PostgreSQL, caches recent logs in
Redis, and provides request history to the security service over gRPC. The MCP
Service combines that history with rule-based checks for suspicious behavior.
If the rules don’t identify a threat, it can request a deeper anomaly check from
our AI Service, which uses Ollama. When a threat is confirmed, MCP writes a
time-limited block to Redis, and the gateway rejects that client’s later
requests. A React dashboard provides operational visibility.

The key design choice is that request handling stays fast while deeper analysis
runs asynchronously.”

**Flow to remember:** Request → Gateway/Redis → Service → Kafka → Logging + MCP
→ rules/history → AI if needed → temporary Redis block → Dashboard visibility.
