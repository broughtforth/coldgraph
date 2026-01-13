# coldgraph 🧊📈

coldgraph is a knowledge-graph–aware recommender focused on cold-start users. It combines pseudo-labeling and co-training to surface high-quality candidates when interaction history is sparse.

---

## ✨ Highlights

- 🧠 **Knowledge-graph signals** for sparse users
- 🧪 **Co-training** with dual student models
- 🧭 **Pseudo-labeling** to unlock weak positives
- 📊 **Built-in evaluation helpers** for top-K metrics
- 🧱 **Clean package layout** with compatibility shims

---

## 🚀 Quickstart

### 1) Install

```bash
python -m venv .venv
. .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2) Open the notebook

```bash
jupyter notebook coldgraph_music_demo.ipynb
```

---

## 🧰 Preprocessing

Build ratings + KG artifacts:

```bash
python preprocess/preprocess.py -d movie
```

Generate path lists and adjacency matrices:

```bash
python preprocess/make_path_list.py
```

---

## ⚙️ Configs & Data

- Dataset configs live in `conf/dataset/`
- Preprocess config in `conf/preprocess.yaml`
- Raw data under `data/`

---

## 🧱 Project Layout

```
.
- coldgraph/
  - model.py
  - utils/
  - preprocess/
- preprocess/            # Wrapper entry points
- utils/                 # Wrapper modules
- conf/
- data/
- docs/
  - changelog.md
- coldgraph_music_demo.ipynb
- requirements.txt
- LICENSE
```

---

## 📝 Changelog

See `docs/changelog.md`.

---

## 📄 License

MIT — see `LICENSE`.
