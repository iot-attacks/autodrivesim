# CLAUDE.md - AI Assistant Guide for autodrivesim

## Project Overview

**autodrivesim** is an autonomous driving simulation platform under the `iot-attacks` organization. The project focuses on simulating autonomous vehicle systems and evaluating their resilience to IoT-based security attacks and adversarial scenarios.

> This is a greenfield repository. As the codebase evolves, this file should be updated to reflect the current state of the project.

## Repository Structure

```
autodrivesim/
├── CLAUDE.md              # This file — AI assistant guide
├── README.md              # Project overview and setup instructions (to be created)
├── src/                   # Source code
│   ├── simulation/        # Core simulation engine
│   ├── vehicles/          # Vehicle models and controllers
│   ├── sensors/           # Sensor simulation (LiDAR, camera, radar, GPS, etc.)
│   ├── attacks/           # Attack modules (spoofing, injection, DoS modeling)
│   ├── network/           # V2X and IoT communication protocols
│   └── utils/             # Shared utilities
├── tests/                 # Test suite
├── configs/               # Configuration files for simulations
├── docs/                  # Documentation
└── scripts/               # Build, run, and helper scripts
```

> **Note:** This structure is the planned layout. Update this section as directories and files are actually created.

## Development Workflow

### Branch Strategy

- **Main branch:** `main` — stable, production-ready code
- **Feature branches:** `feature/<description>` — for new features
- **Fix branches:** `fix/<description>` — for bug fixes
- **Claude branches:** `claude/<description>` — for AI-assisted development sessions

### Getting Started

```bash
# Clone the repository
git clone <repo-url>
cd autodrivesim

# Install dependencies (update once a package manager / build system is chosen)
# pip install -r requirements.txt   # if Python
# npm install                        # if Node.js
# cargo build                        # if Rust
```

### Running Tests

```bash
# Update this section once a test framework is configured
# Example: pytest tests/
# Example: npm test
# Example: cargo test
```

### Linting and Formatting

```bash
# Update this section once linters/formatters are configured
# Example: ruff check src/
# Example: black --check src/
# Example: eslint src/
```

## Key Conventions

### Code Style

- Write clean, readable code with meaningful variable and function names
- Keep functions focused and small — prefer single-responsibility
- Add comments only where logic is non-obvious; avoid redundant comments
- Follow the language-specific style guide once a primary language is chosen

### Commit Messages

- Use imperative mood: "Add sensor module" not "Added sensor module"
- Keep the subject line under 72 characters
- Include context in the body when the change is non-trivial
- Reference related issues when applicable: "Fix GPS spoofing detection (#42)"

### Security Considerations

- This project simulates attacks for **research and defensive purposes only**
- Never include real exploit code that could be used against production systems
- All attack simulations must be clearly documented with their purpose
- Sensitive configuration (API keys, credentials) must never be committed — use environment variables or `.env` files (add `.env` to `.gitignore`)
- Validate all external inputs at system boundaries

### Testing

- Write tests for all new functionality
- Tests should be deterministic and independent
- Name tests descriptively: `test_gps_spoofing_detection_triggers_alert`
- Aim for meaningful coverage over high coverage numbers

## Architecture Notes

### Simulation Engine

The core simulation engine manages:
- **World state:** Road networks, traffic, environmental conditions
- **Vehicle agents:** Autonomous vehicles with perception-planning-control pipelines
- **Sensor models:** Simulated sensors with realistic noise and failure modes
- **Attack scenarios:** Configurable adversarial inputs targeting sensors, communication, or control

### Attack Surface Areas

The project models attacks across these IoT/automotive domains:
1. **Sensor spoofing** — GPS, LiDAR, camera, radar
2. **Network attacks** — V2X message injection, replay, DoS
3. **Firmware/software** — ECU compromise, OTA update tampering
4. **Physical** — adversarial patches, environmental manipulation

## AI Assistant Guidelines

When working on this codebase:

1. **Read before writing** — always read existing files before modifying them
2. **Minimal changes** — make only the changes requested; avoid scope creep
3. **Test coverage** — add tests for any new functionality
4. **Security first** — never introduce vulnerabilities; validate at boundaries
5. **Update docs** — if you add or change a module, update this file and relevant docs
6. **No secrets** — never commit credentials, API keys, or sensitive data
7. **Keep it simple** — prefer straightforward implementations over clever abstractions
