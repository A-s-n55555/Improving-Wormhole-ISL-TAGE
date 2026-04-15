# Wormhole WISL-TAGE Branch Predictor (ChampSim)

This repository contains the implementation and evaluation of:

* ISL-TAGE (Instruction Spatial Locality TAGE)
* WISL-TAGE (Wormhole ISL-TAGE)
* CGWA (Confidence-Gated Wormhole Activation)

All predictors are integrated into the ChampSim microarchitectural simulator.

---

## 📌 Prerequisites

Make sure the following are installed:

* GCC / G++ (>= 7)
* Make
* Python 3
* Git
* zlib

On Ubuntu:

```bash
sudo apt update
sudo apt install build-essential git python3 zlib1g-dev
```

---

## 📂 Repository Structure

```
.
├── branch/                  # Custom branch predictors
│   ├── isl_tage.bpred
│   ├── wisl_tage_v2.bpred
    ├── cgwa_wisl_tage_v4.cbpred
│   ├── tracer.h
    ├── utils.h
│   └── predictor.h/predictor_v2.h/predictor_isl.h
│
├── build_champsim.sh       # Build script
├── run_champsim.sh         # Run script
├── bin/                    # Compiled binaries
├── traces/                 # SPEC trace files (.xz)
└── results/                # Output logs
```

---

## ⚙️ Step 1: Build ChampSim

Use the build script to compile ChampSim with your predictor.

### Example:

```bash
./build_champsim.sh isl_tage no no no no lru 1
```

### Format:

```bash
./build_champsim.sh <branch_predictor> <l1i> <l1d> <l2c> <llc> <replacement> <cores>
```

### For your predictors:

```bash
# ISL-TAGE
./build_champsim.sh isl_tage no no no no lru 1

# WISL-TAGE
./build_champsim.sh wisl_tage no no no no lru 1

# CGWA-WISL-TAGE
./build_champsim.sh cgwa_wisl_tage no no no no lru 1
```

---

## ▶️ Step 2: Run Simulation

### Basic Run:

```bash
./run_champsim.sh <binary_name> <warmup> <simulation> <trace>
```

### Example:

```bash
./run_champsim.sh isl_tage-no-no-no-no-lru-1core 10 50 458.sjeng-31B.champsimtrace.xz
```

---

## 📊 Parameters Explained

| Parameter  | Meaning                                    |
| ---------- | ------------------------------------------ |
| warmup     | Instructions (in millions) for warmup      |
| simulation | Instructions (in millions) for measurement |
| trace      | Input workload                             |

Example:

```
10 50 → 10M warmup + 50M simulation
```

---

## 📁 Step 3: Add Traces

Download SPEC CPU2017 traces and place them in:

```
traces/
```

Example:

```
traces/458.sjeng-31B.champsimtrace.xz
traces/602.gcc_s-1850B.champsimtrace.xz
```

---

## 📈 Step 4: Output

After execution, results are stored in:

```
results/
```

Output includes:

* Branch prediction accuracy
* MPKI (Mispredictions Per Kilo Instruction)
* IPC stats

---

## 🧠 Predictor Details

### ISL-TAGE

* Adds spatial locality using `PC >> 6`
* Improves table indexing

### WISL-TAGE

* Adds wormhole table (long history correlation)
* Bypasses TAGE on hit

### CGWA-WISL-TAGE

* Adds confidence counter per wormhole entry
* Activates wormhole only if:

```
CC >= threshold
```

---

## 🧪 Example Experiment

```bash
# Build
./build_champsim.sh cgwa_wisl_tage no no no no lru 1

# Run
./run_champsim.sh cgwa_wisl_tage-no-no-no-no-lru-1core 10 50 621.wrf_s-575B.champsimtrace.xz
```

---

## ⚠️ Common Errors

### 1. Script not found

```bash
chmod +x build_champsim.sh run_champsim.sh
```

### 2. Trace not found

Ensure correct path:

```bash
ls traces/
```

### 3. Compilation error (vector not found)

Add:

```cpp
#include <vector>
using namespace std;
```

---

## 📌 Notes

* Use same parameters across predictors for fair comparison
* Prefer large traces (e.g., gcc, wrf) for stable results
* CGWA may need longer simulation for convergence

---

## 📚 References

* TAGE Predictor
* ISL-TAGE
* WISL-TAGE
* ChampSim Simulator

---

## 👨‍💻 Authors

* Aman Singh Negi
* Daisy Mudiar
* Hrishita Das
* Shubham Sharma

---

## ✅ Summary

| Predictor      | Key Idea                  |
| -------------- | ------------------------- |
| ISL-TAGE       | Spatial locality          |
| WISL-TAGE      | Wormhole shortcut         |
| CGWA-WISL-TAGE | Confidence-gated wormhole |
