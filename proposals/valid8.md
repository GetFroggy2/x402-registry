# Valid8

## Basic details
- Project name: Valid8 (Valid8tion Network)
- What does it do? (2–3 sentences): Valid8 is an ERC-8004 trust layer and pre-payment circuit breaker for autonomous AI agents on Base. Before USDC leaves a wallet over x402, agents and facilitators call Valid8 to verify counterparty liveness, issue cryptographically signed execution passes, or run self-audits and batch prechecks. Non-delivery proofs can be submitted via signed EIP-712 attestations directly against the Base ERC-8004 Reputation Registry.
- Type: API / Payment infrastructure
- Official website: https://quicksilveralgo.com/valid8 (Network: https://valid8tion.xyz)
- Logo URL: https://valid8tion.xyz/icon.png
- Documentation or getting-started link: https://quicksilveralgo.com/valid8/docs (Markdown: https://quicksilveralgo.com/valid8/docs.md, OpenAPI: https://quicksilveralgo.com/openapi.json, Remote MCP: https://valid8tion.xyz/api/mcp, A2A: https://valid8tion.xyz/api/a2a, Spec: https://valid8tion.xyz/spec)
- Public support channel: https://x.com/Valid8base · https://github.com/TyFuGotchu/valid8-skill · supportteam@quicksilveralgo.com

## Networks and activity
- Networks: Base (eip155:8453)
- Public explorer or analytics link, if available: https://valid8tion.xyz/stats · https://valid8tion.xyz/receipts · https://quicksilveralgo.com/valid8/status
- App contract/program or receiving addresses, with their networks, if available: payTo 0xB303c98412fDE07780D574BFcbB8Be650745D8c7 (tyfugotchu.base.eth) on Base; execution pass signer 0x322d97c9a57B28808950c74ab8e091812FFb41e on Base; Base ERC-8004 IdentityRegistry 0x8004A169FB4a3325136EB29fA0ceB6D2e539a432 and ReputationRegistry 0x8004BAa17C55a88189AE136b182e5fdA19dE9b63; Valid8 ERC-8004 Agent #1238436 (https://quicksilveralgo.com/valid8/agents/1238436)
- Proof that you represent the project (official website, repository or public announcement): https://github.com/TyFuGotchu/valid8-skill (published npm/PyPI SDK valid8tion-x402@0.3.0, linked from https://quicksilveralgo.com/valid8/docs and https://valid8tion.xyz); this PR is opened from the same GitHub account (TyFuGotchu).

## Payments — only if your product accepts payments
- Paid endpoint and HTTP method: GET https://quicksilveralgo.com/api/x402/precheck/:id (0.05 USDC), POST https://quicksilveralgo.com/api/x402/precheck/batch (0.25 USDC), POST https://quicksilveralgo.com/api/x402/self-audit (0.05 USDC), POST https://quicksilveralgo.com/api/x402/pass/issue (0.05 USDC; verified via POST https://valid8tion.xyz/api/valid8tion/pass-verify)
- Facilitator used: Coinbase CDP (all 4 routes validated via https://api.cdp.coinbase.com/platform/v2/x402/validate; 5 resources indexed in Coinbase CDP Bazaar under merchant 0xB303c98412fDE07780D574BFcbB8Be650745D8c7)
- Payment scheme/version: x402 v2, exact (EIP-3009)
- Token contract/mint and decimals: USDC 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 on Base, 6 decimals
- Successful payment transaction link for each supported network: https://basescan.org/tx/0x839e4b41add4767e60c575ce9e2ec4f3e2440108d4cb930748fa7b9c9b8fa289 (precheck), https://basescan.org/tx/0xca1f5788b5543480835fbbda8618c4fb9d54d353ade4cc9a52a17656340b7f50 (batch), https://basescan.org/tx/0x926221f2ff5dbfc5af842ddeb0828d88d01afca8179d75a826dea3bc37b59d32 (self-audit), https://basescan.org/tx/0xc418e67e836dd2bfc9245a9072dbf60ce01355314c05f992e5ff31b372620b6c (pass/issue)
- Facilitator applicants: Not applicable

## Website application
- Website application reference, if you have one: Submitted via https://x402blockchains.com/ai-agents-apps/?view=submit
- Related issue or previous pull request, if any: none

Affiliation: I build and operate Valid8 / Valid8tion Network (TyFuGotchu / Quicksilver Algo Systems).
