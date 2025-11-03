# Github Actions
- Commit on "test" and then merge with "production" via Pull Request for deployment
- Authorized merge from "test" branch only
- Repo Admins must review PR before push
- Backmerge to 'dev-main' and 'test' is automated

# Docker Hub repository
- Docker Hub repo is 'docker.io/arthurvb/prod-movie-rating'
- Images are ranked following versions (not SHA)

# FluxCD automations
- Docker hub repo is defined in ./kubernetes/image-automation-production/image-repository.yaml
- Policy is defined in /kubernetes/image-automation-production/image-policy.yaml
- Automation mechanism is defined in /kubernetes/image-automation-production/image-update-automation.yaml

### Automation mechanism
- updates manifest file with the latest tag image available
- pushes change in manifest to github 'production' branch
- applies files in ./kubernetes

