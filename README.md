# ansible-setup-action

A Github action to setup ansible

## Usage
```yaml
jobs:
  some-job:
    runs-on: ubuntu-latest
    steps:
      - name: "Setup Ansible"
        uses: etherops-ca/ansible-setup-action@v1
        with:
          version: "2.19.0" # Leave it empty if you want to get the latest version

      - name: "Ping hosts"
        run: ansible all -m ping
```
