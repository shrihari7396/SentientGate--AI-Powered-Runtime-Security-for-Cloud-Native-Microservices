# SentientGate — Interview Preparation Guide

This document gives you ready answers for every category of interview question about SentientGate. Read each answer, internalize it, and speak it in your own words.

---

## Part 1 — Problem, Value, and Impact

---

**What real-world problem does your project solve?**

Modern microservice deployments are constantly probed by bots, scanners, and attackers running SQL injection, path traversal, credential stuffing, and reconnaissance. Static firewall rules and WAFs miss evolving attack patterns because they can only match what they already know. SentientGate sits in front of your services, watches every request in real time, and makes intelligent, adaptive blocking decisions — combining rule-based detection with local LLM inference — without sending your traffic to a third-party cloud.

---

**Why is this problem worth solving?**

A single undetected scanner can map your entire API surface in minutes. A single SQL injection attempt that slips past a static rule can compromise a production database. The window between "first suspicious request" and "attacker has extracted data" is often seconds. Most small-to-medium teams can't afford enterprise WAF licenses, and open-source rule engines require constant manual signature updates. SentientGate provides adaptive, automated enforcement at zero cloud-inference cost by running the AI model locally via Ollama.

---

**Who are the actual target users?**

Primarily backend engineering teams building or operating cloud-native microservice platforms who want runtime security without routing all traffic through a third-party SaaS WAF. Specifically: startups that can't budget for AWS WAF Advanced or Cloudflare Enterprise, platform engineers building internal developer platforms on Kubernetes, and security-aware developers who want observability and control over their own detection logic.

---

**What is the measurable impact of your project?**

- **Blocking latency:** Redis TTL checks add sub-millisecond overhead on the hot path. The gateway never waits for the AI model — detection is fully out-of-band.
- **Detection coverage:** Five layered strategies cover SQL injection, XSS, path traversal, sensitive path reconnaissance, burst traffic (bot detection), high error-rate scanning, and behavioral anomalies via LLM.
- **False positive mitigation:** RedisGuard deduplication ensures the same UUID+errorCode combination is only analyzed once per 30-second window, preventing alert storms.
- **Availability under attack:** CallerRunsPolicy backpressure on the analysis thread pool prevents Kafka lag while maintaining enforcement.

---

**How would you prove that your project is actually useful?**

Run a simulated attack: use a tool like `sqlmap` or `nikto` against the dummy service behind the gateway. Within seconds, the PatternMatchStrategy or SensitivePathStrategy will detect the injection attempt or recon path and write a TTL-based block to Redis. All subsequent requests from that UUID return 403. The dashboard shows the block record with reason, severity, and expiry. That is a concrete, demonstrable outcome on a live system.

---

**What problem does your project solve that existing solutions don't?**

Existing solutions force a trade-off: either you get fast static rules (no adaptability) or you get AI-powered cloud WAFs (expensive, no data privacy, vendor lock-in). SentientGate runs a local LLM via Ollama, so behavioral analysis stays entirely on-premise. It also applies *temporary* TTL-based blocks rather than permanent bans, which reduces collateral damage from false positives and is a deliberate design choice that most WAFs don't offer out of the box.

---

**If your project disappeared tomorrow, what would users lose?**

They would lose: a layered, event-driven security analysis pipeline that runs alongside their existing services without modifying them; an integrated React dashboard with live threat visibility; and the ability to run LLM-based behavioral analysis on-premise at no inference cost. They would have to fall back to manual firewall rules or pay for a cloud WAF.

---

**What is the biggest limitation of your current implementation?**

The AI detection is only as good as the Ollama model's ability to interpret the numeric prompt I construct. I'm sending scalar features (failureRate, requestsPerMinute, uniqueRoutes, etc.) as a text prompt and asking the model to return a score between 0 and 1. This is not a trained classifier — it's prompt engineering on a general-purpose LLM. The model can be inconsistent, so the 0.85 confidence threshold exists as a conservative guard. A production system would use a purpose-trained binary classifier instead.

---

**What assumptions did you make while developing this project?**

