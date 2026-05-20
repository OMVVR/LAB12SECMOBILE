# Android Root Detection Bypass using Medusa & Frida

## 📌 Overview

This laboratory demonstrates how Android root detection mechanisms can be bypassed using dynamic instrumentation tools such as **Medusa** and **Frida**.

The project explores:
- Root detection techniques used in Android applications
- Automated bypass using Medusa
- Manual bypass using Frida scripts
- Validation and troubleshooting processes
- Security recommendations for developers

---

## 🎯 Objectives

- Understand Android root detection mechanisms
- Configure an Android emulator with Frida
- Use Medusa for automated root bypass
- Validate successful bypass execution
- Implement a manual Frida-based bypass as an alternative

---

## 🛠️ Technologies & Tools

| Tool / Technology | Purpose |
|---|---|
| Android Emulator | Testing environment |
| Frida | Dynamic instrumentation framework |
| Medusa | Automated instrumentation & bypass framework |
| ADB | Android device communication |
| JavaScript | Frida scripting |

---

## 🧪 Technical Environment

| Component | Specification |
|---|---|
| Emulator | `emulator-5554` |
| Android Version | API 30+ |
| Frida Server | 16.x+ |
| Medusa | Instrumentation framework |
| Target APK | Android app with root detection |

---

# 📂 Project Workflow

---

# Phase 1 — Android & Frida Environment Setup

## 1. Start Frida Server

```bash
adb root
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell /data/local/tmp/frida-server -l 0.0.0.0 &
```

## 2. Verify Connection

```bash
adb devices
frida-ps -U
```

✅ Expected Result:
- Emulator detected successfully
- Frida connected properly

---

# Phase 2 — Medusa Installation

Medusa is used to automate security bypass modules.

## Installation

```bash
pip install medusa
```

<img width="913" height="392" alt="1 (1)" src="https://github.com/user-attachments/assets/e0b2e07e-fc45-4bdf-8b9c-0d09e744f16f" />


---

# Phase 3 — Launch Medusa & Connect to Emulator

## Start Medusa

```bash
python medusa.py -p com.example.rootcheck
```

## Steps Performed

1. Launch Medusa
2. Load instrumentation modules
3. Select Android emulator
4. Retrieve Android system properties

<img width="947" height="481" alt="2" src="https://github.com/user-attachments/assets/608e6c96-b2ca-4f0c-8631-37a11e9d89f1" />

---

## Retrieved System Properties

| Property | Value |
|---|---|
| ro.product.manufacturer | Google |
| ro.product.name | sdk_gphone64_x86_64 |
| ro.build.version.codename | REL |
| ro.build.version.min_supported_target_sdk | 28 |

---

# Phase 4 — Enable Root Bypass Module

Medusa provides ready-to-use root bypass modules.

## Activate Root Bypass

```bash
use bypass/root/android
set PACKAGE com.example.rootcheck
run
```

## Common Modules

| Module | Purpose |
|---|---|
| bypass/root/file_exists | Hook `File.exists()` |
| bypass/root/build_tags | Override `Build.TAGS` |
| bypass/root/runtime_exec | Block shell commands |

---

# Phase 5 — Validate the Bypass

After enabling bypass modules:

✅ Application launches normally  
✅ No “Root Detected” warning  
✅ Restricted features become accessible  
✅ Logs show bypassed checks

---

# Phase 6 — Troubleshooting

| Problem | Solution |
|---|---|
| Device not detected | Verify `adb devices` and restart Frida |
| Bypass module fails | Check package name |
| Application crashes | Disable modules one by one |
| Frida Server unresponsive | Restart emulator |

---

# 🅱️ Alternative Method — Pure Frida Bypass

If Medusa is unavailable, a manual Frida script can be used.

---

# Frida Root Bypass Script

```javascript
Java.perform(function () {

    console.log("[*] Loading root bypass script...");

    // Bypass File.exists detection
    var File = Java.use("java.io.File");

    File.exists.implementation = function () {

        var path = this.getAbsolutePath();

        if (path.indexOf("su") !== -1 ||
            path.indexOf("Superuser") !== -1) {

            console.log("[+] Blocked root file check: " + path);
            return false;
        }

        return this.exists();
    };

    // Bypass Build.TAGS
    var Build = Java.use("android.os.Build");

    Build.TAGS.value = "release-keys";

    console.log("[+] Build.TAGS modified");

    // Bypass Runtime.exec
    var Runtime = Java.use("java.lang.Runtime");

    Runtime.exec.overload('[Ljava.lang.String;')
        .implementation = function(cmd) {

        console.log("[+] Blocked command: " + cmd);

        return this.exec(new Array());
    };

    console.log("[+] Root bypass loaded successfully");

});
```

---

# Execute the Frida Script

```bash
frida -U -f com.example.rootcheck -l bypass_root.js
```

---

# 🔍 Root Detection Techniques & Bypass Methods

| Detection Method | Bypass Technique | Tool |
|---|---|---|
| Search for `su` binary | Hook `File.exists()` | Medusa / Frida |
| `Build.TAGS` = test-keys | Override value | Medusa / Frida |
| Shell execution (`su`) | Hook `Runtime.exec()` | Medusa / Frida |
| PATH environment checks | Hook `System.getenv()` | Frida |
| Native checks | Hook JNI / Frida Gadget | Frida |

---

# 📊 Exploitation Flow

```text
Target Android Application
            ↓
     Frida Server / Medusa
            ↓
 Hook Detection Methods
            ↓
 Force False Results
            ↓
 Application Bypassed
```

---

# 🔐 Recommendations for Developers

To strengthen Android root detection:

1. Implement native checks using C/C++
2. Detect Frida processes and ports
3. Use server-side verification
4. Obfuscate sensitive code
5. Perform integrity verification regularly

---

# ✅ Checklist

- [x] Android emulator configured
- [x] Frida Server installed
- [x] Medusa installed
- [x] Target APK deployed
- [x] Root bypass enabled
- [x] Validation completed
- [x] Frida fallback script tested
- [x] Full documentation completed

---

# 📚 Key Learnings

This laboratory demonstrated:

- Weaknesses of Java-only root detection
- Efficiency of Medusa automation
- Flexibility of Frida scripting
- Importance of layered security defenses

Root bypassing remains a critical technique in mobile application security testing and reverse engineering.

---

# 📖 Resources

- Frida Documentation
- Frida GitHub Repository
- OWASP MASVS
- Android Security Documentation

---

# 👨‍💻 Author

**Omar Haouani**  
Mobile Application Security Lab  
