# Github Actions
### Basic rules
- If changes in python libraries, update requirements.txt : 'pip freeze > requirements.txt'
- Create a branch for each features developped --> naming rule : "dev-[feature]"
    
### Development steps :
- Commit to 'dev-main' branch when feature is ready
- CI Github action is triggered, it runs pytest, builds container image, pushes new image to docker hub and pushes new changes to 'test' branch


# Docker Hub repository
- Docker Hub repo for test images is 'docker.io/arthurvb/movie-rating'
- Images are ranked with version tag (not SHA)

# FLuxCD workflow (Automatic deployment)
- Docker hub repo is defined in ./kubernetes/image-automation/image-repository.yaml
- Policy is defined in /kubernetes/image-automation/image-policy.yaml
- Automation mechanism is defined in /kubernetes/image-automation/image-update-automation.yaml

### Automation:
- updates manifest file with the latest tag image available
- pushes change in manifest to github 'test' branch
- applies files in ./kubernetes