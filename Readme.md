# 🚀 Hybrid Learning-Adaptive Skip Lists

> Combining machine learning predictions with runtime frequency adaptation to build smarter, faster skip lists.

---

## 📌 Overview

Traditional skip lists rely on randomization for level assignment — completely blind to real-world access patterns. This project proposes and benchmarks a **Hybrid Learning-Adaptive Skip List** that:

- Uses an **ML model** to predict access likelihood and assign node levels at construction time
- Continuously **monitors query frequencies** at runtime and promotes/demotes nodes dynamically
- Outperforms standard skip lists under **skewed and shifting workloads**

---

## 🧠 Key Idea

```
Standard Skip List:  random level assignment → ignores hot keys
ML-Guided Skip List: predicted access probability → smarter initial levels
Freq-Adaptive List:  runtime counters → adjusts levels as patterns shift
Hybrid Skip List:    ML init + dynamic restructuring → best of both worlds
```

---

## 📂 Project Structure

```
hybrid-skip-list/
├── src/
│   ├── skip_list_base.py         # Standard probabilistic skip list
│   ├── skip_list_ml.py           # ML-guided skip list
│   ├── skip_list_adaptive.py     # Frequency-adaptive skip list
│   ├── skip_list_hybrid.py       # Hybrid (ML + adaptive)
│   ├── frequency_tracker.py      # Access counter + decay
│   ├── ml_model.py               # Training & prediction module
│   └── restructure.py            # Dynamic promotion/demotion logic
├── workloads/
│   ├── uniform.py                # Uniform query generator
│   ├── zipf.py                   # Zipf/skewed workload
│   └── dynamic.py                # Phase-shifting hot key workload
├── experiments/
│   ├── benchmark.py              # Main experiment runner
│   └── visualize.py              # Plotting & graphs (matplotlib)
├── results/                      # Output graphs and CSVs
├── requirements.txt
└── README.md
```

---

## ⚙️ System Variants

| Variant | Level Assignment | Runtime Adaptation |
|---|---|---|
| **Random Skip List** | Geometric probability | ❌ |
| **ML-Guided Skip List** | ML prediction | ❌ |
| **Freq-Adaptive Skip List** | Random | ✅ |
| **Hybrid Skip List** | ML prediction | ✅ |

---

## 🔧 Implementation Details

### Level Generation (Baseline)

```python
def random_level(p=0.5, max_level=16):
    level = 1
    while random() < p and level < max_level:
        level += 1
    return level
```

### ML Level Assignment

```python
# predicted_freq is the model's output probability
def ml_level(predicted_freq):
    if predicted_freq > 0.30:   return 4
    elif predicted_freq > 0.20: return 3
    elif predicted_freq > 0.10: return 2
    else:                       return 1
```

### Frequency Tracking (with decay)

```python
def update_frequency(key, decay_factor=0.99):
    frequency[key] = frequency[key] * decay_factor + 1
```

### Dynamic Restructuring (every 1000 queries)

```python
def restructure(skip_list, frequency):
    for key in frequency:
        if frequency[key] > PROMOTION_THRESHOLD:
            skip_list.promote(key)
        elif frequency[key] < DEMOTION_THRESHOLD:
            skip_list.demote(key)
```

---

## 🧪 Workloads

### Uniform
```python
queries = random.choices(keys, k=NUM_QUERIES)
```

### Zipf / Skewed
```python
# Few keys dominate — follows Zipf's law
queries = numpy.random.zipf(a=1.5, size=NUM_QUERIES) % len(keys)
```

### Dynamic (Phase-Shifting)
```
Phase 1 hot keys: {10, 20, 30}  →  queries biased toward these
Phase 2 hot keys: {70, 80, 90}  →  workload shifts mid-run
```

---

## 📊 Metrics

- **Average search path length** — node comparisons per query
- **Query latency** — wall-clock time per search
- **Adaptation speed** — how fast the structure recovers after a workload shift
- **Memory overhead** — total pointers stored across levels

---

## 🏗️ Experimental Setup

| Parameter | Values |
|---|---|
| Dataset size | 10⁴, 10⁵, 10⁶ keys |
| Query operations | 10⁵ searches |
| Skip list probability | p = 0.5 |
| Max level | log₂(n) |
| Restructuring interval | every 1000 queries |
| ML models | Linear Regression, Random Forest, MLP |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

`requirements.txt`:
```
numpy
scikit-learn
matplotlib
```

### Run Experiments

```bash
# Run all benchmarks
python experiments/benchmark.py --dataset-size 100000 --workload zipf

# Generate plots
python experiments/visualize.py --results-dir results/
```

### Quick Demo

```python
from src.skip_list_hybrid import HybridSkipList
from src.ml_model import AccessPredictor

model = AccessPredictor()
model.train(historical_data)

sl = HybridSkipList(ml_model=model)
sl.insert(42)
sl.search(42)
```

---

## 👥 Team

| Member | Responsibility |
|---|---|
| Member 1 | Core skip list implementation (`skip_list_base.py`) |
| Member 2 | Dynamic restructuring logic (`restructure.py`, `skip_list_adaptive.py`) |
| Member 3 | ML model + workload generator (`ml_model.py`, `workloads/`) |
| Member 4 | Benchmarking, experiments, and visualization (`experiments/`) |

---

## 📈 Expected Results

The **Hybrid Skip List** is expected to:

- ✅ Reduce average search path length for hot keys
- ✅ Adapt faster to workload phase shifts than frequency-only adaptation
- ✅ Outperform the standard skip list under skewed (Zipf) distributions
- ✅ Match or exceed ML-only performance on dynamic workloads due to runtime correction

---

## 📚 References

- Pugh, W. (1990). *Skip Lists: A Probabilistic Alternative to Balanced Trees*. CACM.
- Kraska, T. et al. (2018). *The Case for Learned Index Structures*. SIGMOD.
- Idreos, S. et al. (2019). *Auto-Admin: Self-Designing Key-Value Stores*. SIGMOD.

---

## 📝 License

MIT License. See `LICENSE` for details.
