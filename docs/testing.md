## Setting up the test environment

The repository uses Python-based tools for testing Ansible roles. These dependencies must be installed in a Python virtual environment.

The following instructions assume Python 3 and the `venv` module are installed.

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-test.txt
```

The virtual environment only needs to be created once. When returning to the repository in a new terminal session, activate it again:

```bash
source .venv/bin/activate
```

To leave the virtual environment:

```bash
deactivate
```

The virtual environment is stored in `.venv/`, which is excluded from version control. Each developer must create their own environment.

To check that the test tools are available:

```bash
ansible --version
molecule --version
pytest --version
```

If Python reports that the `venv` module is unavailable, install the appropriate package for your Linux distribution (for example, `python3-venv` on Debian-derived distributions).

## Adding tests for a role

Every role should have a Molecule scenario and, where practical, Testinfra tests.

Molecule provides the test environment and runs the role against it. Testinfra verifies the resulting system state. The tests should provide assurance that the role has achieved its intended purpose, rather than merely confirming that Ansible completed without errors.

### Directory structure

Add a default Molecule scenario under the role:

```text
roles/
  example_role/
    molecule/
      default/
        molecule.yml
        converge.yml
        tests/
          test_default.py
```

Use an existing role's Molecule scenario as a starting point. Keep the configuration consistent with the other scenarios in the repository.

### Molecule configuration

`molecule.yml` defines the scenario, including the driver used to create the test environment and the verifier used to run the tests.

`converge.yml` defines how the role is applied to the test instance. It should exercise the role in the same way it is intended to be used.

### Testinfra tests

Put Testinfra tests in the scenario's `tests/` directory. Test files should be named `test_*.py`.

Tests should check the observable results of running the role. Depending on the role, this might include:

- Required packages and executables being present.
- Configuration files existing and containing the expected settings.
- Services being enabled and running.
- Required users, groups, directories or permissions being present.
- Installed software having the expected version.

Prefer checking the outcome that matters to the user over implementation details. For example, checking that an executable is available is generally more useful than checking that a particular package-installation task ran.

A successful Molecule run does not, by itself, demonstrate that the role has achieved its intended result. Include Testinfra assertions for the important outcomes.
