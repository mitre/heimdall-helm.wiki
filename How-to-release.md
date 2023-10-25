1. Update the `CHANGELOG` with any relevant changes
2. Bump `version` in `heimdall2/Chart.yaml` to the new version for the helm chart
3. Bump `appVersion` in `heimdall2/Chart.yaml` to the new tag for the latest version of Heimdall
4. Bump `heimdall.image.tag` in `heimdall2/values.yaml` to the tag for the latest version of Heimdall
5. Cut a tag (example: `git tag -am "Heimdall 2.8.7 Chart 3.0.0" heimdall-3.0.0`)
6. Go into the `Actions` tab and manually trigger the `Release Charts` workflow which should put out a new Github release and update the `gh-pages` branch