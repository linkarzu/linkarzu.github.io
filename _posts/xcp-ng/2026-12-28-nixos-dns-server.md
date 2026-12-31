---
title: 'I Replaced a Debian Server With NixOS. Is It Easier to Maintain?'
description: >-
  One of my DNS servers went three years without updates, so I replaced Debian
  with NixOS. This is the whole guide to copy and paste: the VM on XCP-ng or
  Proxmox, the install, the configuration file, how I broke it and went back,
  the automatic updates, and how to make the server again from a template.
image:
  path: ./../../assets/img/imgs/261228-thux-nixos-dns-server.avif
date: '2026-12-31 15:00:26 +0000'
categories:
  - xcp-ng
tags:
  - nixos
  - nix
  - debian
  - xcp-ng
  - proxmox
  - dns
  - bind
  - homelab
  - linux
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Why I replaced it](#why-i-replaced-it)
  * [What NixOS is](#what-nixos-is)
  * [Before you start](#before-you-start)
- [Install NixOS](#install-nixos)
  * [The virtual machine](#the-virtual-machine)
  * [Connect to it](#connect-to-it)
  * [The disk](#the-disk)
  * [How to read a Nix file](#how-to-read-a-nix-file)
  * [The configuration file](#the-configuration-file)
  * [Install it](#install-it)
  * [The first start](#the-first-start)
- [Change it and break it](#change-it-and-break-it)
  * [Add a name](#add-a-name)
  * [Add a program](#add-a-program)
  * [Mistake 1, an IP that doesn't exist](#mistake-1-an-ip-that-doesnt-exist)
  * [Mistake 2, the wrong port](#mistake-2-the-wrong-port)
  * [Two traps when you go back](#two-traps-when-you-go-back)
- [Keep it and make it again](#keep-it-and-make-it-again)
  * [Update it](#update-it)
  * [Let it update itself](#let-it-update-itself)
  * [Save the files](#save-the-files)
  * [Make a template](#make-a-template)
  * [Make the server again](#make-the-server-again)
- [Is it easier to maintain](#is-it-easier-to-maintain)
  * [What comes next](#what-comes-next)
- [All the times](#all-the-times)
- [Two surprises](#two-surprises)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='bpeHoKsF5Yo' %}

## Why I replaced it

My DNS server went three years without updates. It ran Debian 12, its last
update was in December 2023, and when I looked it had 212 updates waiting. In a
comment on my last video about Nix I said that I'd move my servers to NixOS
someday. Someday was December 26.

I have three DNS servers in my home lab. DNS in peasant terms is like a phone
book: you type a name, like `youtube.com`, and it gives your computer the IP
address of that machine. Mine also know the machines at my house, so I can type
a name instead of a number. I only moved one of the three. The other two still
run Debian, and the old one is turned off, not deleted, in case something goes
wrong.

I know almost nothing about Nix, so this is also my own reference for the day I
lose this server. The video is about 10 minutes. This post has all the commands,
the two files, and what didn't fit.

### What NixOS is

On Debian, you install a program and then you change its settings in some other
file. Three years later, you have to remember everything you did. I take a lot
of notes, so that's usually not a problem for me, but it's not desirable.

NixOS is a Linux where the whole server is written in one text file. The file
says which users, programs and settings you want, and one command makes the
server match it.

Wolfgang, a YouTuber with a home server on NixOS, says who it isn't for:

> if your homelab/home server is a practical tool that should just work and you
> want to spend as little time as possible configuring it, NixOS is probably not
> for you

### Before you start

- The steps come from the official NixOS manual. The clanker wrote the
  configuration file from that manual and tested the steps on a new virtual
  machine
- I tested all of this on XCP-ng, not on Proxmox. On Proxmox one line of the
  file changes, and it's marked in the file
- The names and the IP addresses are made up. The server is `192.168.1.53` in
  all the examples, change it to yours
- My editor on servers is Vim, and Neovim on my computer. Use the one you like

## Install NixOS

### The virtual machine

Download the NixOS 26.11 minimal installer, the one for Intel and AMD
(`x86_64`). The number is the year and the month of the version.

```bash
# On your own computer
curl -LO https://channels.nixos.org/nixos-26.11/latest-nixos-minimal-x86_64-linux.iso

# These two have to show the same long number
curl -L https://channels.nixos.org/nixos-26.11/latest-nixos-minimal-x86_64-linux.iso.sha256
shasum -a 256 latest-nixos-minimal-x86_64-linux.iso
```

The virtual machine I tested has:

- 2 CPUs, 4 GB of RAM and a 20 GB disk
- UEFI firmware. On Proxmox that option is called `OVMF`, and the default there
  is `SeaBIOS`, so change it. This install doesn't work without UEFI
- Secure Boot turned off
- The installer in the virtual CD drive

### Connect to it

Start the VM. The installer opens on a black screen and you're already logged
in, so you only type two commands there:

```bash
# On the black screen of the installer
# A temporary password for the user of the installer, called nixos
passwd

# The address of the machine
ip a
```

Do the rest from your own computer, where you can paste:

```bash
# On your own computer
ssh nixos@192.168.1.53

# Now you're in the installer
sudo -i
```

### The disk

Look for the disk with the size you chose. Mine is `xvda`, and yours can be
`sda`:

```bash
# In the installer, as root
lsblk
```

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> The next commands delete everything on that disk. Check the name twice.
{: .prompt-danger }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

```bash
# In the installer, as root. Change xvda to the name of your disk
# If it's called nvme0n1, its parts are nvme0n1p1 and nvme0n1p2
parted /dev/xvda -- mklabel gpt
parted /dev/xvda -- mkpart root ext4 512MB 100%
parted /dev/xvda -- mkpart ESP fat32 1MB 512MB
parted /dev/xvda -- set 2 esp on
mkfs.ext4 -L nixos -i 8192 /dev/xvda1
mkfs.fat -F 32 -n boot /dev/xvda2
mount /dev/xvda1 /mnt
mkdir -p /mnt/boot
mount -o umask=077 /dev/xvda2 /mnt/boot
udevadm trigger --settle
nixos-generate-config --root /mnt
```

They make a small part to start the machine and a big one for everything else.
The last command writes `hardware-configuration.nix`, a second file with the
disks of your machine. You never touch that one.

If the disk already had something on it, `parted` asks you before it deletes it.

### How to read a Nix file

Almost every line is the same thing: the name of an option, an equals sign, a
value, and a semicolon.

```nix
networking.hostName = "nixdns";
services.openssh.enable = true;
```

- Text goes in quotes
- `true` and `false` turn things on and off
- A line that starts with `#` is a comment

Square brackets are a list, with spaces and no commas. Curly braces are a group
of options that go together:

```nix
environment.systemPackages = [
  pkgs.dig
  pkgs.vim
];

services.openssh = {
  enable = true;
  settings.PermitRootLogin = "no";
};
```

`pkgs` is short for packages, so `pkgs.vim` is the program Vim. Between `let`
and `in`, at the top of the file, there are names for values that the rest of
the file uses. When you see `${domain}` later, Nix puts the value of `domain`
there.

### The configuration file

Save this one on your own computer as `configuration.nix`:

```nix
# A small DNS server on NixOS 26.11, in one file.
# Change the 4 values under "let", and the records in "names".
{ pkgs, ... }:
let
  user = "alex";
  sshKey = "ssh-ed25519 AAAA...paste-your-public-key-here";
  lan = "192.168.1.0/24"; # your home network
  domain = "home.example.com";

  # The names of your home network. "ns" is this server, put its IP there. The 1
  # is the serial number, raise it when you change the list.
  names = pkgs.writeText "names" ''
    $TTL 3600
    @        IN SOA  ns.${domain}. admin.${domain}. ( 1 3600 600 604800 3600 )
    @        IN NS   ns.${domain}.
    ns       IN A    192.168.1.53
    nas      IN A    192.168.1.20
    printer  IN A    192.168.1.30
  '';
in
{
  # The disks and drivers of this machine, nixos-generate-config writes this file
  imports = [ ./hardware-configuration.nix ];

  boot.loader.systemd-boot.enable = true;
  boot.loader.efi.canTouchEfiVariables = true;
  # Keep 10 versions of the system in the boot menu
  boot.loader.systemd-boot.configurationLimit = 10;

  networking.hostName = "nixdns";
  time.timeZone = "UTC";

  # Lets the hypervisor see the IP and shut the VM down. Keep the one you use:
  services.xe-guest-utilities.enable = true; # XCP-ng
  # services.qemuGuest.enable = true; # Proxmox

  users.users.${user} = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
    openssh.authorizedKeys.keys = [ sshKey ];
  };
  # This user only logs in with the key, so sudo doesn't ask for a password
  security.sudo.wheelNeedsPassword = false;

  services.openssh = {
    enable = true;
    settings.PasswordAuthentication = false;
    settings.KbdInteractiveAuthentication = false;
    settings.PermitRootLogin = "no";
  };

  # The DNS server
  services.bind = {
    enable = true;
    # Your own names are answered here, everything else is asked to these two
    forwarders = [
      "1.1.1.1"
      "1.0.0.1"
    ];
    # Only this machine and your home network can use it
    cacheNetworks = [
      "127.0.0.0/8"
      "::1/128"
      lan
    ];
    zones.${domain} = {
      master = true;
      file = names;
      allowQuery = [
        "127.0.0.0/8"
        "::1/128"
        lan
      ];
    };
  };
  networking.firewall.allowedTCPPorts = [ 53 ];
  networking.firewall.allowedUDPPorts = [ 53 ];

  # The server itself uses the DNS servers your router gives it, not its own bind
  networking.resolvconf.useLocalResolver = false;

  # Programs. Add one to the list to install it, remove it to uninstall it
  environment.systemPackages = [
    pkgs.dig
    pkgs.vim
  ];

  # The version you installed first. Leave it like this, also after an upgrade
  system.stateVersion = "26.11";
}
```

What you change:

1. `user`: your user on the server
2. `sshKey`: your public SSH key, it lets you log in without a password
3. `lan`: your home network
4. `domain`: a name for your home
5. The list in `names`: your machines and their IP addresses. `ns` is this
   server, so it needs its own address
6. Only on Proxmox: put a `#` in front of the `xe-guest-utilities` line, and
   remove the one in front of `qemuGuest`

If you don't have an SSH key:

```bash
# On your own computer. Only if you don't have a key
ssh-keygen -t ed25519

# Copy what this one shows, it's your public key
cat ~/.ssh/id_ed25519.pub
```

The rest is ready. It turns on BIND, the same DNS program my Debian server used,
and opens port 53. If you want something else, look for it in the
[options search](https://search.nixos.org/options){:target="\_blank"}. It tells
you the name of each option and what you can write in it.

### Install it

```bash
# On your own computer, in another terminal: send the file
scp configuration.nix nixos@192.168.1.53:

# In the installer, as root: put it in its place, and install
cp /home/nixos/configuration.nix /mnt/etc/nixos/
nixos-install
```

It reads the file, downloads what it needs and builds the server. In my tests it
took less than 2 minutes. At the end it asks for a password for root. Then take
the installer out of the CD drive and restart:

```bash
# In the installer
reboot
```

### The first start

When it comes back, it's already a DNS server. Look at its address again,
because it can change:

```bash
# On the black screen of the server, log in as root with your password
ip a

# On your own computer, with that address
dig +short @192.168.1.53 nas.home.example.com
dig +short @192.168.1.53 nixos.org
```

If the two of them answer with an IP address, it works. Now go to your router,
reserve that address so it never changes, and put it as the DNS server of your
house. The `ns` line of the file needs that same address.

The first time you connect again you can get a big warning, because the server
isn't the installer anymore. That's normal here, and the first line fixes it:

```bash
# On your own computer: forget the installer, and connect to the server
ssh-keygen -R 192.168.1.53
ssh alex@192.168.1.53
```

## Change it and break it

### Add a name

Say you buy a TV and you want a name for it. Add a line with its name and its IP
address, and add 1 to the serial, the number that says the list changed:

```bash
# On the server
sudo -i
vim /etc/nixos/configuration.nix
```

```text
@        IN SOA  ns.${domain}. admin.${domain}. ( 2 3600 600 604800 3600 )
tv       IN A    192.168.1.40
```

Save it, and run the command that makes the server match the file:

```bash
# On the server, as root
nixos-rebuild switch
```

That took 13 seconds.

### Add a program

It's the same. Add it to the list and run `nixos-rebuild switch` again:

```nix
environment.systemPackages = [
  pkgs.dig
  pkgs.vim
  pkgs.htop
];
```

If you remove it from the list and run the command, it's gone.

### Mistake 1, an IP that doesn't exist

In the IP address of the TV I changed the 40 to 400, and those numbers only go
up to 255. I ran `nixos-rebuild switch` and got this in 8.5 seconds:

```text
Checking named configuration file...
dns_rdata_fromtext: ...-names:7: near '192.168.1.400': bad dotted quad
zone home.example.com/IN: not loaded due to errors.
```

NixOS checks the DNS settings before it uses them, so it stopped there, and DNS
kept answering the whole time. The full error has more than 70 lines. Look for
the one with your mistake.

I made the same kind of mistake on a copy of my Debian server, and there DNS
stopped after a restart. Debian can find it too, but you have to remember to run
the check first:

```bash
# On Debian
sudo named-checkconf -z
```

Change the 400 back to 40 and run `nixos-rebuild switch` before you go on.

### Mistake 2, the wrong port

This one is worse, because nothing is written wrong. DNS uses port 53, and I
wrote 35:

```nix
networking.firewall.allowedUDPPorts = [ 35 ];
```

For NixOS that file is correct, so it accepted it, and DNS stopped answering for
the other machines. But NixOS keeps the whole system you had before each change,
and one command goes back to it:

```bash
# On the server, as root
nixos-rebuild switch --rollback
```

That took 4 seconds.

### Two traps when you go back

The first one is that going back doesn't fix your file. The 35 is still there,
and it comes back the next time you run the command. So go back first, and then
fix the file:

```bash
# On the server, as root: change the 35 back to 53, save, close, and run
vim /etc/nixos/configuration.nix
nixos-rebuild switch
```

The second one is that `--rollback` goes to the version just before. If you made
two bad changes, that one is broken too. Look at the list and go to the number
that worked:

```bash
# On the server, as root
nixos-rebuild list-generations
```

```text
Generation  Build-date           NixOS version  Current
4           2026-12-26 23:04:35  26.11          False
3           2026-12-26 23:04:15  26.11          True
2           2026-12-26 23:04:00  26.11          False
1           2026-12-26 22:29:33  26.11          False
```

```bash
# On the server, as root. 3 is an example, use the one that worked for you
nix-env --switch-generation 3 -p /nix/var/nix/profiles/system
/nix/var/nix/profiles/system/bin/switch-to-configuration switch
```

The same list shows up when the server starts, and that helps when it doesn't
start well:

![Image](./../../assets/img/imgs/261228-nixos-boot-menu.avif)

## Keep it and make it again

### Update it

```bash
# On the server, as root
nixos-rebuild switch --upgrade
```

It took about 2 minutes, more or less the same as Debian.

What you can't do is forget about it for years, like I did. Debian 12 gets
security updates for 5 years, until June 2028. Each NixOS version gets them for
7 months, so twice a year you go to a new one. NixOS 26.11 gets them until June
30, 2027.

When 27.05 comes out, in May 2027, it's this:

```bash
# NOT now, 27.05 isn't out yet. On the server, as root
# A channel is where NixOS gets the programs of one version
nix-channel --add https://channels.nixos.org/nixos-27.05 nixos
nixos-rebuild boot --upgrade
reboot
```

### Let it update itself

My server runs the small updates by itself, on Sundays at 04:40. NixOS already
has an option for that, but it doesn't know if DNS works after the update. So
the clanker added a check: if DNS doesn't answer, the server goes back to the
version before and stops updating until somebody looks at it.

Save it on your own computer as `auto-update.nix`, and change `homeName` to a
name that your server knows:

```nix
# Updates this DNS server by itself once a week, and goes back if DNS stops answering.
# It stays on the same NixOS version, a new one is always changed by hand.
# Options: nixos/modules/tasks/auto-upgrade.nix
{ pkgs, ... }:
let
  homeName = "nas.home.example.com"; # a name this server has to answer
  internetName = "nixos.org";

  state = "/var/lib/auto-update";
  profile = "/nix/var/nix/profiles/system";
  channels = "/nix/var/nix/profiles/per-user/root/channels";

  works = ''
    answers() { dig +short +time=2 +tries=1 "@$1" "$2" A 2>/dev/null | grep -qE '^[0-9.]+$'; }
    # If the internet itself is down, only the name of the house counts
    works() {
      answers 127.0.0.1 ${homeName} &&
        { answers 127.0.0.1 ${internetName} || ! answers 1.1.1.1 ${internetName}; }
    }
  '';
  tools = with pkgs; [
    coreutils
    dig
    gnugrep
  ];

  # Before the update: DNS has to work, and the version to go back to is saved
  before = pkgs.writeShellApplication {
    name = "before-update";
    runtimeInputs = tools;
    text = ''
      ${works}
      works || { echo "DNS doesn't answer already, so nothing is updated"; exit 1; }
      system=$(readlink ${profile}) channel=$(readlink ${channels} || true)
      echo "$system $channel" > ${state}/before
      echo "Before the update: $system"
    '';
  };

  after = pkgs.writeShellApplication {
    name = "check-update";
    runtimeInputs = tools ++ [
      pkgs.nix
      pkgs.systemd
    ];
    text = ''
      ${works}
      kernel() { readlink "$1"/{initrd,kernel,kernel-modules}; }
      [ "$(systemctl show -p ActiveState --value nixos-upgrade.service)" != activating ] || exit 0
      read -r system channel < ${state}/before
      # A new kernel waits for the restart, the check runs again after it
      if [ "$(readlink ${profile})" != "$system" ] &&
        [ "$(kernel /run/booted-system)" != "$(kernel ${profile})" ]; then
        echo "Waiting for the restart"; exit 0
      fi

      for _ in $(seq 20); do
        if works; then rm ${state}/before; echo "DNS answers, the update stays"; exit 0; fi
        sleep 2
      done

      echo "DNS doesn't answer. Going back to $system, and no more updates until somebody looks"
      touch ${state}/stopped
      rm ${state}/before
      number() { echo "$1" | grep -oE '[0-9]+' || true; }
      nix-env -p ${profile} --switch-generation "$(number "$system")"
      old=$(number "$channel")
      [ -z "$old" ] || nix-channel --rollback "$old"
      if [ "$(kernel /run/booted-system)" = "$(kernel ${profile})" ]; then
        ${profile}/bin/switch-to-configuration switch || true
        works && echo "DNS answers again"
      else
        ${profile}/bin/switch-to-configuration boot
        systemctl reboot
      fi
    '';
  };
in
{
  system.autoUpgrade = {
    enable = true;
    dates = "Sun 04:40";
    # Only when there's a new kernel
    allowReboot = true;
  };

  systemd.tmpfiles.rules = [ "d ${state} 0755 root root -" ];

  systemd.services.nixos-upgrade = {
    unitConfig = {
      ConditionPathExists = "!${state}/stopped";
      OnSuccess = [ "check-update.service" ];
      OnFailure = [ "check-update.service" ];
    };
    serviceConfig.ExecStartPre = "${before}/bin/before-update";
  };

  systemd.services.check-update = {
    description = "Check DNS after an update, and go back if it doesn't answer";
    restartIfChanged = false;
    unitConfig.ConditionPathExists = "${state}/before";
    environment.HOME = "/root";
    serviceConfig = {
      Type = "oneshot";
      ExecStart = "${after}/bin/check-update";
    };
  };
  # The check after a restart
  systemd.timers.check-update = {
    wantedBy = [ "timers.target" ];
    timerConfig.OnBootSec = "1min";
  };

  # You see it when you log in
  environment.loginShellInit = ''
    [ ! -e ${state}/stopped ] || echo "Updates are stopped, the last one broke DNS. Turn them on again: sudo rm ${state}/stopped"
  '';
}
```

Then send it to the server:

```bash
# On your own computer
scp auto-update.nix alex@192.168.1.53:

# On the server, as root: put it next to the other one
cp /home/alex/auto-update.nix /etc/nixos/
vim /etc/nixos/configuration.nix
```

In `configuration.nix`, add it to the `imports` line, and run
`nixos-rebuild switch`:

```nix
imports = [ ./hardware-configuration.nix ./auto-update.nix ];
```

To try it without waiting for Sunday:

```bash
# On the server
sudo systemctl start nixos-upgrade
journalctl -u nixos-upgrade -u check-update
```

This is what it did in my tests:

| What happens                                 | What the server does                                     |
| -------------------------------------------- | -------------------------------------------------------- |
| Nothing new                                  | Stays the same                                           |
| A good update with a new kernel              | Restarts and stays on it                                 |
| An update that breaks DNS                    | Goes back in about 45 seconds                            |
| An update that breaks DNS, with a new kernel | Restarts, goes back and restarts again, almost 4 minutes |
| The internet is down                         | Stays, only the names of the house count                 |
| DNS already doesn't work before the update   | Doesn't update                                           |

It doesn't help if the new version can't start at all. For that, pick the old
one in the boot menu. And it only does the updates of the same version, the
change to 27.05 is still by hand.

### Save the files

```bash
# On your own computer, each time you change something on the server
scp alex@192.168.1.53:/etc/nixos/configuration.nix .
scp alex@192.168.1.53:/etc/nixos/auto-update.nix .
```

The files are what you can't lose. Mine are in a private repo.

### Make a template

A template is a copy that new servers start from. First make a copy of the VM,
so the real one keeps working. In that copy, delete what has to be different on
each machine, its SSH keys and its ID, and turn it off:

<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
 
<!-- tip=green, info=blue, warning=yellow, danger=red -->
 
> Run this only on the copy, never on the real server.
{: .prompt-warning }
 
<!-- prettier-ignore-end -->
<!-- markdownlint-restore -->

```bash
# On the black screen of the COPY, as root
rm /etc/ssh/ssh_host_* /etc/machine-id
rm -rf /var/lib/dhcpcd /var/db/dhcpcd
poweroff
```

Then convert it to a template. In XCP-ng and in Proxmox it's an option in the
menu of the VM.

### Make the server again

Create a new VM from the template. When it starts it already answers DNS, with
the names from the day you made the template. Then send it your newest files:

```bash
# On the black screen of the new VM, as root: its address
ip a

# On your own computer, with that address
scp configuration.nix auto-update.nix alex@192.168.1.54:
ssh alex@192.168.1.54

# On the new server
sudo -i
cp /home/alex/configuration.nix /home/alex/auto-update.nix /etc/nixos/
nixos-rebuild switch
```

In my test that took 42 seconds, from starting the VM until the newest name
answered.

The last step is your router. Give the new VM the address of the old server, and
restart it:

```bash
# On the new server, as root, after you change the router
reboot

# On your own computer: forget the old server
ssh-keygen -R 192.168.1.53
ssh alex@192.168.1.53
```

If you lose the template too, install it from zero like at the beginning, with
the same files. Copy `auto-update.nix` next to `configuration.nix` in
`/mnt/etc/nixos/` too, or the install fails, because the `imports` line looks
for it.

## Is it easier to maintain

I was curious, so I asked the clanker that made this server if NixOS is better
than Debian for my DNS servers. It said yes:

- **Easier to manage:** NixOS checked the file by itself and stopped the wrong
  IP address. After the wrong port, one command brought back the version that
  worked
- **Easier to make again:** you save two files and a template
- **Debian is better in one thing:** each version gets updates for 5 years, and
  on NixOS you move to a new one twice a year

And what do I think? Based on what I've seen, it seems easier to manage, and
also easier to make again. But this server is only a few days old, so I'll run
it for a couple of weeks and let you know how it goes.

### What comes next

If it keeps working, the other two DNS servers move to NixOS too. Only after
that comes my Kubernetes cluster. In the comments of my Nix video, a viewer
called Jeremy says they run a cluster of five servers, all with NixOS. I haven't
tried it on mine. If you did it, tell me how in the comments of the video.

## All the times

These are from my own tests, on virtual machines on XCP-ng. A script typed the
commands, so by hand it takes longer.

| Test                                     | NixOS         | Debian                      |
| ---------------------------------------- | ------------- | --------------------------- |
| Install from the ISO                     | 108 and 113 s | Not timed                   |
| From an empty disk until DNS answers     | 2 min 30 s    | Not timed                   |
| Add a name                               | 13.3 s        | Not timed                   |
| A wrong IP address                       | Refused       | DNS stopped after a restart |
| Go back after the wrong port             | 3.9 s         | Not timed                   |
| Updates of the same version              | 2 min 11 s    | About 2 min, 212 packages   |
| New version, 26.05 to 26.11 and 12 to 13 | 1 min 48 s    | 3 min 20 s                  |
| Make it again from the template          | 42 s          | Not timed                   |

The updates aren't a race, the packages weren't the same ones. The times of the
new versions don't include the restart.

## Two surprises

- **Debian 13 changed my DNS settings:** when I updated a copy of the old server
  from Debian 12 to 13, the update removed the `localhost` zones from BIND, and
  that copy stopped answering `localhost`
- **On NixOS, BIND started before the network:** my real server copies its names
  from another DNS server, not from a list in the file. On the first start it
  tried to copy them before the network was ready, and my local names didn't
  answer. If you do it like that, these lines fix it:

```nix
systemd.services.bind = {
  wants = [ "network-online.target" ];
  after = [ "network-online.target" ];
};
```

## Things I said in the video that need more detail

- **"The first four are the ones you change"**: you also change the list of
  names, with the address of `ns`, and on Proxmox the line of the guest tools
- **"Three servers that run apps together"**: I corrected that one right after.
  My Kubernetes cluster has 6, 3 control plane nodes and 3 worker nodes
- **"But you cannot compare Debian and NixOS because they're different"**: that
  was a joke, I had just compared them for 10 minutes

## Sources

**NixOS**

- [NixOS manual, manual installation](https://nixos.org/manual/nixos/stable/#sec-installation-manual){:target="\_blank"}
- [NixOS manual, the configuration file](https://nixos.org/manual/nixos/stable/#sec-configuration-file){:target="\_blank"}
- [NixOS manual, upgrading](https://nixos.org/manual/nixos/stable/#sec-upgrading){:target="\_blank"}
- [NixOS manual, rolling back](https://nixos.org/manual/nixos/stable/#sec-rollback){:target="\_blank"}
- [NixOS 26.11 announcement](https://nixos.org/blog/announcements/2026/nixos-2611){:target="\_blank"}
- [NixOS options search](https://search.nixos.org/options){:target="\_blank"}
- [The BIND module, with the check of the settings](https://github.com/NixOS/nixpkgs/blob/nixos-26.11/nixos/modules/services/networking/bind.nix){:target="\_blank"}
- [The automatic updates module](https://github.com/NixOS/nixpkgs/blob/nixos-26.11/nixos/modules/tasks/auto-upgrade.nix){:target="\_blank"}

**Debian and Proxmox**

- [Debian long term support](https://wiki.debian.org/LTS){:target="\_blank"}
- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html){:target="\_blank"}

**Videos**

- [Wolfgang's Channel, What's on my Home Server 2025, NixOS Edition](https://youtu.be/f-x5cB6qCzA){:target="\_blank"}
- [Nix Is All Over YouTube. Do Mac Users Actually Need It?](https://youtu.be/20IAO2Fpn2c){:target="\_blank"},
  my last video about Nix

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
