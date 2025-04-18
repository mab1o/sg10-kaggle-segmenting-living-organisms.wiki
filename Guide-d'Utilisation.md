# Installation

Instructions pour configurer l’environnement Python :

```bash
python3 -m venv $TMPDIR/venv
source $TMPDIR/venv/bin/activate
python -m pip install .
```

# Lancement

## Entraîner le modèle :

```bash
python -m torchtmpl.main yaml/config.yaml train
```

## Générer le fichier submission.csv :

```bash
python -m torchtmpl.main yaml/config.yaml sub
```

## Soumettre sur Kaggle :

```bash
kaggle competitions submit -c 3md4040-2025-challenge -f submission.csv -m "Message"
```

# Cluster

Configuration des scripts pour SLURM. Exemple de script pour soumettre un job :

```bash
python3 submit-slurm.py {yaml_name}.yaml
```
