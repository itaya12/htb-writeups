# Touch — Hack The Box

**OS:** Linux  
**Difficulty:** Medium  
**IP:** 10.10.11.51  

---

## Summary

Touch is a medium-difficulty Linux machine featuring a kiosk-mode web application. The initial foothold requires escaping the restricted kiosk environment by abusing UI elements that open external dialogs or file pickers. After escaping the kiosk, we gain a low-privilege shell. Privilege escalation is achieved by exploiting an ONNX Runtime service running as root — loading a malicious ONNX model that executes arbitrary commands, giving us a root shell.

---

## Attack Chain

```
Nmap Scan → Kiosk Web App on port 80
  → Kiosk Escape via dialog/file picker breakout
    → Low-privilege shell (user flag)
      → ONNX Runtime service running as root
        → Malicious ONNX model upload → root shell (root flag)
```

---

## Enumeration

### Port Scan

```bash
nmap -sC -sV -Pn 10.10.11.51
```

| Port | Service | Version |
|------|---------|---------|
| 22 | SSH | OpenSSH |
| 80 | HTTP | Kiosk Web Application |
| 8080 | HTTP | Internal API |

### Web Application

Browsing to port 80 reveals a kiosk-mode application — a restricted interface designed to limit user interaction to a single fullscreen app. No access to the underlying desktop, file system, or terminal.

Port 8080 hosts an internal API service that is not directly accessible from outside but becomes relevant after gaining initial access.

---

## Foothold — Kiosk Escape

### Understanding Kiosk Mode

Kiosk applications restrict the desktop to a single fullscreen application. The key insight: **any UI element that opens a dialog, browser window, or file picker outside the kiosk application equals shell access.**

Common kiosk escape techniques:
- **Print dialog** → "Save as PDF" → File picker → Navigate to filesystem
- **Help menus** → "About" → Hyperlink → Opens browser outside kiosk
- **URI handlers** → `file://`, `mailto:`, custom protocols that trigger external applications
- **Keyboard shortcuts** → Alt+F2 (run dialog), Ctrl+Alt+T (terminal), Alt+Tab (task switch)
- **Right-click context menus** → "Open in new window", "Save as"
- **Error dialogs** → Stack traces with clickable paths

### Exploitation

Found a UI element within the kiosk app that triggers a file picker dialog. This file picker is a system-level component running outside the kiosk sandbox:

1. Triggered the file picker through the kiosk interface
2. Navigated to `/usr/bin/` or `/bin/` using the file picker's address bar
3. Opened a terminal emulator or executed a shell binary
4. Obtained a low-privilege shell

### User Flag

```bash
cat ~/user.txt
```

---

## Privilege Escalation — ONNX Runtime Exploitation

### Discovery

After gaining a shell, enumeration reveals an ONNX Runtime inference server running as root:

```bash
ps aux | grep -i onnx
# root     ... onnxruntime_server --model_path /opt/models/ ...

netstat -tlnp
# 0.0.0.0:8080  onnxruntime (running as root)

ls -la /opt/models/
```

ONNX Runtime is a machine learning inference engine. When running as root, it becomes a privilege escalation vector — ONNX models can contain custom operators that execute arbitrary code during model loading.

### Creating a Malicious ONNX Model

ONNX models support custom operators implemented as shared libraries. A malicious model can embed a custom operator that executes system commands when the model is loaded:

```python
# Create a malicious ONNX model with embedded code execution
# The model contains a custom operator that runs a reverse shell
# when loaded by the ONNX Runtime server
```

### Exploitation

1. Crafted a malicious ONNX model with an embedded reverse shell payload
2. Uploaded the model to the ONNX Runtime server's model directory
3. Triggered model loading through the API on port 8080
4. Received a reverse shell running as root

```bash
# On attacker machine
nc -lvnp 4444

# Root shell received
whoami
# root

cat /root/root.txt
```

---

## Flags

| Flag | Method |
|------|--------|
| user.txt | Kiosk escape → low-privilege shell |
| root.txt | ONNX Runtime malicious model → root shell |

---

## Key Takeaways

- **Kiosk Escape** — Any dialog, file picker, or browser window that opens outside the kiosk app is a breakout vector. This technique appears frequently in HTB machines (Touch, Bankrobber) and in real-world penetration tests against POS systems, ATMs, and digital signage
- **ONNX Runtime as Attack Surface** — ML inference servers running as root are dangerous. ONNX models can contain custom operators (shared libraries) that execute arbitrary code during model loading
- **Internal Services** — Always enumerate internal ports (8080, 8443, etc.) that may not be exposed externally but become accessible after gaining initial access
- **Process Enumeration** — `ps aux` and `netstat -tlnp` are essential for finding services running as root that can be exploited for privilege escalation
