# Fedora 43 Gaming Mode Guide

This document explains:

1. How to enable **Gaming Mode** (maximum performance)
2. How to return to **Daily / Battery Mode**
3. How everything was configured
4. How to completely undo all changes

---

# 🎮 Enabling Gaming Mode (Maximum Performance)

⚠️ Switching to Dedicated GPU mode requires a reboot.

## Step 1 — Run the Gaming Mode Command

```bash
sudo sh -c '
supergfxctl -m AsusMuxDgpu &&
asusctl profile set Performance &&
tuned-adm profile balanced &&
powerprofilesctl set performance &&
echo "Gaming mode enabled. Reboot now."
'
```

## Step 2 — Reboot

```bash
reboot
```

---

## What Gaming Mode Does

* Switches GPU to **Dedicated RTX 4070 only**
* Sets ASUS firmware profile to **Performance**
* Uses TuneD **balanced** profile (no artificial limits)
* Sets platform power profile to **performance**
* Increases fan curve and power limits

---

# 🔋 Returning to Daily / Battery Mode

⚠️ Switching GPU modes requires a reboot.

## Step 1 — Run the Daily Mode Command

```bash
sudo sh -c '
supergfxctl -m Hybrid &&
asusctl profile set Balanced &&
tuned-adm profile balanced-battery &&
powerprofilesctl set balanced &&
echo "Daily mode enabled. Reboot now."
'
```

## Step 2 — Reboot

```bash
reboot
```

---

## What Daily Mode Does

* Switches to **Hybrid GPU mode** (iGPU primary, RTX powers down)
* Sets ASUS firmware to **Balanced**
* Activates TuneD **balanced-battery** profile
* Sets platform power profile to **balanced**
* Reduces fan noise and improves battery life

---

# ⚡ Optional: Soft Gaming Mode (No Reboot)

If already in Hybrid mode and you just want more performance without changing GPU mode:

```bash
sudo sh -c '
asusctl profile set Performance &&
tuned-adm profile balanced &&
powerprofilesctl set performance
'
```

This boosts CPU and fan behavior but does not change GPU mode.

---

# 🧠 How We Set Everything Up

Below are the components used and how they were configured.

## 1. Deep Sleep Fix (Suspend Reliability)

Added to GRUB:

```
mem_sleep_default=deep
```

Regenerated GRUB configuration and rebooted.

This forces reliable S3 sleep instead of s2idle.

---

## 2. NVIDIA Power Management

Created:

```
/etc/modprobe.d/nvidia-power.conf
```

With:

```
options nvidia NVreg_DynamicPowerManagement=0x02
```

Then rebuilt initramfs:

```bash
sudo dracut --force
```

This allows the RTX 4070 to fully power down when idle.

---

## 3. Installed and Enabled Required Tools

```bash
sudo dnf install asusctl supergfxctl tuned
sudo systemctl enable supergfxd --now
sudo systemctl enable tuned --now
```

These provide:

* GPU switching (supergfxctl)
* ASUS firmware control (asusctl)
* Kernel/CPU tuning (tuned)

---

# 🧨 How To Tear Everything Down (Full Revert)

If you ever want to completely undo these optimizations:

---

## 1. Remove NVIDIA Power Override

```bash
sudo rm /etc/modprobe.d/nvidia-power.conf
sudo dracut --force
```

Reboot.

---

## 2. Restore Default Sleep Behavior

Edit GRUB:

```bash
sudo nano /etc/default/grub
```

Remove:

```
mem_sleep_default=deep
```

Rebuild GRUB:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Reboot.

---

## 3. Disable TuneD

```bash
sudo systemctl disable tuned --now
```

---

## 4. Remove ASUS / GPU Control Tools (Optional)

```bash
sudo dnf remove asusctl supergfxctl tuned
```

Reboot.

---

# ✅ Final State Summary

## Gaming Mode

* Dedicated GPU
* Performance firmware profile
* Performance power profile
* Maximum clocks and cooling

## Daily Mode

* Hybrid GPU
* Balanced firmware profile
* Balanced-battery tuning
* Lower temps and better battery life

---

You now have a clean, reversible performance system with reliable suspend, controlled thermals, and proper GPU power management.
