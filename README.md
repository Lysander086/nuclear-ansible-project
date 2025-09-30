# Nuclear - Ansible Playbook Project

This project contains Ansible playbooks and uses Molecule for testing with Linux containers.

## Requirements

- Python 3.8+
- Ansible
- Molecule
- Docker or Podman (for container testing)

## Installation

```bash
pip install ansible molecule[docker]
```

## Testing with Molecule

This project uses Molecule for testing Ansible playbooks in containers.

```bash
# Run default test scenario
molecule test

# Run specific scenario steps
molecule create
molecule converge
molecule verify
molecule destroy
```

## Project Structure

```
.
├── molecule/           # Molecule test scenarios
│   └── default/       # Default test scenario
├── tasks/             # Ansible tasks
├── handlers/          # Ansible handlers
└── vars/              # Variables
```

## License

MIT