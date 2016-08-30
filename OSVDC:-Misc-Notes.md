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

Use ssh-keygen to generate rsa key pair in ~/.ssh for userX.
