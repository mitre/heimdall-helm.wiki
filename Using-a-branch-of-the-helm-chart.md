There may be a situation where you want to install a branch of the heimdall helm chart for testing or a different local configuration or so on. Below is one way it could be done.
1. Get the latest local updates to the repo using: `git pull`
2. Make sure you have helm 3 installed as a command line utility tool on your machine. Reference the [Helm Installation Docs](https://helm.sh/docs/intro/install/)
3. Change to the heimdall2 folder inside the repository using: `cd heimdall2`
4. Create a helm package using: `helm package .`
5. Create an index.yaml file using: `helm repo index .`
6. Add, commit, and push these new files to your branch. _Note: These files should not be committed to main because there is a workflow to handle creating this package for the main branch. If creating a PR for this branch, remove the package and index files prior to merging to main._


7. Use the regular steps from the README with a modified path:
```
helm repo add heimdall2-helm https://raw.githubusercontent.com/mitre/heimdall2-helm/<branch-name>/heimdall2/
helm repo update
helm search repo heimdall2
wget https://raw.githubusercontent.com/mitre/heimdall2-helm/<your-branch>/values.yaml
vi values.yaml # configure values.yaml for your organization
helm install heimdall heimdall2-helm/heimdall --namespace heimdall --create-namespace -f values.yaml
watch -n 15 kubectl get pods -n heimdall2
```