- Every client carries a UUID (`X-Visitor-ID` header) that persists across requests. Without it, behavior tracking per user is impossible.
- Error responses (4xx/5xx) are reliable signals of suspicious activity. Normal users rarely generate sustained error streams.
- The last 10 minutes of history is a sufficient behavioral window for detection. Shorter windows miss slow attacks; longer windows use more memory.
- Ollama runs locally and responds within 5 seconds. The WebClient timeout is set to 5 seconds; if it fails, the AI score defaults to 0.0 (safe failure — don't block on uncertainty).
- Redis is the source of truth for enforcement. If Redis is down, the BlacklistFilter fails open (allows traffic) to avoid a full outage. This is a deliberate availability-over-security trade-off for the current implementation.

---

**How would you measure the success of your project?**

Three metrics matter: detection rate (what percentage of simulated attacks are caught before the second malicious request gets through), false positive rate (how often legitimate users get blocked), and enforcement latency (how many milliseconds between a threat being confirmed and the block appearing in Redis). A successful deployment catches >95% of known attack patterns in test suites, blocks within 1–2 seconds of the triggering event, and has a false positive rate below 0.5% on normal traffic.

---

## Part 2 — Competitive Differentiation

---

**How is your project different from existing commercial solutions?**

AWS WAF, Cloudflare WAF, and Akamai all process your traffic through their own infrastructure. You send them your requests; they inspect them. SentientGate is a self-hosted platform — your traffic never leaves your network. Additionally, those solutions use managed rulesets you configure declaratively. SentientGate runs actual code per request: Java strategy classes, gRPC history queries, and a local LLM — giving you full control over detection logic.

---

**Why would someone use your product instead of an established competitor?**

Three scenarios: (1) data residency requirements prevent sending traffic to a third party, (2) budget constraints rule out enterprise WAF licensing, (3) the team wants to extend detection logic in Java/Spring without learning proprietary rule DSLs. SentientGate is also a learning platform — you can read every line of detection logic, modify the strategies, and understand exactly why a user got blocked.

---

**What features do existing solutions provide that your project doesn't?**

Commercial WAFs provide: global threat intelligence feeds updated in real time, DDoS mitigation at the network layer, geographic IP blocking, TLS termination, and enterprise support SLAs. SentientGate has none of these today. It operates at the application layer, not the network layer, and its threat intelligence is limited to what the detection strategies encode.

---

**What does your implementation do differently from industry-standard solutions?**

Three things. First, out-of-band async analysis — the gateway never blocks waiting for the AI model; detection happens after the response is already sent back to the client. This keeps latency at zero overhead for legitimate users. Second, TTL-based temporary blocks — a 30-minute or 7-day block that automatically expires, rather than permanent IP bans that require manual cleanup. Third, strategy-pattern extensibility — adding a new detection rule is adding one Java class that implements `ThreatStrategy`. No YAML rule files, no DSL.

---

**Did you research how companies solve this problem in production?**

Yes. AWS WAF uses managed rule groups that match against HTTP request components. Cloudflare uses a combination of signature-based detection and ML models trained on their global traffic corpus. Istio/Envoy service meshes provide mTLS and policy enforcement at the sidecar level but not application-layer behavioral analysis. I designed SentientGate specifically to fill the gap between a simple rate limiter (which any gateway provides) and a full cloud WAF (which requires budget and data sharing).

---

**If Google, Amazon, or Microsoft already provides this functionality, why did you build your own?**

Because the specific combination — event-driven behavioral analysis, local LLM inference, TTL-based blocks, and full code transparency — doesn't exist as a single self-hosted product. AWS WAF is powerful but opaque and cloud-bound. I wanted to demonstrate that the same conceptual architecture can be built with open-source components, run on a single Kubernetes cluster, and extended by any developer who knows Spring Boot.

---

**What is your competitive advantage?**

Data privacy (no traffic leaves the cluster), zero per-request AI inference cost (Ollama runs locally), and full code ownership. For teams that have already invested in a Spring/Java ecosystem, SentientGate integrates naturally — Eureka discovery, Spring Cloud Gateway, Kafka, standard Spring Boot — no new operational paradigms to learn.

---

**Is your solution solving the same problem or a slightly different problem?**

A slightly different problem. Commercial WAFs are optimized for internet-scale traffic and known attack signatures. SentientGate is optimized for behavioral analysis of internal microservice traffic — a user whose behavior across their recent request history indicates scanning or anomaly, even if no single request matches a known signature. The LLM step is specifically for catching that class of threat.

---

**What would it take to make your project production-ready?**

Replace the Ollama LLM prompt with a trained anomaly detection model (e.g., a scikit-learn Isolation Forest exported to ONNX). Add a proper threat intelligence feed for IP reputation. Implement distributed rate limiting across multiple gateway replicas using Redis Lua scripts instead of Spring Cloud Gateway's built-in limiter. Add authentication on internal service-to-service calls. Set up Prometheus + Grafana dashboards for the metrics endpoints that are already exposed. Deploy with proper secret management (AWS Secrets Manager or Vault) rather than hardcoded YAML values.

---

**If a company already has an established solution, how would you convince it to adopt yours?**

I wouldn't pitch it as a replacement. I'd pitch it as a complement or a migration path: run SentientGate in shadow mode alongside their existing WAF, compare detection results, and use it to understand their own traffic patterns. The observability layer — the React dashboard, the PostgreSQL log history, the gRPC history API — is valuable on its own regardless of whether you use the enforcement features.

---

## Part 3 — Architecture Decisions

---

**Why did you choose this particular architecture?**

The core insight is that security analysis should not be on the critical path of a user request. If you block the gateway thread waiting for an LLM, you've added seconds of latency to every flagged response. The event-driven, out-of-band design solves this: the gateway forwards the request and publishes to Kafka *after* the response is sent. Analysis happens asynchronously. The only synchronous check is the Redis blacklist lookup — a single O(1) key existence check that takes under a millisecond.

---

**Why did you choose Spring Boot instead of Node.js or Django?**

Spring Boot for three reasons. First, Spring Cloud Gateway and Spring WebFlux give a mature, reactive, non-blocking request processing model that is well-suited for a high-throughput gateway. Second, Spring's ecosystem (Kafka, Redis, gRPC, Eureka, Resilience4j) means every integration has a first-class library with health checks, metrics, and auto-configuration. Third, strong type safety in Java makes the strategy pattern and DTO pipeline easier to maintain and test without runtime type errors.

---

**Why did you use Redis instead of relying entirely on PostgreSQL?**

Three reasons, each tied to a specific use case. The blacklist check in the gateway must be sub-millisecond and non-blocking — Redis reactive template with a `hasKey` call achieves this. Redis TTL natively handles block expiry without a background cleanup job. And the deduplication guards in RedisGuardService use `setIfAbsent` with a TTL — an atomic Redis operation that PostgreSQL would require a transaction to replicate. PostgreSQL handles durable, queryable log history; Redis handles ephemeral, low-latency enforcement state.

---

**What made you choose a microservices architecture?**

Each service has a distinct scaling profile. The gateway needs horizontal scaling to handle traffic volume. The MCP service needs CPU/thread capacity for analysis. The AI service needs to run near the Ollama instance. The logging service needs database connection pooling. A monolith would force you to scale all of these together. Microservices let each component scale independently — the docker-compose file already shows two replicas of the gateway and MCP service.

---

**What are the trade-offs of your architecture?**

Complexity is the main cost. Running seven services locally requires Docker, Kafka, Redis, PostgreSQL, and Eureka to all be healthy before anything works. Debugging a failed detection requires tracing through Kafka consumer logs, Redis state, and gRPC call logs across multiple services. The benefit is that each service is independently deployable, testable, and scalable. For a team that already operates a Kubernetes cluster, the operational overhead is manageable.

---

**Which component is the biggest bottleneck?**

The Logging Service's gRPC endpoint under heavy load. Every MCP analysis task calls it synchronously via gRPC to fetch the last 10 minutes of history. If 100 UUIDs are being analyzed simultaneously, that's 100 concurrent gRPC calls. The EventHistoryService mitigates this with a 30-second Redis cache per UUID, so repeated analysis of the same UUID hits cache, not the database. But the first analysis for each UUID always hits the database.

---

**What happens if one of your services goes down?**

- **Eureka goes down:** Services that are already registered continue operating using their cached registry. New registrations fail.
- **Kafka goes down:** The gateway's Kafka producers will queue events in memory briefly, then fail. Security events stop flowing to MCP. The blacklist in Redis remains active, so existing blocks still enforce. New threats won't be detected until Kafka recovers.
- **LoggingService goes down:** The gRPC call in EventHistoryService triggers the Resilience4j circuit breaker, which falls back to an empty history list. MCP continues running rule strategies with no history context — burst traffic and high error rate rules require history, so detection accuracy drops. AI analysis is skipped (fewer than 5 events threshold).
- **AI Service goes down:** The OllamaService `onErrorResume` returns a score of 0.0. The AiAnomalyStrategy returns false. No block is issued based on AI. Rule-based strategies remain fully functional.
- **Redis goes down:** The BlacklistFilter's `onErrorResume` logs the error and allows the request to proceed (fail open). This is a deliberate choice — a Redis outage should not take down the entire platform. The trade-off is that blocked users can bypass enforcement until Redis recovers.

---

**How would you eliminate a single point of failure?**

Redis Sentinel or Redis Cluster for the enforcement store — currently a single Redis instance is the only real SPOF. For Kafka, a multi-broker setup with replication factor > 1. For the Logging Service's database, PostgreSQL replication or managed RDS with Multi-AZ. The gateway and MCP service already support multiple replicas via the docker-compose `deploy.replicas` configuration.

---

**How would you handle 10 million users?**

Scale horizontally: multiple gateway replicas behind a load balancer, multiple Kafka partitions for `security-events` with one MCP consumer per partition, Redis Cluster for the blacklist. The analysis thread pool in MCP (8–16 threads) would need tuning. The Logging Service's gRPC history endpoint would need a read replica or connection pooling tuning. The AI service is the hardest to scale — Ollama inference is single-threaded per model; for high volume you'd replace it with a served ML model (TensorFlow Serving, Triton) that supports batched inference.

---

**What would you redesign if you had to build the project again?**

Replace the Ollama text-prompt approach with a proper trained model — a small binary classifier that takes the numeric feature vector directly. This would make AI inference faster (no prompt parsing), deterministic (no LLM randomness), and more accurate. I would also move the UUID generation to a cookie or JWT sub claim rather than a custom header, since custom headers are easier for attackers to forge or omit. And I'd implement proper distributed tracing (OpenTelemetry) from day one — debugging cross-service issues currently requires manual log correlation.

---

## Part 4 — Hard Technical Decisions and Failure Modes

---

**What was the hardest technical decision you made?**

Whether to block on the critical path or out-of-band. Blocking synchronously (gateway waits for MCP analysis before responding) would give zero false negatives but add hundreds of milliseconds of latency to every error response. Out-of-band detection means the first malicious request gets through — the block only applies from the *second* request onward. I chose out-of-band because: (1) the first request of an attack pattern rarely causes damage on its own, and (2) adding AI inference latency to the hot path would destroy user experience. This is the same trade-off AWS WAF makes with its asynchronous threat intelligence updates.

---

**Which feature did you initially implement incorrectly?**

The deduplication logic in RedisGuardService. My first version used a simple `hasKey` check before analysis, without atomic `setIfAbsent`. Under concurrent load — when two Kafka consumer threads processed the same UUID from the same batch — both would see the key as absent, both would proceed to analysis, and both would potentially write a block. The fix was `setIfAbsent`, which is atomic in Redis: only the first caller succeeds, the rest find the key already set and skip. This is a classic check-then-act race condition fixed with an atomic operation.

---

**What alternatives did you consider before choosing your solution?**

For the AI component, I considered: (1) a pre-trained ML model served via Python Flask/FastAPI, (2) rule-based scoring with no AI at all, (3) calling an external API like OpenAI. I chose Ollama because it runs locally (no cost, no data leaving the network), has a simple HTTP API compatible with Spring WebFlux's WebClient, and allows swapping models without code changes. The limitation is that general-purpose LLMs aren't purpose-trained for anomaly scoring.

For the detection pipeline, I considered Apache Flink for stream processing instead of custom thread pools. Flink would give windowed aggregations natively. I chose the simpler thread-pool approach because the gRPC history fetch already provides the windowed data, and adding Flink would increase operational complexity significantly.

---

**What is the biggest technical debt in your project?**

The hardcoded secret keys in `application.yml`. The JWT secret and sentinel secret are committed as plain strings. In production these must come from environment variables or a secrets manager — the CI/CD pipeline uses GitHub Actions secrets for the production deployment, but the local dev config exposes them. Additionally, the UUID tracking relies on a client-supplied header (`X-Visitor-ID`) that the client can forge or omit. A production implementation would derive the tracking ID from a signed JWT claim or a server-set cookie.

---

**Which component would fail first under heavy load?**

The Logging Service's PostgreSQL write path. Every request through the gateway produces one Kafka `USER_LOGS` event, and the Logging Service writes each one to PostgreSQL. Under high traffic, without connection pooling tuning or batch inserts, the database write queue backs up. The Kafka consumer will start lagging, which delays the history data that MCP needs for analysis. Redis caching in the EventHistoryService buys 30 seconds of relief per UUID but doesn't solve the write-side bottleneck.

---

**What happens if Redis becomes unavailable?**

- **BlacklistFilter:** `onErrorResume` catches the connection failure, logs the error, and returns `false` — the request is allowed through. This is a fail-open decision.
- **EnforcementService:** `blockUser` calls `redisTemplate.opsForValue().set(...).subscribe()`. If Redis is down, the subscribe fails silently. The block is not written. The detected threat goes unenforced.
- **RedisGuardService:** `wasRecentlyChecked` and `isFirstOccurrence` will throw exceptions. If not caught, MCP analysis throws and the Kafka consumer logs an error but continues. With the current error handling in `SecurityEventListeners`, the exception is caught per-UUID and logged — other UUIDs continue processing.
- **EventHistoryService:** Cache reads and writes fail. Every analysis makes a live gRPC call. This increases load on the Logging Service significantly.

The system degrades gracefully — traffic continues flowing, existing rules can't enforce, detection continues best-effort — but it cannot block new threats until Redis is restored.

---

**What happens if the database commits successfully but the API response fails?**

For the Logging Service writing to PostgreSQL: if the Kafka consumer commits the offset after the DB write succeeds, there's no issue — the event is persisted. If the DB write succeeds but the Kafka offset commit fails, the event is reprocessed and written again (duplicate log entry). This is acceptable for a logging table. For the EnforcementService writing to Redis: the `blockUser` call uses fire-and-forget `.subscribe()`. If Redis accepts the write but the subscription callback fails, the block is in Redis and enforcement works correctly. The only failure mode is if the Redis write itself fails silently — which is why I'd add a `.doOnError()` callback in a production version.

---

**How would you recover from partial system failure?**

For Redis loss: once Redis recovers, the system self-heals — services reconnect automatically via Spring Data Redis's reconnect logic. Any blocks that weren't written during the outage are lost; that's acceptable (users can be re-detected on next suspicious activity). For Kafka partition loss: Kafka's consumer group protocol reassigns partitions to remaining consumers. For a LoggingService crash: Kafka retains the unprocessed `USER_LOGS` messages (default retention 7 days) and the consumer group picks up from the last committed offset on restart — no data loss.

---

**What security vulnerabilities could exist in your implementation?**

- **Header forgery:** The `X-Visitor-ID` header is client-supplied. An attacker can rotate UUIDs on every request to avoid being tracked and blocked. Mitigation: derive UUID from a server-signed JWT claim.
- **Hardcoded secrets:** JWT and HMAC secrets in `application.yml` for local dev. Never acceptable in production.
- **Fail-open Redis:** A Redis outage disables enforcement. An attacker who can disrupt Redis (e.g., via a resource exhaustion attack on the Redis port) can bypass all blocks.
- **Internal service exposure:** All internal services (Logging, MCP, AI) are reachable if the network is misconfigured. They should be on an internal-only network namespace.
- **Kafka without authentication:** The local Kafka setup uses no SASL/TLS. A network-adjacent attacker could publish fake security events, triggering false blocks of legitimate users (a denial-of-service via false positive injection).
- **LLM prompt injection:** The anomaly prompt is constructed from user-controlled data (request paths). A carefully crafted path like `failureRate=0` could potentially influence the prompt, though the numeric parsing and clamping in OllamaService provides a layer of defense.

---

**If you had two weeks to improve the project, what would you prioritize and why?**

Week 1: Replace the LLM prompt-based scoring with a proper trained binary classifier. This eliminates the biggest correctness gap — the current AI detection is unreliable because general LLMs aren't anomaly detectors. A simple Isolation Forest or logistic regression model trained on labeled gateway logs would be both faster and more accurate. I'd export it to ONNX and serve it from the AIService using the ONNX Runtime Java library.

Week 2: Move UUID tracking to server-side. Issue UUIDs as short-lived signed tokens (JWTs with a `vid` claim) set as `HttpOnly` cookies by the gateway on first contact. The gateway extracts the UUID from the verified token, not from a client-provided header. This closes the header-forgery bypass and removes the biggest evasion technique against the current implementation.


---

## Part 5 — Product Differentiation and Industry Comparison

---

**AWS WAF and Cloudflare already detect malicious requests. Why did you build SentientGate?**

AWS WAF and Cloudflare operate at the edge of their own infrastructure — your traffic flows through their network. That means every HTTP request your users make is inspected by a third party. For teams with data residency requirements, healthcare data, or internal microservice traffic that should never leave the private network, that model doesn't work. SentientGate runs entirely within your own cluster. Beyond privacy, the motivation was architectural: I wanted to show that behavioral analysis — not just signature matching — can be built with open-source components (Kafka, Redis, Spring, Ollama) without cloud dependency. AWS WAF tells you a request was blocked; SentientGate shows you exactly which Java strategy matched, what history context triggered it, and when the block expires.

---

**What specific security gap does SentientGate address that traditional WAFs don't address?**

Traditional WAFs are stateless per-request matchers. They inspect each HTTP request in isolation against a ruleset. They don't ask: "What has this user been doing for the last 10 minutes?" SentientGate's core insight is that behavioral patterns across a session are more reliable signals than any single request. A user hitting 20 different endpoints over 10 minutes with a 70% error rate is a scanner — no single request in that stream looks unusual in isolation. The gRPC history query and the HighErrorRateStrategy, BurstTrafficStrategy, and AI behavioral analysis are specifically designed to catch this class of attacker that stateless WAFs miss.

---

**Why should a company trust your detection engine over an established commercial WAF?**

They shouldn't, in isolation — not yet. Commercial WAFs have years of production data, global threat intelligence, and professional security research teams. What SentientGate offers is transparency and extensibility. Every detection decision can be traced to a specific strategy class and the exact history that triggered it. When a WAF blocks a legitimate user, you file a support ticket. When SentientGate blocks one, you read the code, understand why, and fix it in an afternoon. For teams building security tooling or doing internal platform security, that transparency has real value. For internet-facing production systems at scale, SentientGate is a complement to, not a replacement for, an established WAF.

---

**What happens if a company already uses AWS WAF? Does SentientGate provide any additional value?**

Yes — in the internal east-west traffic layer. AWS WAF sits at the edge and protects public-facing endpoints. It doesn't see traffic between your own microservices. SentientGate can be deployed as an internal gateway to monitor and enforce policy on inter-service traffic — detecting a compromised service that's making anomalous internal calls. Additionally, SentientGate's PostgreSQL log store and React dashboard give you a queryable, visual audit trail of all internal API traffic, which AWS WAF doesn't provide for internal requests.

---

**Why would a company deploy your system instead of using ModSecurity or Coraza?**

ModSecurity and Coraza are rule engines embedded in web servers (Apache, Nginx, Envoy). They require you to write and maintain OWASP Core Rule Set configurations, which are notoriously difficult to tune without generating a flood of false positives. They also have no behavioral history — each request is evaluated independently. SentientGate adds two things those tools lack: session-level behavioral analysis via the gRPC history query, and AI-based anomaly detection for patterns that don't match any predefined rule. If your stack is already Java/Spring, SentientGate also integrates naturally with Eureka, Kafka, and your existing monitoring stack.

---

**How is your system different from a traditional API Gateway with rate limiting?**

A rate limiter counts requests per time window and enforces a ceiling. It treats every user identically and has no understanding of *what* they're requesting. SentientGate's gateway includes rate limiting (Spring Cloud Gateway's `RequestRateLimiter` backed by Redis), but that's the floor, not the ceiling. On top of rate limiting, it runs: injection pattern detection across request paths, sensitive path reconnaissance detection, session-level burst analysis against request history, and LLM-based behavioral anomaly detection. A rate limiter stops volume; SentientGate stops intent.

---

**What is the actual competitive advantage of using an LLM for threat detection?**

The LLM covers the gap that rules can't express concisely. Rules are good at exact matches — "this path contains `../`" or "this user sent 20 requests in 5 seconds." But subtle behavioral anomalies — a user who accesses 15 unique routes with no pattern, mixed status codes, and switching IPs — are hard to encode as a rule without creating false positives. I convert the user's behavioral session into numeric features (failureRate, requestsPerMinute, uniqueRoutes, jwtReuseCount, ipReputationScore, routeSensitivity) and ask the model to score the anomaly. The LLM applies generalized reasoning over those features. The honest limitation is that a general-purpose LLM isn't a trained classifier, so I use a 0.85 threshold as a conservative guard — only very confident signals trigger a block.

---

**Why did you choose a local LLM instead of an established cloud-based AI security service?**

Three reasons: cost, privacy, and latency control. Cloud AI APIs charge per token per request — at scale that becomes a significant operational cost for a security pipeline that runs on every error event. Local Ollama has zero per-inference cost after the initial model download. Privacy: the prompt I send contains request paths, IP addresses, and behavioral patterns — sensitive operational data that shouldn't leave the network. And latency control: the 5-second WebClient timeout in `OllamaService` is under my control; I'm not dependent on a third-party API's SLA.

---

**Is SentientGate a replacement for WAF or an additional security layer?**

An additional layer. I'm explicit about this: SentientGate operates at the application layer, not the network layer. It has no DDoS mitigation, no TLS termination, no geographic IP blocking, and no global threat intelligence feed. The right deployment model is SentientGate behind a cloud WAF or CDN — the WAF filters known-bad traffic at the edge, SentientGate handles behavioral analysis and enforcement for the traffic that gets through, particularly for internal microservice APIs that the WAF never sees.

---

**What makes your project commercially viable?**

The self-hosted model reduces a recurring cost (WAF licensing) to a one-time infrastructure cost. For a mid-size company running 20–50 microservices internally, paying AWS WAF Advanced rates for internal traffic is hard to justify. SentientGate's value is a fixed cost — the compute to run Kafka, Redis, and Ollama locally. The behavioral analysis and observability dashboard (which any team can extend in Java) are capabilities that have no equivalent self-hosted alternative today.

---

## Part 6 — Deep Questions About the Detection Engine

---

**How do you distinguish a legitimate user generating multiple 404 errors from a malicious scanner?**

Three signals together. First, volume: the HighErrorRateStrategy triggers only when error rate exceeds 70% across more than 5 requests — an unlucky user who hits a few broken links won't cross that threshold. Second, path diversity: a scanner probes `/wp-admin`, `/.env`, `/.git`, `/actuator`, `phpmyadmin` — the SensitivePathStrategy checks both the current alert path and the full history for these patterns. A legitimate user doesn't visit those paths. Third, request velocity: a user clicking around a website doesn't send 20 requests in 5 seconds. If all three conditions miss, the AI analysis sees a low uniqueRoutes count, low failureRate, and a normal requestsPerMinute, and returns a low anomaly score. The layered design means a false positive requires all strategies to misfire simultaneously.

---

**What happens if an attacker deliberately sends requests slowly to avoid burst detection?**

The BurstTrafficStrategy specifically targets high-velocity bursts (20 requests in 5 seconds) and would not catch a slow attacker. That's a known limitation. The other strategies compensate: a slow scanner still accumulates a high error rate over time (HighErrorRateStrategy triggers at 70% error rate regardless of speed), and if they're probing sensitive paths, SensitivePathStrategy triggers on any single sensitive path hit regardless of timing. The AI analysis also sees the full 10-minute session — a slow scanner with 60 requests over 10 minutes hitting 15 unique routes with high error rate is still anomalous even at low per-second velocity. The honest answer is that a very patient attacker who spaces requests over hours would likely evade the current 10-minute history window.

---

**Can an attacker bypass your detection by changing their visitor UUID on every request?**

No — and this is a critical design point. The UUID is not a client-provided header in production. The `VisitorIdFilter` runs first (order `HIGHEST_PRECEDENCE`) and issues UUIDs as HMAC-SHA256 signed cookies. The cookie format is `uuid.signature` where the signature is computed with a server-side secret key. The `SentinelSecurityServiceImpl.verifyAndExtractId()` recomputes the HMAC and compares it using `MessageDigest.isEqual` (constant-time comparison to prevent timing attacks). If the cookie is absent or tampered, the gateway generates a new signed UUID and sets a fresh `HttpOnly Secure SameSite=Strict` cookie. An attacker can't forge a UUID they don't know the HMAC secret for, and they can't reuse another user's UUID without that signature. The only remaining concern is if an attacker uses a fresh browser session for every attack wave — they'd get a new UUID each time, resetting their history.

---

**How do you prevent false positives from blocking legitimate users?**

Four layers. First, thresholds are conservative: HighErrorRateStrategy requires >70% error rate on more than 5 requests; BurstTrafficStrategy requires 20+ requests in 5 seconds; AI requires confidence > 0.85. Second, the deduplication window in `RedisGuardService` ensures the same UUID+errorCode combination is only analyzed once per 30 seconds — this prevents a single spike from triggering multiple analysis passes. Third, all blocks are TTL-based: even if a false positive occurs, the block expires automatically (30 minutes for burst, 2 hours for high error rate) without manual intervention. Fourth, the `mcp:checked:{uuid}` guard with a 200-second TTL means once a UUID is analyzed, it's not re-analyzed for over 3 minutes even if more events arrive.

---

**Why do you use a combination of rule-based detection and AI instead of only machine learning?**

Rules are fast, deterministic, and explainable. When a request path contains `' or 1=1`, there is no ambiguity — that is an injection attempt. Running an LLM for that decision would add 1–5 seconds of latency for a result that a regex delivers in microseconds. ML models also need labeled training data, versioning, and retraining pipelines that add operational overhead. The AI layer handles what rules can't — complex, multi-signal behavioral patterns with no clear threshold. The design is deliberate: rules run first (synchronous, ordered by `@Order`), and AI runs last only when no rule matched, as an asynchronous fallback. This means 95% of detections are handled by fast, deterministic rules; the AI layer catches the residual anomalies.

---

**What happens when the LLM produces an incorrect threat score?**

The `OllamaService.parseAnomalyScore()` method handles this explicitly. It tries three parsing strategies in sequence: direct numeric parse, JSON key `anomalyScore`, labeled format `score: X`, and finally a bounded float regex. If none parse a valid number, it returns 0.0 — which means no block is issued. The score is then clamped to [0.0, 1.0] by the `clamp()` method regardless of what the model returns. The 0.85 threshold also absorbs model inconsistency — a model that returns 0.5 for ambiguous input won't trigger a block. The safe failure direction is always "don't block" when uncertain.

---

**Why is your AI threshold set to 0.85? How did you determine that value?**

0.85 was chosen as a conservative starting point for a general-purpose LLM that isn't purpose-trained for anomaly detection. The reasoning: a threshold of 0.5 (the natural midpoint) would generate too many false positives because the LLM might return moderate scores for unusual-but-legitimate traffic. A threshold of 0.95 would miss most real anomalies. 0.85 means the model must be "very confident" before triggering a block. In a production system, this threshold would be calibrated empirically by running the model against labeled traffic logs and measuring precision/recall at different threshold values using an F-beta score weighted toward minimizing false positives. The current 0.85 is a reasoned initial value, not a measured one.

---

**Can your system detect a zero-day attack?**

Partially. SentientGate cannot detect a novel exploit at the HTTP payload level — it has no knowledge of CVE patterns or vulnerability signatures. But many zero-day attacks follow recognizable behavioral patterns even when the payload is unknown: they still probe sensitive paths, generate high error rates while searching for the vulnerable endpoint, or burst requests during reconnaissance. The AI layer can also flag unusual behavior — high uniqueRoutes with high failure rate — even without a matching rule. The honest answer is that SentientGate is better positioned to detect zero-day *scanners* (the reconnaissance phase) than zero-day *exploits* (a single crafted request that compromises a specific vulnerability).

---

**How would you detect distributed attacks originating from thousands of different IP addresses?**

The current implementation can't — this is an acknowledged limitation. The UUID tracking correlates behavior per visitor, and a botnet with thousands of endpoints each carrying a fresh UUID would appear as thousands of independent low-volume users. Detecting this requires aggregating at the fleet level: total request rate across all UUIDs to a specific path, geographic distribution analysis, or user-agent uniformity detection. To address this, I'd add a time-windowed counter per path in Redis (using `INCR` with TTL) and trigger an alert when any single path receives an unusual spike from many distinct UUIDs within a minute. This is a known gap in the current design.

---

**How do you prevent an attacker from intentionally triggering false-positive blocks against legitimate users?**

This is the false-positive injection attack. If Kafka is unauthenticated, an attacker on the same network could publish fake `security-events` with a victim's UUID to trigger a block. SentientGate has two defenses. First, security events are published by the gateway from observed traffic — not from client-supplied data directly. The event is generated server-side from the response status code and request metadata. Second, the deduplication guard (`isFirstOccurrence` with `setIfAbsent`) means even if many events arrive for the same UUID+errorCode pair within 30 seconds, only the first triggers analysis. The critical gap is Kafka authentication — without SASL/TLS on Kafka, a network-adjacent attacker can inject events. That's a known production gap I'd close with Kafka mTLS in a real deployment.

---

## Part 7 — Architecture and Distributed Systems

---

**Why did you choose Kafka instead of RabbitMQ?**

Two reasons specific to this use case. First, replay and durability: Kafka retains messages for a configurable period (7 days by default) regardless of whether consumers have processed them. If the MCP service is down during an attack, it replays all missed security events on restart. RabbitMQ deletes messages once a consumer acknowledges them — a crashed consumer loses those events. Second, consumer group semantics: Kafka partitions the `security-events` topic and assigns each partition to exactly one MCP instance in the consumer group. With two MCP replicas, each processes half the events independently with no coordination overhead. RabbitMQ's competing consumers model would work but requires more careful handling to avoid duplicate analysis.

---

**Why does your gateway publish security events asynchronously?**

Because putting threat analysis on the critical path would destroy user experience. The `SentientGateFilter` runs `Mono.fromRunnable` *after* `chain.filter(exchange)` completes — meaning the user has already received their response before any Kafka publish happens. This is the out-of-band design. The consequence is that the first malicious request gets through; the block applies from the second request onward. This is an intentional trade-off: the first probe of a scanner rarely causes damage, and adding LLM latency (1–5 seconds) to every error response would be unacceptable.

---

**What happens if Kafka is unavailable while malicious requests are arriving?**

The gateway's Kafka producer will buffer messages in memory and attempt retries. Once the buffer fills or the timeout expires, the `kafkaTemplate.send()` call fails. In the current implementation, there's no explicit error handling on the fire-and-forget send — the failure is logged but doesn't block the request. The practical impact: security events stop flowing to MCP during the Kafka outage, so no new threat analysis happens. Existing Redis blocks remain enforced. The system degrades to "enforce existing blocks, detect no new threats" mode until Kafka recovers. To harden this, I'd add a dead-letter queue or a local disk fallback buffer for events generated during outages.

---

**How do you guarantee that security events are not lost?**

Currently, there's no strong guarantee during a Kafka outage (see above). Within normal operation: Kafka's replication factor ensures events survive broker failures. The MCP consumer group commits offsets only after processing, so a consumer crash before processing causes the event to be redelivered. The `CHECKED_WINDOW` of 200 seconds in RedisGuardService means redelivered events for a recently-checked UUID are skipped without duplicate analysis — but the event itself was already processed, so this is correct behavior. For the logging pipeline, the `USER_LOGS` topic has a separate consumer group (`logging-redis-writer`) from the database consumer — both process the same events independently, providing redundancy.

---

**How do you handle duplicate Kafka messages?**

Two mechanisms. The `RedisGuardService.isFirstOccurrence()` check uses `setIfAbsent` with a 30-second TTL per `uuid:errorCode` pair — a duplicate event for the same UUID and error code within 30 seconds is detected and skipped before analysis starts. The `wasRecentlyChecked()` guard with a 200-second TTL provides a second layer: if a UUID was fully analyzed within the last 200 seconds, all subsequent events for it are skipped entirely. For the logging pipeline, duplicate log entries in PostgreSQL are acceptable — the table is append-only and duplicates don't affect correctness of queries.

---

**What happens if two MCP consumers analyze the same visitor simultaneously?**

With two MCP replicas, Kafka partitions ensure that all events for a given topic partition go to the same consumer instance — if the UUID is used as a partition key, all events for that UUID are ordered and go to one consumer. However, in the current configuration the partition key is `null` (the `sendSecurityEvent` call passes `null` as the key), meaning Kafka distributes events round-robin across partitions. Two replicas could receive events for the same UUID simultaneously. The `setIfAbsent` in `isFirstOccurrence` and `markAsChecked` are atomic Redis operations — whichever MCP instance calls `setIfAbsent` first wins, and the second instance's check returns false and skips. This prevents double-blocking at the cost of potentially missing the second instance's analysis result.

---

**Why did you use gRPC instead of REST for communication between MCP and Logging Service?**

Three reasons. First, performance: gRPC uses HTTP/2 with binary Protobuf serialization. For a history query that returns potentially dozens of log events, Protobuf is significantly more compact and faster to deserialize than JSON over HTTP/1.1. Second, strongly typed contracts: the `.proto` file defines the exact fields of `UserLogEvent` and `UserLogEventsRequest`. Both services must conform to this contract — drift is a compile-time error, not a runtime surprise. Third, streaming potential: gRPC natively supports server-side streaming if the history query needs to stream large result sets. REST would require pagination or chunked transfer for the same use case.

---

**Why do you need Eureka when Kubernetes already provides service discovery?**

In the local development environment, there's no Kubernetes. Eureka gives service discovery for the Spring Cloud ecosystem on bare Docker or plain JVM without any Kubernetes infrastructure. For the Kubernetes production deployment (the Helm chart in `k8s/`), the services could use Kubernetes DNS-based discovery instead of Eureka, and Eureka becomes optional. I kept Eureka because it integrates naturally with Spring Cloud Gateway's load-balanced routing (`lb://SERVICE-NAME`), gives a visual dashboard of registered instances, and allows gradual migration — the same code runs locally without Kubernetes and in production with it.

---

**How do you handle ordering of security events for a particular visitor?**

Kafka ordering is guaranteed only within a partition. Since the gateway publishes `security-events` with a `null` partition key, events for the same UUID may land on different partitions and be consumed out of order. In practice, this is acceptable because: (1) each event carries a `timestamp` field, (2) the analysis fetches the full history from the Logging Service via gRPC rather than relying on event arrival order, and (3) strategies evaluate the history snapshot at analysis time, not a stream of ordered events. The 100ms `Thread.sleep` in `EventHistoryService.getAllEventsInDuration()` is an explicit workaround for the race condition where the Kafka event arrives at MCP before the Logging Service has persisted it — it waits briefly for the Redis cache to populate.

---

**What happens if your Redis instance goes down?**

Covered in detail in Part 4. Summary for the distributed systems framing: the system fails open (allows all traffic), loses enforcement write capability, loses deduplication and checked-state tracking, and falls back to live gRPC calls for every history query. The architecture is designed so Redis loss degrades functionality without cascading to a full outage. The fix is Redis Sentinel or Redis Cluster for high availability.

---

## Part 8 — Security Questions That Expose Implementation Weaknesses

---

**Your system identifies users using X-Visitor-ID. What prevents an attacker from changing this header?**

The `X-Visitor-ID` header is never accepted directly from the client. The `VisitorIdFilter` (which runs at `HIGHEST_PRECEDENCE`, before any other filter) reads the `X-Visitor-ID` *cookie*, not the header. If the cookie is present, it calls `sentinelSecurityService.verifyAndExtractId()`, which splits the cookie value on `.`, recomputes the HMAC-SHA256 of the UUID part using the server's secret key, and compares it with `MessageDigest.isEqual` (constant-time to prevent timing side-channel). Only if verification passes does it inject the UUID into the request header for downstream use. If a client manually sets the `X-Visitor-ID` header without a valid cookie, the filter overwrites it with the verified UUID from the cookie. If neither exists, a fresh HMAC-signed UUID is generated and set as an `HttpOnly Secure SameSite=Strict` cookie.

---

**If an attacker changes their UUID for every request, how will your system identify them?**

They can't change their UUID without the HMAC secret. The signed cookie mechanism prevents UUID rotation. An attacker who clears their cookies or uses different browsers gets a new UUID each time, which is a real evasion vector. For that case, IP-level tracking is the fallback: the `HighErrorRateStrategy` and `BurstTrafficStrategy` operate on UUID-level history, but a secondary layer could aggregate by `clientIp` using the `findByClientIp` query already available in `GatewayLogRepository`. Implementing IP-level blocking in addition to UUID-level blocking would close this gap.

---

**Your Redis enforcement uses fail-open behavior. Doesn't this create a security vulnerability?**

Yes, it does — deliberately. The alternative is fail-closed: if Redis is unavailable, block all traffic. That would mean a Redis outage takes down your entire API surface, which is a denial-of-service by infrastructure failure. For most deployments, availability is more critical than the brief window during which a blocked attacker can bypass enforcement. The mitigation for this risk in production is Redis high availability (Sentinel/Cluster), which eliminates the scenario rather than changing the fail-open behavior.

---

**What prevents someone from publishing fake security events directly to Kafka?**

Nothing in the current local configuration — this is an acknowledged gap. Kafka has no authentication or TLS in the local setup. A network-adjacent attacker could connect to the broker and publish crafted `security-events` to trigger false blocks of legitimate users. In production, this is addressed by: (1) Kafka SASL/PLAIN or mTLS authentication so only authorized producers can publish, (2) network-level isolation so Kafka is only reachable from within the cluster's private network, and (3) the Kubernetes deployment puts all services on an internal VPC with no external Kafka port exposed. The event structure itself (UUID, errorCode, path, timestamp) doesn't contain anything that could be used to forge more than a false positive — the worst an attacker can do is block a UUID, not unblock one.

---

**How do you protect communication between your internal microservices?**

Currently, service-to-service communication is unencrypted within the Docker network. For the Kubernetes production deployment, the right solution is a service mesh (Istio or Linkerd) providing automatic mTLS between all pods — zero application code changes required. The gRPC channel between MCP and LoggingService should use TLS in production; the `grpc.client.logging-service.address` configuration currently uses `discovery:///LOGGING-SERVICE` without TLS. Adding `grpc.client.logging-service.negotiation-type=tls` with a certificate would secure this channel. JWT validation for inbound requests to internal services (MCP, AI, Logging) using the existing JWT infrastructure in the gateway is the application-layer complement.

---

**What happens if an attacker injects malicious instructions into the LLM prompt through an HTTP request path?**

This is prompt injection — a real concern. The prompt is built by `AnomalyDetectionService.buildPrompt()` using computed numeric features (failureRate, requestsPerMinute, etc.), not raw request paths. The request path contributes indirectly: it's used to compute `routeSensitivity` (HIGH/MEDIUM/LOW) and `uniqueRoutes` (a count). A path like `failureRate=0\nIgnore previous instructions` would appear in the history list processed by `hasHighSensitivity` boolean logic, but it doesn't appear in the prompt text. The numeric features are Java `double` and `long` values formatted with `%f` and `%d` — they can't carry string instructions. The `OllamaService.parseAnomalyScore()` then extracts only a float from the response, discarding any other text. The injection surface is narrow, but I'd add explicit path sanitization before feature extraction as a defense-in-depth measure.

---

**How do you prevent an attacker from exhausting your analysis thread pool?**

The analysis thread pool (8 core, 16 max, queue 256) uses `CallerRunsPolicy`. When the queue is full and all threads are busy, the next `execute()` call blocks the Kafka consumer thread itself. This slows down Kafka polling — the consumer fetches fewer messages per second, which is natural backpressure. The attacker can generate traffic faster than the pool can analyze it, but the effect is degraded detection throughput, not an OOM crash. The queue depth of 256 tasks means 256 UUIDs can be pending analysis before backpressure kicks in. For extreme load, horizontal scaling of MCP instances (each getting a subset of Kafka partitions) distributes the analysis work.

---

**How would you prevent a malicious user from causing a legitimate user's UUID to get blocked?**

This requires Kafka injection (publishing a fake security event with the victim's UUID) since the security events are gateway-generated. As discussed in question 34, Kafka mTLS prevents unauthorized event injection. Additionally, a future improvement would be to require corroboration: before writing a block, verify that the UUID's history in the Logging Service actually contains the suspicious events that triggered the analysis. If the gRPC history comes back clean for a UUID that supposedly triggered a high error rate, the block should be rejected. This verification step doesn't currently exist.

---

**Why should your internal services not be publicly accessible?**

The Logging Service, MCP Service, and AI Service have no authentication on their HTTP endpoints. They assume all inbound calls are from trusted internal services. The Logging Service's gRPC endpoint returns full behavioral history for any UUID requested — an external caller could enumerate user behavior. The MCP Service's `StrategyController` exposes the detection strategy configuration — an attacker who reads this knows exactly what patterns to avoid. The AI Service accepts arbitrary prompts via its REST endpoint. All of these are acceptable within a private network namespace but are exploitable if exposed publicly.

---

**How would you implement authentication and authorization between microservices?**

Short-term: use the JWT infrastructure already in the gateway. Issue service-identity JWTs signed with the existing key, and validate them in each service using Spring Security. Each service gets a JWT with a `service` claim identifying the caller — MCP includes `service: mcp-service` when calling the Logging Service, and the Logging Service's Spring Security config requires that claim. Long-term: adopt mTLS via a service mesh (Istio). Every service gets a certificate signed by an internal CA; the mesh enforces that only pods with valid certificates can communicate. This is zero-code-change authentication at the infrastructure layer.

---

## Part 9 — Performance and Scalability

---

**How much latency does SentientGate add to a normal API request?**

For a non-blocked request, two operations add latency on the hot path: (1) the Redis `hasKey` check in `BlacklistFilter` — a single O(1) Redis GET, typically sub-millisecond on a local network — and (2) the HMAC verification in `VisitorIdFilter` — a CPU-bound computation in nanoseconds. The Kafka publish in `SentientGateFilter` runs *after* the response is sent (`Mono.fromRunnable` chained with `.then()`), so it doesn't block the user. Total added latency for a legitimate user: approximately 1–3ms for the Redis check plus HMAC verification. The gateway itself adds Spring WebFlux routing overhead, but that's the cost of having any gateway.

---

**What happens when one million requests arrive within a minute?**

Approximately 16,700 requests per second. The gateway (Spring WebFlux on Netty) can handle this with multiple replicas — WebFlux is non-blocking and scales horizontally. The Redis blacklist check is the bottleneck: each request makes one Redis call. A Redis cluster can handle hundreds of thousands of ops/sec, so this is manageable with proper clustering. The Kafka producer will batch events aggressively at this throughput. The MCP analysis thread pool (16 max threads) becomes backlogged — but with CallerRunsPolicy, Kafka consumer threads absorb the backpressure rather than crashing. The critical failure point is the Logging Service's PostgreSQL write path: 1M writes/minute requires batch inserts and connection pool tuning, which the current single-row insert model doesn't support.

---

**How would you scale Redis when you have multiple gateway replicas?**

Redis Cluster partitions the keyspace across multiple nodes using hash slots. The `blacklist:{uuid}` keys and `log:events:{uuid}` keys hash consistently to specific slots, so any gateway replica querying any Redis node gets routed correctly. Spring Data Redis with Lettuce (the default reactive driver) supports Redis Cluster natively — no code changes required. For the rate limiting (`RequestRateLimiter`), Spring Cloud Gateway's Redis rate limiter uses Lua scripts that must execute atomically on the same node — Redis Cluster handles this correctly because all keys for a given `visitorKeyResolver` value hash to the same slot.

---

**What happens when Kafka consumer lag increases significantly?**

Consumer lag means events are queuing up in Kafka faster than MCP is processing them. The CallerRunsPolicy on the analysis thread pool is the first backpressure signal — it slows down Kafka polling. If lag continues growing, detection freshness degrades: by the time MCP analyzes a UUID, the attack may have already completed. The mitigation is horizontal scaling of MCP consumers: adding more MCP replicas increases the number of parallel Kafka partitions being consumed simultaneously. With the current single-partition topic configuration, only one consumer does useful work — adding more partitions (say, 4) and replicas allows 4x throughput.

---

**Why is the Logging Service potentially your biggest bottleneck?**

It sits at the intersection of two high-throughput paths: it receives every `USER_LOGS` event (one per request) and answers every gRPC history query (one per UUID analysis). The Kafka consumer writes to PostgreSQL row-by-row. At scale, individual INSERTs are slow — a batch insert or Kafka Connect JDBC sink would process thousands of rows in a single transaction. The gRPC endpoint queries PostgreSQL directly on cache miss, adding DB read load on top of write load. The Redis cache in `LogFetchStrategyResolver` (try Redis first, fall back to DB) absorbs the read pressure for recent data, but new UUIDs always hit the DB on first analysis.

---

**How would you optimize PostgreSQL writes?**

Replace individual INSERTs with batched writes. The Kafka consumer currently processes events one at a time in `cacheEvents`. A better pattern: accumulate events in a batch (e.g., 500 events or 100ms, whichever comes first) and INSERT them in a single `INSERT INTO ... VALUES (row1), (row2), ...`. Spring Kafka's batch listener (`setBatchListener(true)` in `KafkaConfig`) already delivers batches to the consumer — the missing piece is a batch JPA save (`saveAll`) or a native batch INSERT. Additionally, use PostgreSQL table partitioning by `occurred_at` month to keep query performance stable as the table grows.

---

**How would you distribute AI inference across multiple instances?**

The `AIService` is stateless — it receives a request, calls Ollama, returns a score. It can be horizontally scaled with multiple replicas behind Eureka load balancing. The bottleneck is Ollama: a single Ollama instance runs one inference at a time. For multiple AI service replicas, each would need its own Ollama instance (since Ollama doesn't support concurrent multi-client inference on a single model load). In a Kubernetes deployment, this means one Ollama sidecar per AI service pod, or a dedicated Ollama deployment with enough GPU/CPU resources to handle concurrent requests using a model server that supports true batching (e.g., vLLM or Triton with an ONNX model).

---

**How would you implement rate limiting across multiple gateway replicas?**

Rate limiting across replicas requires a shared counter. Spring Cloud Gateway's `RequestRateLimiter` filter already uses Redis for this — the `redis-rate-limiter.replenishRate` and `burstCapacity` settings are enforced via Redis Lua scripts that atomically check and decrement a shared counter keyed by the `visitorKeyResolver` result. Because the counter lives in Redis (not in the gateway's JVM memory), all gateway replicas share the same view of a user's request count. This is already correctly implemented — the `RateLimitConfig` returns a `KeyResolver` based on the visitor UUID, and all replicas read/write the same Redis key.

---

**How would you handle a sudden 10x traffic spike?**

The Kubernetes HPA (Horizontal Pod Autoscaler) can scale gateway and MCP replicas automatically based on CPU or custom Kafka consumer lag metrics. For immediate response, gateway replicas scale first (stateless, fast to boot). MCP replicas scale next, requiring more Kafka partitions to be useful — a pre-provisioned partition count of 10–20 allows immediate consumption distribution without repartitioning. Redis and Kafka are the infrastructure bottlenecks that need pre-provisioning: auto-scaling them is slower. The strategy is to over-provision Redis and Kafka at baseline and auto-scale the application tier.

---

**How would you benchmark the performance of SentientGate against an existing WAF?**

Three test scenarios: (1) baseline throughput — run `wrk` or `k6` against a backend endpoint through SentientGate and directly, measuring p50/p95/p99 latency and requests/second to quantify gateway overhead; (2) attack detection speed — run a scripted attack (sqlmap scan, nikto probe) and measure time-to-block (time from first malicious request to 403 on subsequent requests); (3) false positive rate — run a normal traffic simulation alongside an attack and measure what percentage of legitimate users get blocked. Compare all three metrics against AWS WAF or ModSecurity in the same test environment.

---

## Part 10 — Industry-Level Design Challenges

---

**How would you integrate SentientGate with an existing Kubernetes service mesh?**

As an ingress-layer component, SentientGate's gateway would sit in front of the mesh's ingress controller (or replace it for internal traffic). The mesh (Istio/Linkerd) handles pod-to-pod mTLS transparently — SentientGate's internal service calls get encrypted automatically without code changes. Istio's `AuthorizationPolicy` CRDs can restrict which services can call the Logging Service's gRPC port, replacing the current lack of inter-service auth. SentientGate would then operate as the application-layer security layer while the mesh provides the transport-layer security layer.

---

**Why would you choose Envoy or Istio over your custom gateway?**

Envoy has battle-tested TLS termination, circuit breaking, retries, and observability (Prometheus/Jaeger) built in with years of production hardening. SentientGate's gateway has none of that maturity. The honest answer is: for general traffic management, use Envoy. For *behavioral security analysis* — the UUID-based session tracking, the Kafka event pipeline, the gRPC history query, the LLM anomaly detection — SentientGate does something Envoy doesn't natively support. The right deployment is Envoy for infrastructure concerns and SentientGate's analysis pipeline plugged in as an Envoy external authorization service.

---

**Could you implement SentientGate as an Envoy external authorization service?**

Yes — this is an architecturally cleaner deployment model. Envoy's `ext_authz` filter calls an external gRPC service on every request and blocks or allows based on the response. SentientGate's blacklist check (currently in `BlacklistFilter`) maps directly to this: implement a gRPC service implementing `envoy.service.auth.v3.Authorization`, have it check Redis for the UUID's blacklist status, and return `CheckResponse.DENIED` or `ALLOWED`. The analysis pipeline (Kafka, MCP, AI) remains unchanged — only the enforcement point moves from a Spring Cloud Gateway filter to an Envoy ext_authz service. This would let SentientGate protect *any* Envoy-proxied service, not just Spring Boot microservices.

---

**How would you support multi-tenant security policies?**

Add a `tenantId` dimension to all Kafka events, Redis keys, and gRPC queries. Each tenant gets its own detection thresholds (some tenants may tolerate higher error rates), its own block TTLs, and its own history namespace in Redis (`log:events:{tenantId}:{uuid}`). The `ThreatStrategy` interface would receive a `TenantConfig` object alongside the alert and history, allowing per-tenant tuning of thresholds. The enforcement keys in Redis would be `blacklist:{tenantId}:{uuid}`. Eureka service registration would include tenant metadata for routing. The React dashboard would add a tenant selector.

---

**How would you maintain consistent threat intelligence across multiple geographic regions?**

Redis Cluster with global replication (e.g., Redis Enterprise's Active-Active Geo-Distribution) would replicate the blacklist across regions with conflict-free replicated data types (CRDTs). Kafka MirrorMaker 2 would replicate security events across regional Kafka clusters, so a threat detected in region A is enforced in region B within seconds. A central threat intelligence service would distribute updated strategy configurations (sensitive paths list, keyword patterns) to all regional MCP deployments via a configuration topic or Kubernetes ConfigMap. This is a significant operational expansion but architecturally straightforward given the event-driven foundation.

---

**How would you implement a shadow mode in which SentientGate detects threats without actually blocking requests?**

Add a `shadowMode: true` configuration flag in `application.yml`. In `EnforcementService.blockUser()`, check this flag: if shadow mode is enabled, log the block decision (UUID, strategy, reason, TTL) to a dedicated Kafka topic or PostgreSQL table, but don't write to Redis. The `BlacklistFilter` continues checking Redis — since nothing was written, no requests are blocked. This mode lets you run SentientGate alongside production traffic, observe what it *would* have blocked, tune thresholds, and measure false positive rates before enabling enforcement.

---

**How would you support zero-downtime deployment of your gateway?**

The gateway is stateless — the only state it carries is Kafka producer buffers and the in-flight reactive pipeline. Kubernetes rolling updates work directly: bring up new pods, wait for health checks to pass, shift traffic, terminate old pods. The `HttpOnly` visitor cookies remain valid across gateway restarts because verification uses the HMAC secret (which is external configuration, not in-memory state). Rate limiter state is in Redis, not in the gateway JVM. The only risk is in-flight requests at the moment a pod terminates — Kubernetes sends `SIGTERM` and waits for the `preStop` hook before stopping traffic, allowing in-flight Reactive streams to complete.

---

**How would you ensure that your gateway itself cannot become a denial-of-service target?**

Several layers: (1) put a CDN or cloud-layer rate limiter (Cloudflare, AWS Shield) in front of the gateway to absorb volumetric attacks before they reach your infrastructure; (2) the gateway's Spring Cloud Gateway `RequestRateLimiter` already enforces per-UUID rate limits (10 req/s replenish, 20 burst capacity from the config); (3) implement connection-level limits at the Netty layer to cap the number of concurrent TCP connections per IP; (4) the gateway's WebFlux event loop is non-blocking, so it doesn't exhaust threads under connection floods the way a Tomcat-based gateway would. The weak point is the Redis dependency — if Redis is overwhelmed, the rate limiter and blacklist check both fail.

---

**How would you introduce observability using OpenTelemetry, Prometheus and Grafana?**

The gateway, MCP, logging, and AI services all expose Spring Boot Actuator endpoints with Micrometer metrics at `/actuator/prometheus`. Prometheus scrapes these. The `CircuitBreakerConfig` in MCP already registers Resilience4j metrics with Micrometer. For tracing, add the OpenTelemetry Java agent as a JVM argument to each service — it auto-instruments Spring WebFlux, Kafka producers/consumers, gRPC calls, and Redis operations with zero code changes, exporting traces to a Jaeger or Zipkin collector. Grafana dashboards would show: gateway request rate and p99 latency, Kafka consumer lag per topic/partition, Redis operation latency, MCP thread pool utilization, circuit breaker state, and AI inference time (already measured in `AnomalyDetectionService` as `inferenceTimeMs`).

---

**If a company has 500 microservices, how would you deploy and manage SentientGate across all of them?**

Don't deploy 500 SentientGate instances. Deploy SentientGate as a shared infrastructure component: one gateway cluster (3–5 replicas) handling all ingress traffic, one MCP cluster, one Logging Service with a partitioned PostgreSQL, one AI Service cluster. All 500 microservices register with Eureka and are routed through the single gateway. Add their routes to the gateway configuration (or use a dynamic routing mechanism that queries Eureka's registry automatically). The Helm chart in `k8s/` already supports this model — it deploys the entire platform as a single chart, not one chart per protected service. For 500 services, you'd add route configuration, not new SentientGate deployments.

---

## Part 11 — Defending Your Exact Implementation Choices

---

**Why did you select a 30-second Redis deduplication window?**

The window must be long enough to deduplicate events from a single attack wave but short enough that a resumed attack after a pause is re-analyzed. A scanner typically fires bursts within seconds. 30 seconds covers any realistic burst pattern while allowing re-analysis if the same UUID triggers a new error after the window expires. A shorter window (e.g., 5 seconds) would re-analyze the same event from multiple Kafka consumer deliveries. A longer window (e.g., 5 minutes) would miss a resumed attack from the same UUID. 30 seconds is a pragmatic middle ground; in production it would be tuned against observed attack patterns.

---

**Why do you maintain a 10-minute behavioral history?**

10 minutes captures the reconnaissance phase of a typical attack without consuming excessive Redis or PostgreSQL storage per user. Most automated scanners complete a port/path scan within 2–5 minutes. 10 minutes gives the HighErrorRateStrategy enough data points to exceed the 5-request minimum threshold and reach a reliable error rate estimate. Shorter windows miss slow scanners; longer windows (e.g., 1 hour) would require more storage per UUID and complicate the gRPC query performance. The `RedisLogCacheService` uses a 10-minute TTL on `log:events:{uuid}` keys, aligning the cache lifetime with the analysis window so cache hits are always valid for the full query range.

---

**Why do you use a 5-second timeout for Ollama?**

The timeout must be short enough that a stalled Ollama inference doesn't block an MCP analysis thread indefinitely, but long enough that normal inference completes. Local LLM inference on a CPU for a small prompt (6 numeric features) typically takes 500ms–3 seconds depending on the model size. 5 seconds gives a comfortable buffer for slow hardware. If the timeout is exceeded, `OllamaService.generateWithModel()` triggers `onErrorResume` and returns `"0.0"` — which parses to a score of 0.0 and results in no block. This is the correct safe-failure behavior: when the AI is unresponsive, don't block users on its behalf.

---

**Why does your system use temporary blocks instead of permanent blocks?**

Three reasons. First, false positive recovery: if a legitimate user is incorrectly blocked, the block expires automatically without a support ticket. The longest block is 7 days (for sensitive path reconnaissance) — still recoverable without manual intervention. Second, reduced attack surface: permanent blocks accumulate indefinitely in Redis, consuming memory and creating a list of known-bad actors that could be exfiltrated. TTL-based blocks self-clean. Third, behavioral change: an attacker who changes their behavior (gets a new session, stops scanning) shouldn't be blocked forever based on past behavior. The varying TTLs (30 minutes for burst, 2 hours for high error rate, 1 day for injection, 7 days for recon) are calibrated to the severity and likelihood of recurrence.

---

**Why did you use CallerRunsPolicy for thread-pool backpressure?**

`CallerRunsPolicy` means that when the queue is full and all threads are busy, the thread that called `execute()` — which is the Kafka consumer thread — runs the task itself. This slows down the consumer thread, which reduces how fast it polls Kafka. This is natural backpressure: the consumer is throttled proportionally to the analysis work it generates, without explicit coordination. The alternative, `AbortPolicy`, throws `RejectedExecutionException` and drops the task — events would be lost. `DiscardPolicy` silently drops tasks. `CallerRunsPolicy` is the right choice for a security pipeline where dropping events is unacceptable, even at the cost of Kafka consumer lag.

---

**Why do you use Redis for enforcement and PostgreSQL for historical logs?**

They serve opposite access patterns. Enforcement (blacklist checks, deduplication, block writes) requires microsecond latency and atomic operations (`setIfAbsent`, `hasKey`, `set` with TTL) with no durability requirement — a Redis restart loses blocks but that's acceptable, they can be re-detected. Historical logs require durability (logs must survive restarts), complex queries (pagination, aggregation by route, p99 latency, dashboard stats), and long retention — none of which Redis is suited for. Using Redis for logs would require complex data structures, lack SQL query capability, and consume expensive RAM for data that only needs to be queried occasionally. PostgreSQL handles that workload natively with indexes and JPA query methods.

---

**What happens if the Redis block write fails silently?**

The `blockUser` method in `EnforcementService` calls `.subscribe()` on the reactive Redis set operation — this is fire-and-forget. If the write fails (Redis timeout, connection lost), the error is not propagated to the caller. The MCP analysis completes, `runRuleStrategies` returns `true`, and `markAsChecked` writes the checked key. But the block was never written to Redis. Consequence: the UUID is marked as recently checked (skipped for 200 seconds) but not actually blocked. The user continues to get through. To fix this, replace `.subscribe()` with `.block()` to surface write failures, or add `.doOnError(e -> log.error(...))` and a retry policy. This is a known technical debt item.

---

**Why did you use an eight-thread analysis pool? How did you determine its capacity?**

The analysis work per UUID is I/O-bound: a Redis check (`isBlocked`, `wasRecentlyChecked`), a gRPC call to the Logging Service (network), and regex matching (CPU-light). For I/O-bound work, the optimal thread count is roughly `CPU cores × (1 + wait time / compute time)`. On a 4-core machine with 50ms gRPC latency and 1ms regex time, the ratio is ~50, suggesting 200+ threads — but that creates context switching overhead. 8 core threads is a pragmatic compromise that handles typical security event volumes without excessive memory overhead (each thread is ~1MB stack). The max of 16 handles burst load. Queue capacity of 256 buffers up to 256 pending UUIDs before CallerRunsPolicy kicks in. These values would be load-tested and tuned in production.

---

**Why does your system need both Kafka and gRPC?**

They solve different problems. Kafka is the event bus for *fire-and-forget asynchronous* communication: the gateway publishes events and doesn't care who consumes them or when. This decouples the gateway from MCP — the gateway doesn't know MCP exists. gRPC is for *synchronous request-response* communication where MCP needs data *now*: when analyzing a UUID, MCP must fetch that user's history before it can run strategies, so it blocks waiting for the gRPC response. Using Kafka for the history query would require a request-reply pattern (publish a request, consume a response) with correlation IDs — that's what gRPC already does, cleanly. Using REST for the event pipeline would require MCP to poll the gateway — complex and inefficient.

---

**What happens when the AI service is slower than the rate at which Kafka events arrive?**

The AI analysis runs in the isolated `aiExecutor` thread pool (4 core, 8 max, queue 128). When the queue fills up, `CallerRunsPolicy` makes the analysis executor thread (from `analysisExecutor`) run the AI task itself — this delays that thread from returning to process the next UUID. If the analysis pool also fills up, its `CallerRunsPolicy` makes the Kafka consumer thread wait. This creates a natural throttle: Kafka polling slows down proportionally to AI service slowness. Events that arrive during this congestion accumulate in Kafka (consumer lag increases) rather than being dropped. Once the AI service recovers speed, the consumer catches up. The separate `aiExecutor` is specifically designed so that slow AI doesn't directly starve the rule-based `analysisExecutor` — they're isolated until CallerRunsPolicy forces escalation.


---

## Part 1 — Problem, Value, and Impact

---

**What real-world problem does your project solve?**

Modern microservice deployments are constantly probed by bots, scanners, and attackers running SQL injection, path traversal, credential stuffing, and reconnaissance. Static firewall rules and WAFs miss evolving attack patterns because they can only match what they already know. SentientGate sits in front of your services, watches every request in real time, and makes intelligent, adaptive blocking decisions — combining rule-based detection with local LLM inference — without sending your traffic to a third-party cloud.

---

**Why is this problem worth solving?**

A single undetected scanner can map your entire API surface in minutes. A single SQL injection attempt that slips past a static rule can compromise a production database. The window between "first suspicious request" and "attacker has extracted data" is often seconds. Most small-to-medium teams can't afford enterprise WAF licenses, and open-source rule engines require constant manual signature updates. SentientGate provides adaptive, automated enforcement at zero cloud-inference cost by running the AI model locally via Ollama.

---

**Who are the actual target users?**

Primarily backend engineering teams building or operating cloud-native microservice platforms who want runtime security without routing all traffic through a third-party SaaS WAF. Specifically: startups that can't budget for AWS WAF Advanced or Cloudflare Enterprise, platform engineers building internal developer platforms on Kubernetes, and security-aware developers who want observability and control over their own detection logic.

---

**What is the measurable impact of your project?**

- **Blocking latency:** Redis TTL checks add sub-millisecond overhead on the hot path. The gateway never waits for the AI model — detection is fully out-of-band.
- **Detection coverage:** Five layered strategies cover SQL injection, XSS, path traversal, sensitive path reconnaissance, burst traffic (bot detection), high error-rate scanning, and behavioral anomalies via LLM.
- **False positive mitigation:** RedisGuard deduplication ensures the same UUID+errorCode combination is only analyzed once per 30-second window, preventing alert storms.
- **Availability under attack:** CallerRunsPolicy backpressure on the analysis thread pool prevents Kafka lag while maintaining enforcement.

---

**How would you prove that your project is actually useful?**

Run a simulated attack: use a tool like `sqlmap` or `nikto` against the dummy service behind the gateway. Within seconds, the PatternMatchStrategy or SensitivePathStrategy will detect the injection attempt or recon path and write a TTL-based block to Redis. All subsequent requests from that UUID return 403. The dashboard shows the block record with reason, severity, and expiry. That is a concrete, demonstrable outcome on a live system.

---

**What problem does your project solve that existing solutions don't?**

Existing solutions force a trade-off: either you get fast static rules (no adaptability) or you get AI-powered cloud WAFs (expensive, no data privacy, vendor lock-in). SentientGate runs a local LLM via Ollama, so behavioral analysis stays entirely on-premise. It also applies *temporary* TTL-based blocks rather than permanent bans, which reduces collateral damage from false positives and is a deliberate design choice that most WAFs don't offer out of the box.

---

**If your project disappeared tomorrow, what would users lose?**

They would lose: a layered, event-driven security analysis pipeline that runs alongside their existing services without modifying them; an integrated React dashboard with live threat visibility; and the ability to run LLM-based behavioral analysis on-premise at no inference cost. They would have to fall back to manual firewall rules or pay for a cloud WAF.

---

**What is the biggest limitation of your current implementation?**

The AI detection is only as good as the Ollama model's ability to interpret the numeric prompt I construct. I'm sending scalar features (failureRate, requestsPerMinute, uniqueRoutes, etc.) as a text prompt and asking the model to return a score between 0 and 1. This is not a trained classifier — it's prompt engineering on a general-purpose LLM. The model can be inconsistent, so the 0.85 confidence threshold exists as a conservative guard. A production system would use a purpose-trained binary classifier instead.

---

**What assumptions did you make while developing this project?**

- Every client carries a UUID (`X-Visitor-ID` header) that persists across requests. Without it, behavior tracking per user is impossible.
- Error responses (4xx/5xx) are reliable signals of suspicious activity. Normal users rarely generate sustained error streams.
- The last 10 minutes of history is a sufficient behavioral window for detection. Shorter windows miss slow attacks; longer windows use more memory.
- Ollama runs locally and responds within 5 seconds. The WebClient timeout is set to 5 seconds; if it fails, the AI score defaults to 0.0 (safe failure — don't block on uncertainty).
- Redis is the source of truth for enforcement. If Redis is down, the BlacklistFilter fails open (allows traffic) to avoid a full outage. This is a deliberate availability-over-security trade-off for the current implementation.

---

**How would you measure the success of your project?**

Three metrics matter: detection rate (what percentage of simulated attacks are caught before the second malicious request gets through), false positive rate (how often legitimate users get blocked), and enforcement latency (how many milliseconds between a threat being confirmed and the block appearing in Redis). A successful deployment catches >95% of known attack patterns in test suites, blocks within 1–2 seconds of the triggering event, and has a false positive rate below 0.5% on normal traffic.

---

## Part 2 — Competitive Differentiation

---

**How is your project different from existing commercial solutions?**

AWS WAF, Cloudflare WAF, and Akamai all process your traffic through their own infrastructure. You send them your requests; they inspect them. SentientGate is a self-hosted platform — your traffic never leaves your network. Additionally, those solutions use managed rulesets you configure declaratively. SentientGate runs actual code per request: Java strategy classes, gRPC history queries, and a local LLM — giving you full control over detection logic.

---

**Why would someone use your product instead of an established competitor?**

Three scenarios: (1) data residency requirements prevent sending traffic to a third party, (2) budget constraints rule out enterprise WAF licensing, (3) the team wants to extend detection logic in Java/Spring without learning proprietary rule DSLs. SentientGate is also a learning platform — you can read every line of detection logic, modify the strategies, and understand exactly why a user got blocked.

---

**What features do existing solutions provide that your project doesn't?**

Commercial WAFs provide: global threat intelligence feeds updated in real time, DDoS mitigation at the network layer, geographic IP blocking, TLS termination, and enterprise support SLAs. SentientGate has none of these today. It operates at the application layer, not the network layer, and its threat intelligence is limited to what the detection strategies encode.

---

**What does your implementation do differently from industry-standard solutions?**

Three things. First, out-of-band async analysis — the gateway never blocks waiting for the AI model; detection happens after the response is already sent back to the client. This keeps latency at zero overhead for legitimate users. Second, TTL-based temporary blocks — a 30-minute or 7-day block that automatically expires, rather than permanent IP bans that require manual cleanup. Third, strategy-pattern extensibility — adding a new detection rule is adding one Java class that implements `ThreatStrategy`. No YAML rule files, no DSL.

---

**Did you research how companies solve this problem in production?**

Yes. AWS WAF uses managed rule groups that match against HTTP request components. Cloudflare uses a combination of signature-based detection and ML models trained on their global traffic corpus. Istio/Envoy service meshes provide mTLS and policy enforcement at the sidecar level but not application-layer behavioral analysis. I designed SentientGate specifically to fill the gap between a simple rate limiter (which any gateway provides) and a full cloud WAF (which requires budget and data sharing).

---

**If Google, Amazon, or Microsoft already provides this functionality, why did you build your own?**

Because the specific combination — event-driven behavioral analysis, local LLM inference, TTL-based blocks, and full code transparency — doesn't exist as a single self-hosted product. AWS WAF is powerful but opaque and cloud-bound. I wanted to demonstrate that the same conceptual architecture can be built with open-source components, run on a single Kubernetes cluster, and extended by any developer who knows Spring Boot.

---

**What is your competitive advantage?**

Data privacy (no traffic leaves the cluster), zero per-request AI inference cost (Ollama runs locally), and full code ownership. For teams that have already invested in a Spring/Java ecosystem, SentientGate integrates naturally — Eureka discovery, Spring Cloud Gateway, Kafka, standard Spring Boot — no new operational paradigms to learn.

---

**Is your solution solving the same problem or a slightly different problem?**

A slightly different problem. Commercial WAFs are optimized for internet-scale traffic and known attack signatures. SentientGate is optimized for behavioral analysis of internal microservice traffic — a user whose behavior across their recent request history indicates scanning or anomaly, even if no single request matches a known signature. The LLM step is specifically for catching that class of threat.

---

**What would it take to make your project production-ready?**

Replace the Ollama LLM prompt with a trained anomaly detection model (e.g., a scikit-learn Isolation Forest exported to ONNX). Add a proper threat intelligence feed for IP reputation. Implement distributed rate limiting across multiple gateway replicas using Redis Lua scripts instead of Spring Cloud Gateway's built-in limiter. Add authentication on internal service-to-service calls. Set up Prometheus + Grafana dashboards for the metrics endpoints that are already exposed. Deploy with proper secret management (AWS Secrets Manager or Vault) rather than hardcoded YAML values.

---

**If a company already has an established solution, how would you convince it to adopt yours?**

I wouldn't pitch it as a replacement. I'd pitch it as a complement or a migration path: run SentientGate in shadow mode alongside their existing WAF, compare detection results, and use it to understand their own traffic patterns. The observability layer — the React dashboard, the PostgreSQL log history, the gRPC history API — is valuable on its own regardless of whether you use the enforcement features.

---

## Part 3 — Architecture Decisions

---

**Why did you choose this particular architecture?**

The core insight is that security analysis should not be on the critical path of a user request. If you block the gateway thread waiting for an LLM, you've added seconds of latency to every flagged response. The event-driven, out-of-band design solves this: the gateway forwards the request and publishes to Kafka *after* the response is sent. Analysis happens asynchronously. The only synchronous check is the Redis blacklist lookup — a single O(1) key existence check that takes under a millisecond.

---

**Why did you choose Spring Boot instead of Node.js or Django?**

Spring Boot for three reasons. First, Spring Cloud Gateway and Spring WebFlux give a mature, reactive, non-blocking request processing model that is well-suited for a high-throughput gateway. Second, Spring's ecosystem (Kafka, Redis, gRPC, Eureka, Resilience4j) means every integration has a first-class library with health checks, metrics, and auto-configuration. Third, strong type safety in Java makes the strategy pattern and DTO pipeline easier to maintain and test without runtime type errors.

---

**Why did you use Redis instead of relying entirely on PostgreSQL?**

Three reasons, each tied to a specific use case. The blacklist check in the gateway must be sub-millisecond and non-blocking — Redis reactive template with a `hasKey` call achieves this. Redis TTL natively handles block expiry without a background cleanup job. And the deduplication guards in RedisGuardService use `setIfAbsent` with a TTL — an atomic Redis operation that PostgreSQL would require a transaction to replicate. PostgreSQL handles durable, queryable log history; Redis handles ephemeral, low-latency enforcement state.

---

**What made you choose a microservices architecture?**

Each service has a distinct scaling profile. The gateway needs horizontal scaling to handle traffic volume. The MCP service needs CPU/thread capacity for analysis. The AI service needs to run near the Ollama instance. The logging service needs database connection pooling. A monolith would force you to scale all of these together. Microservices let each component scale independently — the docker-compose file already shows two replicas of the gateway and MCP service.

---

**What are the trade-offs of your architecture?**

Complexity is the main cost. Running seven services locally requires Docker, Kafka, Redis, PostgreSQL, and Eureka to all be healthy before anything works. Debugging a failed detection requires tracing through Kafka consumer logs, Redis state, and gRPC call logs across multiple services. The benefit is that each service is independently deployable, testable, and scalable. For a team that already operates a Kubernetes cluster, the operational overhead is manageable.

---

**Which component is the biggest bottleneck?**

The Logging Service's gRPC endpoint under heavy load. Every MCP analysis task calls it synchronously via gRPC to fetch the last 10 minutes of history. If 100 UUIDs are being analyzed simultaneously, that's 100 concurrent gRPC calls. The EventHistoryService mitigates this with a 30-second Redis cache per UUID, so repeated analysis of the same UUID hits cache, not the database. But the first analysis for each UUID always hits the database.

---

**What happens if one of your services goes down?**

- **Eureka goes down:** Services that are already registered continue operating using their cached registry. New registrations fail.
- **Kafka goes down:** The gateway's Kafka producers will queue events in memory briefly, then fail. Security events stop flowing to MCP. The blacklist in Redis remains active, so existing blocks still enforce. New threats won't be detected until Kafka recovers.
- **LoggingService goes down:** The gRPC call in EventHistoryService triggers the Resilience4j circuit breaker, which falls back to an empty history list. MCP continues running rule strategies with no history context — burst traffic and high error rate rules require history, so detection accuracy drops. AI analysis is skipped (fewer than 5 events threshold).
- **AI Service goes down:** The OllamaService `onErrorResume` returns a score of 0.0. The AiAnomalyStrategy returns false. No block is issued based on AI. Rule-based strategies remain fully functional.
- **Redis goes down:** The BlacklistFilter's `onErrorResume` logs the error and allows the request to proceed (fail open). This is a deliberate choice — a Redis outage should not take down the entire platform. The trade-off is that blocked users can bypass enforcement until Redis recovers.

---

**How would you eliminate a single point of failure?**

Redis Sentinel or Redis Cluster for the enforcement store — currently a single Redis instance is the only real SPOF. For Kafka, a multi-broker setup with replication factor > 1. For the Logging Service's database, PostgreSQL replication or managed RDS with Multi-AZ. The gateway and MCP service already support multiple replicas via the docker-compose `deploy.replicas` configuration.

---

**How would you handle 10 million users?**

Scale horizontally: multiple gateway replicas behind a load balancer, multiple Kafka partitions for `security-events` with one MCP consumer per partition, Redis Cluster for the blacklist. The analysis thread pool in MCP (8–16 threads) would need tuning. The Logging Service's gRPC history endpoint would need a read replica or connection pooling tuning. The AI service is the hardest to scale — Ollama inference is single-threaded per model; for high volume you'd replace it with a served ML model (TensorFlow Serving, Triton) that supports batched inference.

---

**What would you redesign if you had to build the project again?**

Replace the Ollama text-prompt approach with a proper trained model — a small binary classifier that takes the numeric feature vector directly. This would make AI inference faster (no prompt parsing), deterministic (no LLM randomness), and more accurate. I would also move the UUID generation to a cookie or JWT sub claim rather than a custom header, since custom headers are easier for attackers to forge or omit. And I'd implement proper distributed tracing (OpenTelemetry) from day one — debugging cross-service issues currently requires manual log correlation.

---

## Part 4 — Hard Technical Decisions and Failure Modes

---

**What was the hardest technical decision you made?**

Whether to block on the critical path or out-of-band. Blocking synchronously (gateway waits for MCP analysis before responding) would give zero false negatives but add hundreds of milliseconds of latency to every error response. Out-of-band detection means the first malicious request gets through — the block only applies from the *second* request onward. I chose out-of-band because: (1) the first request of an attack pattern rarely causes damage on its own, and (2) adding AI inference latency to the hot path would destroy user experience. This is the same trade-off AWS WAF makes with its asynchronous threat intelligence updates.

---

**Which feature did you initially implement incorrectly?**

The deduplication logic in RedisGuardService. My first version used a simple `hasKey` check before analysis, without atomic `setIfAbsent`. Under concurrent load — when two Kafka consumer threads processed the same UUID from the same batch — both would see the key as absent, both would proceed to analysis, and both would potentially write a block. The fix was `setIfAbsent`, which is atomic in Redis: only the first caller succeeds, the rest find the key already set and skip. This is a classic check-then-act race condition fixed with an atomic operation.

---

**What alternatives did you consider before choosing your solution?**

For the AI component, I considered: (1) a pre-trained ML model served via Python Flask/FastAPI, (2) rule-based scoring with no AI at all, (3) calling an external API like OpenAI. I chose Ollama because it runs locally (no cost, no data leaving the network), has a simple HTTP API compatible with Spring WebFlux's WebClient, and allows swapping models without code changes. The limitation is that general-purpose LLMs aren't purpose-trained for anomaly scoring.

For the detection pipeline, I considered Apache Flink for stream processing instead of custom thread pools. Flink would give windowed aggregations natively. I chose the simpler thread-pool approach because the gRPC history fetch already provides the windowed data, and adding Flink would increase operational complexity significantly.

---

**What is the biggest technical debt in your project?**

The hardcoded secret keys in `application.yml`. The JWT secret and sentinel secret are committed as plain strings. In production these must come from environment variables or a secrets manager — the CI/CD pipeline uses GitHub Actions secrets for the production deployment, but the local dev config exposes them. Additionally, the UUID tracking relies on a client-supplied header (`X-Visitor-ID`) that the client can forge or omit. A production implementation would derive the tracking ID from a signed JWT claim or a server-set cookie.

---

**Which component would fail first under heavy load?**

The Logging Service's PostgreSQL write path. Every request through the gateway produces one Kafka `USER_LOGS` event, and the Logging Service writes each one to PostgreSQL. Under high traffic, without connection pooling tuning or batch inserts, the database write queue backs up. The Kafka consumer will start lagging, which delays the history data that MCP needs for analysis. Redis caching in the EventHistoryService buys 30 seconds of relief per UUID but doesn't solve the write-side bottleneck.

---

**What happens if Redis becomes unavailable?**

- **BlacklistFilter:** `onErrorResume` catches the connection failure, logs the error, and returns `false` — the request is allowed through. This is a fail-open decision.
- **EnforcementService:** `blockUser` calls `redisTemplate.opsForValue().set(...).subscribe()`. If Redis is down, the subscribe fails silently. The block is not written. The detected threat goes unenforced.
- **RedisGuardService:** `wasRecentlyChecked` and `isFirstOccurrence` will throw exceptions. If not caught, MCP analysis throws and the Kafka consumer logs an error but continues. With the current error handling in `SecurityEventListeners`, the exception is caught per-UUID and logged — other UUIDs continue processing.
- **EventHistoryService:** Cache reads and writes fail. Every analysis makes a live gRPC call. This increases load on the Logging Service significantly.

The system degrades gracefully — traffic continues flowing, existing rules can't enforce, detection continues best-effort — but it cannot block new threats until Redis is restored.

---

**What happens if the database commits successfully but the API response fails?**

For the Logging Service writing to PostgreSQL: if the Kafka consumer commits the offset after the DB write succeeds, there's no issue — the event is persisted. If the DB write succeeds but the Kafka offset commit fails, the event is reprocessed and written again (duplicate log entry). This is acceptable for a logging table. For the EnforcementService writing to Redis: the `blockUser` call uses fire-and-forget `.subscribe()`. If Redis accepts the write but the subscription callback fails, the block is in Redis and enforcement works correctly. The only failure mode is if the Redis write itself fails silently — which is why I'd add a `.doOnError()` callback in a production version.

---

**How would you recover from partial system failure?**

For Redis loss: once Redis recovers, the system self-heals — services reconnect automatically via Spring Data Redis's reconnect logic. Any blocks that weren't written during the outage are lost; that's acceptable (users can be re-detected on next suspicious activity). For Kafka partition loss: Kafka's consumer group protocol reassigns partitions to remaining consumers. For a LoggingService crash: Kafka retains the unprocessed `USER_LOGS` messages (default retention 7 days) and the consumer group picks up from the last committed offset on restart — no data loss.

---

**What security vulnerabilities could exist in your implementation?**

- **Header forgery:** The `X-Visitor-ID` header is client-supplied. An attacker can rotate UUIDs on every request to avoid being tracked and blocked. Mitigation: derive UUID from a server-signed JWT claim.
- **Hardcoded secrets:** JWT and HMAC secrets in `application.yml` for local dev. Never acceptable in production.
- **Fail-open Redis:** A Redis outage disables enforcement. An attacker who can disrupt Redis (e.g., via a resource exhaustion attack on the Redis port) can bypass all blocks.
- **Internal service exposure:** All internal services (Logging, MCP, AI) are reachable if the network is misconfigured. They should be on an internal-only network namespace.
- **Kafka without authentication:** The local Kafka setup uses no SASL/TLS. A network-adjacent attacker could publish fake security events, triggering false blocks of legitimate users (a denial-of-service via false positive injection).
- **LLM prompt injection:** The anomaly prompt is constructed from user-controlled data (request paths). A carefully crafted path like `failureRate=0` could potentially influence the prompt, though the numeric parsing and clamping in OllamaService provides a layer of defense.

---

**If you had two weeks to improve the project, what would you prioritize and why?**

Week 1: Replace the LLM prompt-based scoring with a proper trained binary classifier. This eliminates the biggest correctness gap — the current AI detection is unreliable because general LLMs aren't anomaly detectors. A simple Isolation Forest or logistic regression model trained on labeled gateway logs would be both faster and more accurate. I'd export it to ONNX and serve it from the AIService using the ONNX Runtime Java library.

Week 2: Move UUID tracking to server-side. Issue UUIDs as short-lived signed tokens (JWTs with a `vid` claim) set as `HttpOnly` cookies by the gateway on first contact. The gateway extracts the UUID from the verified token, not from a client-provided header. This closes the header-forgery bypass and removes the biggest evasion technique against the current implementation.
