# AI-Native Anti-Stealer Wallet Architecture (Production Design)

## 0) Executive Summary

**Product name (placeholder):** Aegis Wallet.

Aegis is a self-custody wallet with **no seed phrase**, built on **2-of-3 threshold MPC**, hardware-backed device keys, policy-based vault controls, and an AI fraud guardian that can warn/block but never sign.

Core security posture:
- No exportable private key.
- No single point compromise.
- Compromised browser or PC should not be enough to drain funds.
- High-risk actions require second-device approval and policy checks.

---

## 1) Zero-Seed Wallet Architecture

### What replaces seed phrases
Replace BIP39 seed with a **distributed key share identity**:
- **Share A (Mobile Device Share):** Generated and stored in iOS Secure Enclave / Android StrongBox-backed keystore.
- **Share B (Server HSM Share):** Held in cloud HSM cluster (FIPS 140-3 Level 3 target).
- **Share C (Recovery Share):** Encrypted, split, and escrowed across guardian + cloud + optional hardware token.

No full key exists as a materialized object.

### Ownership model
- User controls at least one mandatory signing share (A).
- Service contributes only co-sign share (B) under strict policy + attestation.
- Recovery share (C) enables account restoration with delays and multi-factor gates.

### Recovery flow
- New device enrollment via passkey + old trusted device OR recovery ceremony.
- Ceremony requires threshold of recovery factors (e.g., 2 of: guardian quorum, cloud shard decrypt with passkey, time-lock expiry).
- Existing shares are rotated after recovery.

### Trust assumptions
- Assumes at least one of the following remains uncompromised: trusted device enclave, HSM policy domain, guardian quorum.
- Assumes secure OS attestation and anti-tamper controls are mostly reliable.

### Why safer than seed wallets
- Seed theft is single event catastrophic; here attacker needs multi-domain compromise.
- No clipboard/backup phrase attack surface.
- Malware cannot simply exfiltrate a mnemonic/private key file.

---

## 2) Advanced Key Management (Institutional Grade)

## 2.1 Cryptographic stack
- **EVM chains:** Threshold ECDSA (secp256k1) via GG18/CGGMP-style protocol.
- **Solana:** Threshold EdDSA/Ed25519 MPC implementation.
- **Bitcoin:** Threshold ECDSA now; migrate to threshold Schnorr/Taproot-capable flow when mature libs audited.
- **Session auth:** WebAuthn/FIDO2 passkeys for device/user presence.

## 2.2 Key generation
1. Mobile app starts DKG with HSM and recovery service.
2. Distributed Key Generation outputs shares A/B/C without reconstructing key.
3. Chain-specific child keys derived via threshold-compatible derivation domain rules.
4. Public addresses registered with risk engine and policy engine.

## 2.3 Share distribution
- A: hardware-backed, non-exportable.
- B: HSM partition, attested signer microservice, geo-redundant shards.
- C: encrypted using recovery policy key, then split (Shamir) across channels.

## 2.4 Signing lifecycle
1. Dapp/transfer proposes unsigned tx.
2. Policy engine simulates and risk-scores action.
3. User confirms with biometric + passkey.
4. Second device approval required above risk/value thresholds.
5. A and B run MPC signing rounds; signature returned.
6. Broadcast via resilient RPC mesh.

## 2.5 Decryption lifecycle
- Sensitive metadata keys only unwrapped in enclave memory.
- Envelope encryption with per-record DEKs, KEK in HSM/KMS.
- Zeroization immediately after operation.

## 2.6 Attack resistance
- Stealer on browser cannot steal private key.
- Server compromise alone cannot sign without user share and policy proofs.
- Device theft alone fails due biometric/passkey/attestation/velocity limits.

### Diagram: Key topology
```text
+---------------------+      +----------------------+      +----------------------+
| User Phone (Share A)|      | Cloud HSM (Share B)  |      | Recovery Domain (C)  |
| Secure Enclave      |<---->| Attested MPC Signer  |      | Guardian+Cloud split |
+---------------------+      +----------------------+      +----------------------+
          \_______________________ 2-of-3 threshold ___________________________/
```

### Diagram: Signing path
```text
Dapp Tx -> Simulation -> AI Risk -> Policy Check -> User Approve -> 2nd Device?
    -> MPC(A+B) -> Signature -> Broadcast -> Post-trade monitoring
```

---

## 3) AI Security Layer (Guardian, Never Custodian)

