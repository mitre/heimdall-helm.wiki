
# Installing and Managing Helm Charts

Make sure you have Helm 3 installed as a command-line utility tool on your machine. You can reference the [Helm Installation Docs](https://helm.sh/docs/intro/install/) for installation instructions.

This guide explains how to install a Helm chart directly from a local directory or a `.tgz` file, as well as how to make updates and validate changes. Follow the steps below based on your use case.

---

## Installing a Helm Chart Directly from a Local Directory

You can install a Helm chart directly from a local directory without packaging it into a `.tgz` file. This is useful for development and testing purposes.

### Steps:

1. **Pull the Remote Branch (if needed):**

   ```bash
   git pull origin <branch-name>
   ```

   Replace `<branch-name>` with the name of the branch you want to pull.

2. **Switch to the Desired Helm Chart Branch:**

   ```bash
   git checkout <branch-name>
   ```

   Replace `<branch-name>` with the name of the branch containing the Helm chart.

3. **Install the Helm Chart:**

   ```bash
   helm install heimdall ./heimdall2 --namespace heimdall --create-namespace -f heimdall2/values.yaml
   ```

   - `heimdall`: The name of the release.
   - `./heimdall2`: Path to the local Helm chart directory.
   - `--namespace heimdall`: Specifies the namespace for the release.
   - `-f heimdall2/values.yaml`: Specifies the values file for configuration.

---

## Making Edits to the Helm Chart

If you need to make changes to the Helm chart in the local directory, you can continuously reflect those changes using the following commands:

1. **Check the Syntax of the Helm Chart:**

   ```bash
   helm lint ./heimdall2
   ```

   This validates the chart structure and checks for syntax errors.

2. **Apply Updates to the Helm Chart:**

   ```bash
   helm upgrade heimdall ./heimdall2 --namespace heimdall -f heimdall2/values.yaml
   ```

   - `helm upgrade`: Updates the existing release with the latest changes.
   - `heimdall`: The name of the release.
   - `./heimdall2`: Path to the updated chart directory.
   - `-f heimdall2/values.yaml`: Specifies the values file for configuration.

---

## Installing a Helm Chart Using a `.tgz` File

Packaging a Helm chart into a `.tgz` file is useful for portability and sharing the chart across environments. Once packaged, the `.tgz` file can be installed into a Kubernetes cluster.

### Steps to Package and Install a Helm Chart:

1. **Pull the Remote Branch (if needed):**

   ```bash
   git pull origin <branch-name>
   ```

2. **Switch to the Desired Helm Chart Branch:**

   ```bash
   git checkout <branch-name>
   ```

3. **Navigate to the Helm Chart Directory:**

   ```bash
   cd heimdall2-helm
   ```

4. **Package the Helm Chart:**

   ```bash
   helm package ./heimdall2
   ```

   This creates a `.tgz` file (e.g., `heimdall-3.1.10.tgz`) in the current directory.

   > **Note:** These files should not be committed to the main branch because there is a workflow to handle creating this package for the main branch. If creating a pull request (PR) for this branch, ensure you remove the `.tgz` package and `index.yaml` files prior to merging into main.

5. **Install the Helm Chart:**

   ```bash
   helm install heimdall ./heimdall-<verion-number> --namespace heimdall --create-namespace -f heimdall2/values.yaml
   ```

   - `heimdall`: The name of the release.
   - `./heimdall-3.1.10.tgz`: Path to the packaged `.tgz` file.
   - `--namespace heimdall`: Specifies the namespace for the release.
   - `-f heimdall2/values.yaml`: Specifies the values file for configuration.

6. **Check Pod Deployments:**
   
   ```bash
   kubectl get pods -n heimdall
   ```
---

## Making Edits to a Packaged Helm Chart

If you need to make edits to a Helm chart that has already been packaged into a `.tgz` file, follow these steps:

1. **Uninstall the Existing Helm Release (If applicable):**

   ```bash
   helm uninstall heimdall --namespace heimdall
   ```

2. **Extract the Packaged Chart:**

   ```bash
   tar -xvzf <version-edits>.tgz
   ```

   Replace `<version-edits>.tgz` with the name of the `.tgz` file you want to edit (e.g., `heimdall-3.1.10.tgz`).

3. **Make Edits to the Chart Files:**

   - Navigate to the extracted chart directory.
   - Update files such as `values.yaml`, `templates/`, or `Chart.yaml`.

4. **Reinstall the Chart:**

   ```bash
   helm install heimdall ./heimdall2 --namespace heimdall --create-namespace -f heimdall2/values.yaml
   ```

---

## Additional Commands for Validation and Debugging

- **Preview Rendered Manifests:**

   ```bash
   helm template heimdall ./heimdall2 -f heimdall2/values.yaml
   ```

   This renders the Kubernetes manifests locally without installing the chart.

- **Simulate Installation:**

   ```bash
   helm install heimdall ./heimdall2 --namespace heimdall --create-namespace -f heimdall2/values.yaml --dry-run
   ```

   This simulates the installation and outputs the rendered manifests for debugging.