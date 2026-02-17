# gVisor Node Setup

Install gVisor on each Kubernetes node before deploying.

## Install runsc on nodes

```bash
# Add gVisor apt repo
curl -fsSL https://gvisor.dev/archive.key | sudo gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" | sudo tee /etc/apt/sources.list.d/gvisor.list > /dev/null

sudo apt-get update && sudo apt-get install -y runsc
```

## Configure containerd to use runsc

Add to `/etc/containerd/config.toml`:

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```

Then restart containerd:

```bash
sudo systemctl restart containerd
```

## Verify

```bash
# Should show runsc version
runsc --version

# Test a gVisor container
docker run --runtime=runsc hello-world
```

## Notes

- gVisor adds ~1-2ms overhead per syscall — fine for dev workloads, not ideal for syscall-heavy performance benchmarks
- Some syscalls are not yet implemented in gVisor — check the [compatibility list](https://gvisor.dev/docs/user_guide/compatibility/) if you hit issues
- For production multi-tenant use, also consider node isolation (dedicated gVisor node pool)
