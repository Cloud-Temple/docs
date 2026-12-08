---
title: Ein NVIDIA-GPU verwenden
---

import nvidiasmi from '@site/docs/managed_kubernetes/tutorials/images/nvidiasmi.png'

# Ein NVIDIA-GPU auf Managed Kubernetes verwenden

Dieses Tutorial zeigt Ihnen, wie Sie einen Pod deployen, der eine GPU-Ressource auf einem Managed-Kubernetes-Cluster mit „Bare Metal"-Knoten verwendet, die mit NVIDIA-GPUs ausgestattet sind.

## Voraussetzungen

- Ein Managed-Kubernetes-Cluster mit mindestens einem Worker-Knoten vom Typ „Bare Metal" mit GPU.

## Beispiel-Pod-Manifest

Hier ist ein Beispiel für ein Pod-Manifest, das den Befehl `nvidia-smi` ausführt, um die Anwesenheit und den Zustand der GPU-Karte zu überprüfen.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nvidia-cuda-check
spec:
  runtimeClassName: nvidia  # Clé pour Talos NVIDIA
  restartPolicy: Never
  containers:
  - name: nvidia-version-check
    image: "nvidia/cuda:13.1.0-devel-ubuntu24.04"
    imagePullPolicy: Always
    command: ["nvidia-smi"]
```

### Erklärung des Manifests

- **`runtimeClassName: nvidia`**: Dies ist der wichtigste Teil. Er weist Kubernetes an, den NVIDIA-Runtime zu verwenden. Das NVIDIA-Toolkit injiziert dann die NVIDIA-Treiber direkt in den Pod, was dem Container den Zugriff auf die GPU ermöglicht.
- **`restartPolicy: Never`**: Da dieser Pod nur ein Prüfungsbefehl ist, soll er nach seiner Ausführung nicht neu gestartet werden.
- **`image: "nvidia/cuda:..."`**: Wir verwenden ein von NVIDIA bereitgestelltes Image, das die erforderlichen Tools zur Interaktion mit der GPU enthält.
- **`command: ["nvidia-smi"]`**: Dies ist der Befehl, der innerhalb des Containers ausgeführt wird. `nvidia-smi` ist ein Kommandozeilentool, das Informationen zu NVIDIA-GPUs bereitstellt.

Weitere Informationen zur Funktionsweise des NVIDIA-Toolkits finden Sie in der [offiziellen Dokumentation auf GitHub](https://github.com/NVIDIA/nvidia-container-toolkit).

## Deployment und Überprüfung

1. **Deployen Sie den Pod** mit dem Befehl `kubectl apply`:

    ```shell
    kubectl apply -f nvidia-smi.yaml
    ```

2. **Prüfen Sie die Logs des Pods**, um die Ausgabe des Befehls `nvidia-smi` anzuzeigen:

    ```shell
    kubectl logs nvidia-cuda-check
    ```

Wenn alles korrekt konfiguriert ist, sollten Sie eine ähnliche Ausgabe sehen, die die Details Ihrer GPU-Karte zeigt:

<img src={nvidiasmi} alt="nvidia-smi command result"/>
