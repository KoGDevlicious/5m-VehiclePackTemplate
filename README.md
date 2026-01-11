# 🚗 FiveM Vehicle Pack Template

A clean, organized template for adding custom vehicles to your FiveM server.

---

## 📁 Folder Structure

```
Vehicle-Template/
├── fxmanifest.lua
├── stream/
│   ├── car1/          ← YFT & YTD files
│   └── car2/
└── data/
    ├── CAR1/          ← Meta files
    └── CAR2/
```

---

## 📖 Installation Guide

### Step 1: Prepare Your Vehicle Files

When you download a vehicle, you'll typically receive:

**Stream Files** (3D models & textures)
| File | Description |
|------|-------------|
| `vehiclename.yft` | Vehicle model |
| `vehiclename.ytd` | Vehicle textures |
| `vehiclename_hi.yft` | High-detail model *(optional)* |

**Meta Files** (vehicle data)
| File | Description |
|------|-------------|
| `vehicles.meta` | Spawn name, class, etc. |
| `handling.meta` | Driving physics |
| `carcols.meta` | Color options |
| `carvariations.meta` | Livery/mod variations |
| `vehiclelayouts.meta` | Seat positions *(not always included)* |

---

### Step 2: Create Folders for Your Vehicle

For a vehicle called `adder`:

1. In the `stream` folder → create: `adder`
2. In the `data` folder → create: `ADDER`

---

### Step 3: Place Your Files

**Stream folder** (`stream/adder/`)
```
adder.yft
adder.ytd
adder_hi.yft (if provided)
```

**Data folder** (`data/ADDER/`)
```
vehicles.meta
handling.meta
carcols.meta
carvariations.meta
vehiclelayouts.meta (if provided)
```

---

### Step 4: Update the fxmanifest.lua

Open `fxmanifest.lua` and customize:

```lua
name 'My Vehicle Pack'
version 'v1.0'
author 'YourName'
description 'Custom Vehicle Pack'
```
> ⚠️ **Note:** Remove any meta file entries that your vehicle doesn't include (e.g., `vehiclelayouts.meta`)

---

## ➕ Adding Multiple Vehicles

Duplicate the files for each additional vehicle:
---

## 🔧 Troubleshooting

| Problem | Solution |
|---------|----------|
| Vehicle invisible | Ensure `.yft` file is in the stream folder |
| No textures | Ensure `.ytd` file is in the stream folder |
| Won't spawn | Verify spawn name in `vehicles.meta` |
| Game crashes | Missing or corrupted meta file |
| Vehicle floats/sinks | Check `handling.meta` suspension values |

---

## 📄 License

Free to use and modify.

---

**Made by OS-Dev**
