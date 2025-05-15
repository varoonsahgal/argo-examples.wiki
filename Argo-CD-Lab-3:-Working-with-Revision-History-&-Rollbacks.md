

## 🧱 Argo CD Exercise: Working with Revision History & Rollbacks

### 🎯 Objective

Learn how Argo CD tracks deployment history and how to **rollback to a previous state** using GitOps principles — without manually editing YAML or using `kubectl`.

---

### 🧰 Prerequisites

* You have a working Argo CD setup.
* You’ve already deployed an app (e.g., `helm-webapp-dev`) using your GitHub fork.
* You can edit and push changes to that Git repo.
* Argo CD Sync Policy is set to **Auto-Sync** (to immediately apply changes from Git).

---

### 📂 App Overview

You’ll be modifying the following file in your GitHub repo:

```yaml
helm-webapp/values-dev.yaml
```

This file controls things like:

* `replicaCount`
* `labels`
* `customHeader` output

---

### 🔧 Part 1: Make Multiple Git Changes

#### ✅ Step 1: Confirm Current State

In the Argo CD UI, open your app and confirm:

* **Sync Status** is `Synced`
* **Health** is `Healthy`

#### 🔁 Step 2: Make Change #1

* Modify `values-dev.yaml`:

  ```yaml
  replicaCount: 2
  ```

* Commit and push:

  ```
  git commit -am "Set replicas to 2"
  git push
  ```

* Wait for Argo CD to auto-sync.

#### ✨ Step 3: Make Change #2

* Add a label to identify the deployment:

  ```yaml
  extraLabels:
    version: "v1"
  ```
* Commit and push:

  ```
  git commit -am "Add version label v1"
  git push
  ```

#### 🎨 Step 4: Make Change #3 (optional)

* Change the `customHeader` output:

  ```yaml
  customHeader: "Welcome to Dev!"
  ```
* Commit and push:

  ```
  git commit -am "Update custom header message"
  git push
  ```

At this point, Argo CD will have applied **3 revisions**. Your app should show the latest state.

---

### 🕹️ Part 2: Use Argo CD History to Roll Back

1. Open the app in the Argo CD UI.
2. Click **"History and Rollback"** on the top right.
3. You’ll see a list of previous revisions (each Git commit is a revision).
4. Click the **3-dot menu** (⋮) next to the second revision (e.g., the one where `replicaCount` was 2).
5. Click **"Rollback"** → Confirm the action.

⏱️ Wait a few seconds while Argo CD reverts the app to the selected revision.

---

### 🔍 Part 3: Verify the Rollback

* Your deployment should now be back to **2 replicas**, with no version label or custom header (depending on what revision you rolled back to).
* You can confirm this visually in Argo CD or via:

```bash
kubectl get deployment myhelmapp -o yaml -n dev
```

Look for:

* `replicas: 2`
* No `extraLabels`
* Previous `customHeader` value (or default)

---

### 📘 Reflection Questions

1. How does rollback in Argo CD compare to editing YAML manually?
2. Why is it useful to have Git as the single source of truth for all config?
3. Would you allow rollback in production automatically, or with approval?

---

### 💡 Bonus Challenge

* Re-enable Auto-Sync after rollback.
* Push a new Git change (e.g., `replicaCount: 3`).
* Observe how Argo CD immediately reconciles the cluster to the new state.



