# Ansible script to setup my workstation

I use this script to setup my system (currenly Ubuntu-24)

Get the code from GitHub, you may [download](https://github.com/valleyco/ansible-local/archive/refs/heads/master.zip) it as a zip archive and unzip it

## Install ansible

run:

```bash
./setup.sh
```

## Install the system

run:

```bash
./install.sh
```
Enter the sudo password and HFTB

## Tailscale

The `tailscale` role installs the client and starts `tailscaled`. Joining the
tailnet is **interactive** (this repo is public — no auth keys here):

```bash
sudo tailscale up
```

Server-side install for valley/flourish/oval/schoolyard lives in the private `ansible` repo
(`docs/tailscale.md`).