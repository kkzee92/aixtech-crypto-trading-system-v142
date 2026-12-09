# Zero-Trust Cyber and Data Security Architecture (v142)

## Principles
- Never trust inputs: all feature data is validated and sanitized with expanded checks and type/range consistency.
- Least privilege: no live trading keys or withdrawal capabilities.
- Defense in depth: redaction + audit + anomaly detection + encryption helpers + HMAC + multi-window checks + DP noise + improved Merkle + statistical moments (skew/kurtosis) + correlation + autocorrelation + velocity checks.
- Auditability: hash-chained logs with ISO timestamps, HMAC integrity, and improved Merkle root simulation for signals.
- Data minimization: synthetic data preferred; no PII or real secrets. Differential privacy noise on metrics.

## Components
- **Redaction**: Expanded regex patterns for API keys (incl. OpenAI, Anthropic, xAI), private keys (hex), mnemonics, AWS keys, GitHub PATs/tokens, JWTs, wallet addresses (ETH/BTC/SOL-style), session tokens, PEM keys, Telegram/Discord/Slack bot tokens, additional cloud/token patterns.
- **AuditLog**: Hash-chained events with ISO timestamps, optional HMAC seals, and improved Merkle-style root aggregation (pairwise).
- **Anomaly Detection**: Statistical (z-score + MAD + IQR + multi-window + skewness + kurtosis + correlation + autocorrelation + velocity) on numeric features; can veto signals.
- **Encryption**: Fernet helpers for demo encryption of sensitive demo payloads (ephemeral keys).
- **HMAC Integrity**: Signal payloads signed for tamper detection (demo key with rotation simulation).
- **Rate Limiting**: Time-windowed simulation with burst controls.
- **DP Noise**: Additive Laplace noise simulation for sensitive aggregates.
- **Input Validation/Sanitization**: Type, range, and multi-feature consistency checks in strategies and data layer; string sanitization helpers.
- **Data Integrity**: Checksums on feature batches.

## Threat Model (Research Scope)
Focus on accidental secret leakage in logs, malformed data causing crashes, unauthorized modification of audit trails, signal tampering, multi-window data poisoning, entropy-based anomaly evasion, correlation/autocorrelation/velocity attacks, statistical moment evasion, and key exposure. Not intended as production trading infrastructure.
