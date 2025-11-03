Welcome to the kubernetes-project wiki!

### Initial Dev Setup:
- Create venv: python -m venv venv
- Activate venv: venv\Scripts\activate
- Install dependencies: pip install -r requirements.txt


### Requirements Setup:
- Update pip : python.exe -m pip install --upgrade pip
- install requirements: pip install requirements.txt

## Setup FluxCD
1. FluxCD client is installed (with 'choco install fluxcd' for windows)
2. 'flux install --namespace=[NAMESPACE-NAME]'
2. apply : 'flux bootstrap github --owner=Dori-Tos --repository=kubernetes-project --branch=test --path=kubernetes'
3. Set PAT when requested (from Dori-Tos : owner of the repo)
4. check for running pods in the fluxcd namespace : 'kubectl get pods -n flux-system'
5. Apply the kubernetes directory with 'kubectl apply -k ./kubernetes
     * It will apply the automation-image folder which manage the flux workflow (policy, repository, image update)
     * It will deploy the manifest with the main app (it also clears server side cache (varnish))

Result => Each time a new image tag is available on docker.io/arthurvb/movie-rating, fluxCD update the manifest file on github too with the new image tag and apply the manifest. This assures 0 downtime, 100% updated app, github repo updated with running version and enables us to 'git revert' to go back to previous image version.

### First Launch:
- Requirement : FluxCD must be setup
- Add DNS path to local file: Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value "127.0.0.1 movierating.local"
- In root directory apply complete cluster configuration
```bash
kubectl apply -k ./kubernetes
```


## Test deployment
- When a new commit is pushed to 'dev-main' branch, the Flask api is tested via Github actions
- The tests are run with Pytest in a container created with the same environment as the one deployed on the server
- Once the tests are passed, the image is pushed to docker-hub repository 'arthurvb/movie-rating'
- FluxCD is setup in the kubernetes cluster to check for the latest image on docker-hub and deploy it without downtime

## Production deployment
- Only on pull request from 'test' -> 'production'
- CD github workflow pushes image to dockerhub 'arthurvb/prod-movie-rating'
- FluxCD gets latest docker image and deploys manifest without downtime 


## MongoDB Operator
We used an open-source operator for MongoDB that allows the use of replicas sets on a database.<br/>
It is quite heavy in setup & settings but it works fine with our goals, sadly it does not allow an easy sharding setup, this is done through another operator that is under license.<br/>
To setup, see our guide: [database installation](https://github.com/Dori-Tos/kubernetes-project/wiki/DataBase-Installation) or their own documentation: [MongoDB-kubernetes-operator](https://github.com/mongodb/mongodb-kubernetes-operator/tree/master)