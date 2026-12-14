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
