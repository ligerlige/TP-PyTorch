# TP PyTorch

TP_PyTorch_Complet.ipynb contient l’activité pratique et les exercices salaire, Iris, MLP MNIST et CNN MNIST. La vidéo n’a pas pu être consultée. Le notebook du professeur sert de référence.

## Exécution dans VS Code

Ouvrir le dossier avec les extensions Python et Jupyter. Sélectionner le noyau **Python (.venv PyTorch)** ou l’interpréteur **.venv/Scripts/python.exe**, puis choisir **Tout exécuter**. Le premier lancement télécharge MNIST dans le dossier data.

Pour recréer l’environnement Windows avec Python 3.11, exécuter les commandes suivantes dans PowerShell depuis le dossier du TP.

    py -3.11 -m venv .venv
    .venv/Scripts/python.exe -m pip install -r requirements.txt
    .venv/Scripts/python.exe -m ipykernel install --prefix .venv --name tp-pytorch --display-name "Python (.venv PyTorch)"

Pour exécuter le notebook depuis le terminal et enregistrer ses sorties.

    .venv/Scripts/python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 TP_PyTorch_Complet.ipynb

Le code utilise CUDA lorsque le matériel, le pilote et la distribution PyTorch le permettent, ou le CPU. Les fichiers classifier_state_dict.pt, mnist_mlp.pth et mnist_cnn.pth sont générés pendant l’exécution.

La largeur cachée d’Iris (16 neurones) et le taux de Dropout du CNN (0,5) sont laissés libres par l’énoncé.
