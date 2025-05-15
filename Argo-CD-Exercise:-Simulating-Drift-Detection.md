

## 🧪 Argo CD Exercise: Simulating Drift Detection

### 🎯 Objective

Understand how **Argo CD detects configuration drift** between the actual state of a Kubernetes resource and the desired state stored in Git.

---

### 🧰 Prerequisites

* Argo CD is installed and running.
* You have a deployed app in Argo CD (e.g., `helm-webapp-dev`) synced from GitHub.
* You can access the Argo CD UI at `http://localhost:8080`.

---

### 🧑‍💻 Part 1: Confirm the app is in sync

1. Open the Argo CD UI.
2. Click on your app (e.g., `helm-webapp-dev`).
3. Ensure the app status is:

   * **Sync Status:** `Synced`
   * **Health:** `Healthy`

✅ This means the live Kubernetes state matches the Git state.

---

### ⚠️ Part 2: Simulate Drift Using `kubectl`

We will now make a **manual change** in the cluster outside of Git (i.e., a "drift").

#### Option A: Scale the Deployment

```bash
kubectl scale deployment myhelmapp --replicas=7 -n dev
```

> This increases the number of pods from the Git-defined value (e.g., 2 or 5) to **7**, but this change is **not** reflected in Git.

#### Option B: Edit the Deployment

```bash
kubectl edit deployment myhelmapp -n dev
```

* Change a value (e.g., add a label under `spec.template.metadata.labels`)
* Save and exit

---

### 👀 Part 3: Observe Drift in Argo CD

1. Go back to the Argo CD UI.
2. Wait a few seconds or click **"Refresh"** in the top right.
3. You should now see:

   * **Sync Status:** `OutOfSync`
   * A visual diff showing what's changed (e.g., replica count or label)
   * The specific resource with drift will be marked with a warning icon.

🧠 This means Argo CD has detected a difference between the **live state** in the cluster and the **desired state** in Git.

---

### 🔄 Part 4: Restore Desired State (Re-Sync)

To bring the cluster back in sync with Git:

1. Click the **"Sync"** button.
2. Click **"Synchronize"** in the modal.

✅ Argo CD will apply the Git version back to the cluster, overwriting manual changes.

---

### 🧹 Optional Cleanup

If you scaled up the app manually:

```bash
kubectl scale deployment myhelmapp --replicas=2 -n dev
```

Or just let Argo CD do this during resync.

---

### 📘 Reflection Questions

* Why is it dangerous to apply changes directly via `kubectl` in GitOps workflows?
* How does Argo CD help enforce consistency across teams and environments?
* In what environments (dev, staging, prod) would you enable **auto-sync** vs **manual sync**?

---


