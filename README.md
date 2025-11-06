# Useful Stuff

---

### Dual-boot Setup

See your UEFI entries with:

```sudo efibootmgr```
(use `-v` for verbose mode)

___BootCurrent___ is the system currently running when you call this command.

If you want to choose your default system, you can use:

```bash
sudo efibootmgr -o XXXX YYYY ZZZZ ...
```

> Note: this has the same effect as changing the boot order in BIOS/UEFI settings.
> For dual-booting Linux and Windows, you should set Linux as the default entry so you get access to GRUB at boot time.

---

### Set a Default Entry in GRUB

> This is useful when dual-booting Linux and Windows. Windows needs to reboot several times during updates, so making it the default GRUB entry prevents booting back into Linux accidentally.

List all GRUB entries:

```bash
sudo grep "menuentry " /boot/grub2/grub.cfg | cut -d"'" -f2
```

Note your Windows entry name, for example:

> **Windows Boot Manager (on /xxx/xxxxxx)**

Edit `/etc/default/grub` and add:

```bash
GRUB_DEFAULT="Windows Boot Manager (on /xxx/xxxxxx)"
```

Update the GRUB config:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Now reboot — Windows should be the default entry in GRUB.

> Note: in Fedora there is no `update-grub` command like in many tutorials.

---

### Reduce the Number of Retained Kernels in Fedora

> I find it annoying to have many Fedora entries in GRUB: 3 kernels are kept by default + a rescue entry = 4 entries.

```bash
sudo dnf config-manager setopt 'installonly_limit=2'
```

This is equivalent to editing:

```
/etc/dnf/dnf.conf
```

---

### Remove an Installed Kernel

List all installed kernels:

```bash
rpm -qa kernel
```

Remove one:

```bash
sudo dnf remove kernel-core-X.XX.XX
```

---

### SCREEN

> I typically use `screen` to quickly run long jobs and be able to close my terminal.

Create a session:

```bash
screen -S Session_Name
```

Run your job, then press **Ctrl + A, then D** to detach (keep it running in the background).

Reattach with:

```bash
screen -r Session_Name
```

Type `exit` inside the session to close it.

---

### NANO

Add Python syntax highlighting by creating `~/.nanorc` and adding:

```bash
include /usr/share/nano/python.nanorc
```

Useful shortcuts:

* **Ctrl + A** → start of line
* **Ctrl + E** → end of line
* **Ctrl + K** → cut
* **Ctrl + U** → paste
* **Ctrl + S**, then **Ctrl + X** → save and exit

---

### VS CODE

Enable automatic trimming of trailing whitespace:
Search in settings for **Files: Trim Trailing Whitespace** and enable it.

A few shortcuts:

* **Ctrl + L** → select line
* **Ctrl + Shift + /** → comment line
* **Ctrl + D** → select current word; repeat to multi-select occurrences
* **Ctrl + Shift + P** → open command palette

---

### DNF

* `dnf update` is an alias for `upgrade`
* You can use `dnf rm` instead of `dnf remove`
* `dnf autoremove` works like `apt autoremove`

---

### ATUIN

A very powerful and nice history manager.

📄 Reference: [https://github.com/atuinsh/atuin](https://github.com/atuinsh/atuin)

Themes can be changed in `~/.config/atuin/config.toml`

* Uncomment `[theme]`
* Uncomment `name=themename`

Available themes by default: **default, autumn, marine**

---

### Terminal-based File Browser: WALK

A nice terminal-based file browser.

📄 Reference: [https://github.com/antonmedv/walk](https://github.com/antonmedv/walk)

Press **space** to toggle file preview (with pixelated image previews).

Install a Nerd Font to get folder/file icons.

You can edit the app used for each extension with:

```bash
export WALK_OPEN_WITH="ext:app"
```

However, I still haven’t managed to make GUI apps launch fully in the background while continuing to browse.

---

### List of Useful Small Tips

```bash
cd -
```

→ go back to the previous directory

Open a file in the default GUI application:

```bash
xdg-open file.pdf
```

Browse system folders with the graphical file manager:

```bash
sudo nautilus
```

---