## 3.1 Architecture
- **Static analyzers:** ABI decoding, bytecode heuristics, selector intelligence.
- **Dynamic simulation:** Tenderly/Anvil-like fork sim for asset deltas and hidden calls.
- **Reputation graph:** Contract age, deployer history, sanction lists, scam clusters.
- **Behavior model:** User baseline (time, amount, counterparties, chain patterns).
- **LLM explainer:** Converts machine risk facts to plain-language warning.

## 3.2 Policy constraints
AI can:
- Recommend allow/deny.
- Trigger cooling-off delays.
- Require second-device confirmation.

AI cannot:
- Produce signatures.
- Modify destination or amount.
- Bypass explicit user approval.

## 3.3 Example warning UX
> High Risk: This signature grants unlimited USDT spending and allows NFT transfer rights to an untrusted contract created 2 hours ago. Recommendation: Reject.

---

## 4) Anti-Stealer Defense-in-Depth

| Attack | Method | Defense | Residual Risk | Extra Mitigation |
|---|---|---|---|---|
| Stealer malware | steals local secrets/session | no seed/no key export, enclave share only | live session abuse | short-lived sessions + step-up auth |
| Clipboard hijack | replace addresses | no copy-first flow, QR/name-book send | QR spoof phishing | destination allowlist + checksum voice read |
| Wallet drainer | malicious approvals | approval simulator + scoped allowances only | novel proxy patterns | default permit2 limits + periodic revoke bot |
| Browser malware | tamper tx UI | trusted out-of-band phone confirmation | phone also infected | device diversity requirements |
| Phishing site | fake UI + signature prompt | domain reputation, signed dapp manifests | zero-day phishing domains | risk-based cooldown |
| Keylogger | captures passwords | passkeys/biometric no typed secrets | OS-level compromise | second device + behavioral anomaly lock |
| Session theft | stolen cookies/tokens | token binding + DPoP + attestation nonce | advanced replay infra | geo/ASN anomaly kill-switch |
| Fake airdrops | malicious claim tx | simulation + known scam corpus | social pressure | one-tap “safe mode” blocks unknown contracts |

---

## 5) Locked Vault Mode (Default Locked Assets)

## Policy model
Every asset/account has default **DENY** movement rule.
Temporary unlock policies are explicit capabilities:
- Token
- Max amount
- Destination(s)
- Validity window
- Chain scope
- Tx count limit

## Example policy object
```json
{
  "token": "USDT",
  "maxAmount": "500",
  "destinations": ["bybit_whitelist_1"],
  "expiresAt": "2026-05-17T12:10:00Z",
  "maxTx": 1
}
```

## UX
- “Unlock to Send” sheet with human-readable rules.
- Big timer countdown.
- Auto-relock after expiry or maxTx.
- All unmatched requests hard-blocked.

---

## 6) Second Device Confirmation

