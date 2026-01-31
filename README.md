# Anchor & Pinocchio Security Examples

> **Educational security reference for Solana developers**  
> Comparing vulnerable and secure patterns in both Anchor and Pinocchio frameworks

**[🌐 Interactive Guide](https://solana-security-patterns.pxxl.click)** | **[📖 Deep Dive](./docs/deep-dive.md)**

## Purpose

This repository demonstrates **10 common Solana security vulnerabilities** with:
- Deliberately vulnerable code
- Secure fixes with explanations
- Side-by-side Anchor vs Pinocchio implementations
- **LiteSVM exploit simulations** proving attacks work on vulnerable programs and fail on secure ones

## Security Patterns

| # | Pattern | Attack Vector |
|---|---------|---------------|
| 01 | [Missing Signer Check](./programs/01-missing-signer-check/) | Unauthorized privilege escalation |
| 02 | [Missing Owner Validation](./programs/02-missing-owner-validation/) | Fake account injection |
| 03 | [Account Reinitialization](./programs/03-account-reinitialization/) | Authority hijacking |
| 04 | [Type Confusion](./programs/04-type-confusion/) | Account type mismatch |
| 05 | [Arithmetic Overflow](./programs/05-arithmetic-overflow/) | Integer wraparound |
| 06 | [Unsafe Account Closing](./programs/06-unsafe-account-closing/) | Account resurrection |
| 07 | [Arbitrary CPI](./programs/07-arbitrary-cpi/) | Malicious program substitution |
| 08 | [Duplicate Accounts](./programs/08-duplicate-accounts/) | State corruption |
| 09 | [Bump Seed Canonicalization](./programs/09-bump-seed-canonicalization/) | PDA collision |
| 10 | [PDA Sharing](./programs/10-pda-sharing/) | Cross-user access |

## Structure

```
programs/XX-pattern-name/
├── README.md           # Explanation of vulnerability and fix
├── anchor/
│   ├── vulnerable/     # Anchor insecure implementation
│   └── secure/         # Anchor fixed implementation
└── pinocchio/
    ├── vulnerable/     # Pinocchio insecure implementation
    └── secure/         # Pinocchio fixed implementation

tests/                  # Centralized LiteSVM exploit simulations
├── Cargo.toml
└── src/
    ├── pattern_01_signer_check.rs
    ├── pattern_02_owner_check.rs
    └── ... (10 total)
```

## Quick Start

### Build Programs (WSL)
```bash
# Build all Pinocchio programs
./scripts/build_all_pinocchio.sh

# Build all Anchor programs
./scripts/build_all_anchor.sh
```

### Run Exploit Simulations (WSL)
```bash
# Copy tests to WSL native filesystem (faster)
cp -r tests ~/security-tests
cd ~/security-tests

# Run all 42+ exploit simulation tests
cargo test -- --nocapture

# Run specific pattern
cargo test --test pattern_01_signer_check -- --nocapture
```

### Expected Output
```
� EXPLOIT SUCCEEDED on vulnerable program!
   Attacker withdrew funds without authority signature
   
🟢 ATTACK BLOCKED on secure program!
   Error: InstructionError { ... }
   
test result: ok. 4 passed; 0 failed
```

## Test Coverage

| Pattern | Pinocchio | Anchor | Exploit Sim |
|---------|-----------|--------|-------------|
| 01-10 | ✅ Vuln + Secure | ✅ Vuln + Secure | ✅ 42+ tests |

**Total: 40 programs + 42 exploit simulation tests**

## Deep Dive

A comprehensive article explaining each vulnerability pattern in detail:

**[📖 Read the Full Deep Dive](./docs/deep-dive.md)**

Covers:
- All 10 patterns with narrative explanations
- Anchor vs Pinocchio code comparisons
- Builder learnings (Pinocchio v0.10, toolchain issues, LiteSVM patterns)
- When to use which framework

## License

[MIT](./LICENSE)
