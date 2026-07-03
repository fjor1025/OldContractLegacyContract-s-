# EVM Legacy Vulnerability Discovery & Exploit Simulation Framework

## Overview

A comprehensive open-source framework for identifying, analyzing, and simulating legacy EVM smart contract vulnerabilities in a **defensive, white-hat research capacity only**. This framework enables security engineers, auditors, and protocol researchers to discover unpatched bugs in contracts older than 4 years, validate vulnerability patterns, and support responsible disclosure workflows.

**Mission**: Defensive security research, responsible disclosure, and helping protocols patch old contracts safely.

---

## Core Problem Statement

### The Legacy Contract Vulnerability Gap

Thousands of EVM smart contracts deployed 4+ years ago remain live on major chains but have never been audited or patched. Common patterns include:

- **Unchecked arithmetic** (pre-Solidity 0.8) in critical paths (allowances, balances, vault operations)
- **Storage layout misalignment** in upgradeable proxies and factories
- **Missing validation** in ERC20/ERC4626 hooks and delegated calls
- **Factory/template deployment bugs** affecting entire protocol ecosystems

**Example: Huffmate ERC4626 Allowance Underflow (4 years old)**
- Flawed opcode sequence: `allowance[msg.sender][spender] - shares` without `LT` check
- Enabled unauthorized token access in vault operations
- No live exploits detected; silently patched in PR #144

### Why This Matters

1. **Silent Bugs**: Most legacy vulnerabilities go undetected because contracts never get upgraded or audited
2. **Systemic Risk**: Factory patterns and shared libraries propagate bugs across dependent contracts
3. **Responsible Disclosure Gap**: No standardized tools for security researchers to discover and patch these safely
4. **Chain-wide Forensics**: Current tools (Etherscan, Dune) lack vulnerability pattern querying

---

## Framework Capabilities

### 1. **Discovery Module**
- Query contracts by **creation age** (filter for 4+ year old deployments)
- **Bytecode pattern matching**: opcodes, substrings, vulnerability signatures
- **Deployment pattern detection**: factories, proxies, beacon patterns
- **Storage layout analysis**: mapping slot calculations for ERC20/ERC4626
- Integration: **Dune SQL API**, **Etherscan**, **creation_traces queries**

### 2. **Analysis Module**
- **Bytecode disassembly** and opcode tracing
- **Storage slot calculation**: keccak256-based mapping resolution
- **Vulnerability pattern library**: underflow, unchecked arithmetic, missing checks
- **Control flow analysis**: static opcode sequence validation
- **Safe vs. vulnerable comparison**: diff opcode flows side-by-side

### 3. **Simulation Module**
- **Foundry/Anvil integration**: vm.store, vm.prank, vm.deal, state overrides
- **Tenderly API integration**: advanced state overrides and debug traces
- **Multi-step exploit PoC generation**: automated test templates
- **State validation**: pre/post-state assertion frameworks
- **Gas analysis**: ensure exploit feasibility

### 4. **Reporting & Patching**
- **PoC test generation**: Foundry test templates for each vulnerability
- **Safe implementation templates**: corrected opcode sequences
- **Diff reports**: vulnerable vs. patched bytecode/source
- **Responsible disclosure workflow**: timing, notification templates
- **Fix verification**: automated tests confirming patch effectiveness

---

## Architecture

```
evm-legacy-framework/
├── README.md (this file)
├── ARCHITECTURE.md (detailed design & flows)
├── ETHICAL_GUIDELINES.md (white-hat, responsible disclosure)
├── setup.py
├── requirements.txt
├── pyproject.toml
│
├── src/
│   ├── __init__.py
│   ├── cli.py (main CLI entry point)
│   │
│   ├── discovery/
│   │   ├── __init__.py
│   │   ├── dune_client.py (Dune SQL API queries)
│   │   ├── etherscan_client.py (contract metadata, bytecode)
│   │   ├── patterns.py (vulnerability signatures & filters)
│   │   └── batch_discovery.py (concurrent queries, rate limiting)
│   │
│   ├── analysis/
│   │   ├── __init__.py
│   │   ├── bytecode_disassembler.py (opcode parsing, CFG)
│   │   ├── storage_analyzer.py (slot calculation, mapping resolution)
│   │   ├── vulnerability_detector.py (pattern matching, heuristics)
│   │   └── comparison.py (safe vs. vulnerable analysis)
│   │
│   ├── simulation/
│   │   ├── __init__.py
│   │   ├── foundry_runner.py (Foundry forge commands)
│   │   ├── tenderly_api.py (state overrides, debug traces)
│   │   ├── anvil_state_builder.py (multi-step state setup)
│   │   └── poc_generator.py (Solidity test template generation)
│   │
│   ├── reporting/
│   │   ├── __init__.py
│   │   ├── report_generator.py (vulnerability reports, diffs)
│   │   ├── disclosure_workflow.py (timing, notifications)
│   │   └── fix_verifier.py (validate patches)
│   │
│   └── security/
│       ├── __init__.py
│       ├── sandboxing.py (execution isolation, rate limits)
│       ├── ethical_checks.py (prevent misuse)
│       └── audit_logger.py (all actions logged for compliance)
│
├── foundry/
│   ├── foundry.toml
│   ├── Makefile
│   │
│   ├── contracts/
│   │   └── legacy/ (test fixtures: Huffmate ERC4626, etc.)
│   │
│   ├── test/
│   │   ├── HuffmateERC4626Underflow.t.sol (case study)
│   │   ├── LegacyVaultExploit.t.sol (multi-step PoC)
│   │   └── utils/
│   │       ├── StateSetup.sol (forge-std helpers)
│   │       └── VulnerabilityPatterns.sol (opcode assertions)
│   │
│   └── script/
│       ├── AnalyzeContract.s.sol (on-chain analysis)
│       └── SimulateExploit.s.sol (state override templates)
│
├── tests/
│   ├── __init__.py
│   ├── test_discovery.py
│   ├── test_analysis.py
│   ├── test_simulation.py
│   └── test_reporting.py
│
├── examples/
│   ├── discover_old_contracts.py
│   ├── analyze_huffmate.py
│   ├── exploit_simulation_workflow.py
│   └── README.md (usage examples)
│
└── docs/
    ├── ARCHITECTURE.md
    ├── API_REFERENCE.md
    ├── ETHICAL_GUIDELINES.md
    ├── SETUP_GUIDE.md
    ├── DISCOVERY_GUIDE.md
    ├── ANALYSIS_GUIDE.md
    ├── SIMULATION_GUIDE.md
    └── CASE_STUDIES/
        ├── Huffmate_ERC4626_Underflow.md
        └── Factory_Deployment_Bugs.md
```

