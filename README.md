# Docker

A toy container runtime written in Go. It runs a command in an isolated
environment using Linux namespaces (user, UTS, PID, mount, cgroup), an
overlayfs root built from an Alpine rootfs, and cgroups v2 for CPU and
memory limits.

> ⚠️ **This is a learning project and has vulnerabilities.** It is not
> hardened and is not safe to run untrusted workloads. Do not use it in
> production or anywhere security matters.

## Requirements

- Linux with **cgroups v2** mounted at `/sys/fs/cgroup`
- **root** privileges
- **Go** (module targets `go 1.23.3`)
- An Alpine rootfs extracted into `./alpine` (used as the overlay lowerdir)

## Usage

1. Get an Alpine rootfs into `./alpine`:

   ```bash
   mkdir -p alpine
   wget -qO alpine.tar.gz https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
   tar -xzf alpine.tar.gz -C alpine
   ```

2. Build:

   ```bash
   go build -o main .
   ```

3. Run a command inside the container (as root):

   ```bash
   sudo ./main run /bin/busybox sh
   ```

   The first argument after `run` is the absolute path to a binary that
   exists inside the Alpine rootfs. When launching busybox applets such as
   the shell, pass the applet as an argument (`/bin/busybox sh`) so busybox
   receives a valid `argv[0]`.

Once inside, the prompt changes to the container's shell. Try `hostname`,
`cat /etc/os-release`, or `ps` to see the isolation. Type `exit` to leave.

See [`docker_bash.md`](./docker_bash.md) for the equivalent steps done by
hand with plain shell commands.
