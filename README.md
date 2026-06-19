# 🧪 OpenWrt B860H Lab Firmware  
> ⚡ minimal base • modular stack • experimental playground

---

<p align="center">
  <img src="https://img.shields.io/badge/OpenWrt-6.x-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/ARCH-arm64-black?style=for-the-badge">
  <img src="https://img.shields.io/badge/STATUS-lab--active-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/MODE-debug%20%7C%20tweak-orange?style=for-the-badge">
</p>

---

## 🧠 // OVERVIEW

This is not your typical firmware.

This is a **controlled chaos lab** for:

```
[ system debugging ]
[ network experimentation ]
[ wireless tuning ]
[ reproducible failure analysis ]
```

Built for **B860H (arm64)** running OpenWrt-based system.

---

## 🎯 // OBJECTIVE

- keep baseline **clean & minimal**
- allow **deep inspection (low-level)**
- support **modular network roles**
- enable **repeatable debugging**

---

## ⚙️ // PLATFORM

| key        | value        |
|------------|-------------|
| device     | B860H       |
| arch       | arm64       |
| kernel     | 6.x         |
| base       | OpenWrt     |

---

## 🧩 // ARCHITECTURE

```
        [ WAN / CLIENT ]
               │
               ▼
        ┌────────────┐
        │   ROUTER   │
        └────────────┘
               │
               ▼
        [ LAN / AP ]
```

Optional layer:
```
[ tunnel / proxy / custom routing ]
```

---

## 📡 // WIRELESS NOTES

Baseline rules:

- use safe channels → `1 / 6 / 11`
- avoid regulatory restricted freq
- always verify state:

```bash
iw dev
logread -f
```

---

## 🔥 // CORE STACK

```
netifd
hostapd
wpa_supplicant
dnsmasq
```

optional:

```
proxy / tunnel engine
custom routing logic
```

---

## 🧰 // DEBUG MODE

### ▸ logs
```bash
logread -f
dmesg
```

### ▸ interface
```bash
ip a
iw dev
```

### ▸ process
```bash
ps | grep hostapd
ps | grep wpa
```

---

## 🧪 // FAILURE PATTERNS

### ❗ interface "UP" but dead
```
check:
- link state
- association
- supplicant log
```

---

### ❗ AP not visible
```
check:
- channel config
- regulatory domain
- restart hostapd
```

---

### ❗ throughput collapse
```
check:
- interference
- power stability
- bitrate:
  iw dev wlan0 link
```

---

## 🔄 // SAFE WORKFLOW

```
[1] backup config
[2] capture baseline log
[3] apply change (one by one)
[4] compare result
```

---

## 🧬 // LAB RULES

```
> every error = signal
> reproduce before fix
> root cause > quick patch
> keep environment clean
```

---

## 🚧 // ROADMAP

- kernel tuning
- driver behavior analysis
- network isolation lab
- performance profiling

---

## ⚠️ // DISCLAIMER

```
THIS IS NOT A CONSUMER FIRMWARE
```

Use for:

- debugging
- testing
- experimentation

Not for:

- plug & play usage
- production without validation

---

## 🤝 // CONTRIBUTE

Drop:

- logs
- weird behavior
- reproducible case
- ideas

---

## 🧃 // FINAL

```
if it's too easy → you're not digging deep enough
```


Tinggal upload ke rep
