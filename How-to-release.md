1. Have a branch including the changes you want to make
2. Bump `version` in `heimdall2/Chart.yaml` to the new version for the helm chart
3. Update the `CHANGELOG` with any relevant changes
4. Merge branch into `main` (after review), and then go into the `Actions` tab and confirm that the `Release Charts` workflow (which should make a new tag, put out a new Github release, and update the `gh-pages` branch) ran properly