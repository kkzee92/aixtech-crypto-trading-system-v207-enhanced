# Architecture Overview - v207 Enhanced

## High-Level Design
Modular paper-only system with enhanced strategy (Aroon, Vortex, EOM proxies, refined volume weighting and volume profile awareness) and security layers (per-event key rotation, expanded redaction including newer chains and AI agents, stronger integrity, volume spike, continuity, and entropy-aware checks, and validation).

## Security Principles
Zero-trust: no hardcoded secrets, comprehensive redaction (exchanges, wallets, AI keys, L2/L3, modular DA, hardware, wallet connect, Hyperliquid/dYdX/Starknet/Base/Scroll/Linea, restaking/MEV), HMAC-Merkle audit logs with sequence integrity, rate limiting, circuit breakers, enhanced OHLC/volume validation, input sanitization.

Synthetic data default. Educational/research only.
