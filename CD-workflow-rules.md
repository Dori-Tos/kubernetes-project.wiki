# Github Actions
- if changes in python libraries, update requirements.txt : 'pip freeze > requirements.txt'
- create a branch for each features developped --> naming rule : "dev-[feature]"
    
## Development steps :
- Commit to 'test' branch when feature is ready
- CI Github action is triggered, it runs pytest, builds container image, pushes new image to docker hub and pushes new changes to 'test' branch


# Docker Hub repository

# FLuxCD workflow