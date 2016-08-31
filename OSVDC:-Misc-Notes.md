**Increase disk size (by 10 Gb)**

```
# qemu-img resize <name>.qcow2 +10G
```

**Fedora & Predictable Network Names**

During installation, select <tab> and append kernel parameters net.ifnames and biosdevname.

```
vmlinuz .. net.ifnames=0 biosdevname=0
```

**SSH & Keys**

1. Use `ssh-keygen` to generate rsa (default) key pair in ~/.ssh for userX.

1. Use `ssh-copy-id userX@hostname` to copy userX public (default) key to the host's ~/.ssh/authorized_keys for userX. Note: completing this step prior to disabling SSH password simplifies the process.

1. Use `ssh-keyscan hostname` to retrieve pubic keys of a host to ~/.ssh/known_hosts