## Flow
1. Browser extension prepares canonical tx hash (EIP-712/chain-specific canonicalization).
2. Displays QR containing tx digest + policy context.
3. Mobile trusted app scans QR offline-capable.
4. Mobile recomputes hash, shows decoded actions (“Send 500 USDT to Bybit #1”).
5. User biometric confirms on phone.
6. Phone contributes share A; server share B co-signs only if hash/policy match.

## Security properties
- Infected PC cannot alter tx after phone confirmation.
- Offline mode reduces MITM risk in high-risk scenarios.

---

## 7) Panic Mode

One-tap “Lock Everything” executes:
1. Freeze all signing policies to deny-all.
2. Revoke active sessions/tokens/device certs.
3. Broadcast mass approval revocations (batched where possible).
4. Quarantine suspicious devices pending re-attestation.
5. Enable emergency withdrawal policy (pre-whitelisted vault/exchange) with delay.
6. Start incident wizard with timeline + recommended next steps.

---

## 8) Recovery without Seed Phrase

## Recommended recovery mix (2-of-4)
- Trusted device already paired.
- Passkey (platform authenticator + cloud sync optional).
- Guardian quorum (e.g., 2 of 3 trusted contacts/hardware keys).
- Encrypted cloud shard unlock after 7-day delay + anomaly checks.

## Anti-SIM-swap / anti-phishing
- No SMS OTP as primary factor.
- Recovery approvals bound to passkey challenge origin.
- Mandatory delay + push/email out-of-band alerts + cancel window.

---

## 9) Multichain Support Differences

- **Ethereum/Base/Arbitrum/BNB:** EVM semantics; core risks are approvals, proxy contracts, delegatecall, signature phishing.
- **Solana:** CPI/program authority, token account delegates, durable nonce handling; separate parser/simulator required.
- **Bitcoin:** UTXO selection, PSBT, address poisoning, fee-bump safety; stricter recipient verification.

Use chain-specific policy plugins with shared risk envelope.

---

## 10) Mobile App + Browser Extension

## Mobile (primary trust anchor)
- Holds device share A in enclave.
- Handles critical confirmations.
- Supports offline QR signing path.

## Extension (convenience surface)
- Never stores long-term signing share.
- Can request signatures only via policy gateway + phone/step-up.
- Content-script isolation, strict CSP, permission minimization.

## Secure communication
- mTLS + certificate pinning (mobile↔backend).
- Pairing keys for extension↔mobile encrypted channel.
- Replay-protected signed requests.

---

## 11) UX for Normal People

Replace jargon with safety language:
- “Protected Security Mode” (MPC)
- “Trusted Device Check” (2nd factor signing)
- “Spend Limit” (allowance policy)
- “Emergency Lock” (panic mode)

Onboarding:
1. Install app.
2. Create wallet with Face/Touch + passkey.
3. Pair one backup device.
4. Choose daily transfer limit.
5. Optional guardian setup.
6. Done: “Your wallet is auto-protected.”

---

## 12) Production Tech Stack

- **Mobile:** Kotlin (Android), Swift (iOS), native security APIs first.
- **Extension:** TypeScript + React + Manifest V3.
- **Backend:** Rust (signing/policy/risk services) + Go for integration workers.
- **MPC:** Audited threshold libs (e.g., ZenGo-X/tss-lib lineage, Coinbase/KZen research implementations) wrapped in hardened services.
- **AI:** Hybrid pipeline: deterministic rules + graph ML + LLM explanation layer.
- **DB:** PostgreSQL (OLTP), Redis (risk/session cache), ClickHouse (telemetry/fraud analytics).
- **Infra security:** HSM (CloudHSM/KMS External Key Store), SPIFFE/SPIRE identities, service mesh mTLS.
- **Observability:** OpenTelemetry + SIEM integration.

---

## 13) “User infected with stealer” threat outcome

Best case:
- Malware steals browser session only.
- Attacker cannot move funds due locked vault + second-device requirement.
- User triggers Panic Mode, rotates sessions.

Worst case:
- Malware plus social engineering tricks user into approving malicious tx on phone.
- Limited blast radius due token/destination/time caps and anomaly checks.

Recovery:
1. Panic Mode.
2. Revoke approvals.
3. Rotate device keys/shares.
4. Move remaining funds to emergency vault policy.
5. Re-onboard clean device with delayed recovery approval.

---

## 14) Competitor comparison (high level)

- **MetaMask/Phantom/Trust/Coinbase Wallet (hot wallets):** often seed-based or export-capable key models; vulnerable to approval phishing and endpoint compromise.
- **Ledger/Trezor:** excellent key isolation, but still human-signing blind spots and UX friction; browser-dapp risk persists.
- **Aegis advantage:** policy-based constrained signing + AI simulation + mandatory out-of-band confirmation + no mnemonic attack surface.

---

## 15) Risks & Failure Modes (brutal honesty)

1. **Backend/HSM policy bugs** could incorrectly approve malicious transactions.
2. **AI false negatives** can miss novel attacks.
3. **User fatigue** from confirmations can cause unsafe habit loops.
4. **Recovery centralization** if guardian/cloud design is too provider-dependent.
5. **Supply-chain attacks** in extension/mobile update channels.
6. **Cross-chain parser gaps** may produce incorrect risk explanations.

Mitigate with formal verification on policy engine, external audits, red-team drills, and progressive decentralization roadmap.

---

## 16) Roadmap

## V1 (MVP, 4-6 months)
- EVM only (Ethereum + Base + Arbitrum).
- 2-of-3 MPC (mobile + HSM + recovery).
- Locked Vault Mode.
- Basic AI risk rules + simulation.
- Phone confirmation for all transfers.

## V2 (Production, 6-12 months)
- Add Solana + BNB.
- Behavioral anomaly engine.
- Guardian recovery + delayed recovery.
- Panic Mode automation + revoke orchestration.
- SOC2 Type II controls, bug bounty, third-party audits.

## V3 (Enterprise-grade, 12-24 months)
- Bitcoin advanced flows (PSBT policy engine).
- Policy-as-code for teams/families.
- Hardware companion support.
- zk attestations for policy compliance proofs.
- Insurance/risk scoring integrations.

---

## Implementation Principles (non-negotiable)

1. AI is advisory, never autonomous signer.
2. Default deny; explicit least-privilege unlocks.
3. Every high-risk action has out-of-band human verification.
4. Recovery is secure-by-delay and multi-party.
5. Continuous red-team testing against live drainer kits.