---

## Key Technologies

- **Python 3.10+**: CLI, discovery, analysis, reporting
- **Foundry/Forge**: Bytecode analysis, test execution, state simulation
- **Dune SQL API**: Historical contract queries, creation traces
- **Etherscan API**: Contract bytecode, metadata
- **Tenderly API**: Advanced state overrides, debug traces
- **Web3.py**: Keccak256, contract calls, storage access
- **Click**: CLI framework
- **Pydantic**: Configuration & validation

---

## Quick Start

### Installation

```bash
# Clone repo
git clone https://github.com/fjor1025/OldContractLegacyContract-s-.git
cd OldContractLegacyContract-s-

# Python environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows

# Install dependencies
pip install -r requirements.txt

# Foundry (via curl)
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### Discover Legacy Contracts

```bash
python src/cli.py discover \
  --chain ethereum \
  --min-age-years 4 \
  --pattern "allowance_underflow" \
  --output results.json
```

### Analyze Bytecode & Storage

```bash
python src/cli.py analyze \
  --contract 0x1234... \
  --chain ethereum \
  --show-storage-layout \
  --compare-safe-version
```

### Simulate Exploit (Foundry)

```bash
cd foundry
forge test --match "HuffmateERC4626Underflow" -vvv --fork-url $ETHEREUM_RPC
```

### Generate Report & Disclosure Workflow

```bash
python src/cli.py report \
  --contracts results.json \
  --template responsible_disclosure \
  --output ./reports/
```

---

## Security & Ethics

**This framework is designed exclusively for:**
- ✅ Defensive security research
- ✅ Academic vulnerability analysis
- ✅ Auditing and bug bounty programs (with authorization)
- ✅ Responsible disclosure workflows
- ✅ Protocol patching & fix validation

**Strictly prohibited:**
- ❌ Malicious exploitation or theft
- ❌ Unauthorized access
- ❌ Private key extraction or transaction signing
- ❌ Mainnet transaction execution
- ❌ Bypassing contract intent for personal gain

**Safeguards:**
- Sandboxed execution (Anvil forking, no mainnet calls)
- Rate limiting & audit logging
- Ethical guardrails in code
- Clear responsible disclosure templates

See `ETHICAL_GUIDELINES.md` for full details.

---

## Documentation

- **`ARCHITECTURE.md`**: Deep-dive system design, data flows, extensibility
- **`SETUP_GUIDE.md`**: Installation, environment setup, API keys
- **`DISCOVERY_GUIDE.md`**: Querying contracts, filters, pattern library
- **`ANALYSIS_GUIDE.md`**: Bytecode analysis, storage slot calculation
- **`SIMULATION_GUIDE.md`**: Foundry/Tenderly integration, PoC generation
- **`CASE_STUDIES/`**: Huffmate ERC4626, factory bugs, real-world examples

---

## Contributing

We welcome contributions from security researchers, auditors, and developers:

1. **New vulnerability patterns** → `src/discovery/patterns.py`
2. **New opcode detectors** → `src/analysis/vulnerability_detector.py`
3. **New test cases** → `foundry/test/` and `tests/`
4. **Improved documentation** → `docs/`

See CONTRIBUTING.md for guidelines.

---

## License

MIT License - See LICENSE file for details.

---

## Disclaimer

This framework is provided for **educational and authorized security research only**. Users are solely responsible for complying with applicable laws, terms of service, and ethical guidelines. The authors assume no liability for misuse.

---

## Contact & Support

- **Issues**: GitHub Issues for bugs, feature requests
- **Security Reports**: See SECURITY.md for responsible disclosure
- **Questions**: Discussions tab on GitHub

---

## Roadmap

- [ ] Multi-chain support (Polygon, Arbitrum, Optimism, Base)
- [ ] Machine learning-based anomaly detection
- [ ] Real-time monitoring for legacy contract updates
- [ ] Integration with Security Minds (on-chain reputation)
- [ ] DAO governance for disclosure decisions
- [ ] Advanced symbolic execution engine

---

**Built with ❤️ for white-hat EVM security research.**
