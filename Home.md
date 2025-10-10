Welcome to the kubernetes-project wiki!

### Initial Setup:
- Create venv: python -m venv venv
- Activate venv: venv\Scripts\activate
- Install our only dependency: pip install Flask
- Generate requirements.txt: pip freeze > requirements.txt

### Remote Setup:
- Update pip : python.exe -m pip install --upgrade pip
- install requirements: pip install requirements.txt

### First Launch:
- Apply configurations and create images for app & varnish with "docker build -t app:1.0 ." & "docker build -t varnish-cache:1.0 ./varnish/"

- Create port-forwarding in kubectl: kubectl port-forward svc/app-service 8080:8080
- Add DNS path to local file: Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value "127.0.0.1 movierating.local"

- Launch scripts : ".\script_launch.ps1 -Build" & ".\script-cleanup.ps1 -Force"

## Test deployment
- When a new commit is pushed to 'dev-main' branch, the Flask api is tested via Github actions
- The tests are run with Pytest in a container created with the same environment as the one deployed on the server
- Once the tests are passed, the image is pushed to docker-hub repository 'arthurvb/movie-rating'
- FluxCD is setup in the kubernetes cluster to check for the latest image on docker-hub and deploy it without downtime

## Setup FluxCD
1. FluxCD client is installed (with 'choco install fluxcd' for windows)
2. apply : 'flux bootstrap github --owner=Dori-Tos --repository=kubernetes-project --branch=dev-main --path=kubernetes'
3. Set PAT when requested (from Dori-Tos : owner of the repo)
4. check for running pods in the fluxcd namespace : 'kubectl get pods -n flux-system'
5. Apply the kubernetes directory with 'kubectl apply -k ./kubernetes
     * It will apply the automation-image folder which manage the flux workflow (policy, repository, image update)
     * It will deploy the manifest with the main app (it also clears server side cache (varnish))

Result => Each time a new image tag is available on docker.io/arthurvb/movie-rating, fluxCD update the manifest file on github too with the new image tag and apply the manifest. This assures 0 downtime, 100% updated app, github repo updated with running version and enables us to 'git revert' to go back to previous image version.

## Add MongoDB
1. Apply the MongoDB community operator : kubectl apply -f https://raw.githubusercontent.com/mongodb/mongodb-kubernetes-operator/master/config/crd/bases/mongodbcommunity.mongodb.com_mongodbcommunity.yaml
2. Apply our custom MongoDB structure: kubectl apply -f .\kubernetes\mongodb\
3. Test MongoDB access: kubectl get mongodbcommunity 
4. Apply MongoDB Operator: 
- kubectl apply -f https://raw.githubusercontent.com/mongodb/mongodb-kubernetes-operator/master/config/crd/bases/mongodbcommunity.mongodb.com_mongodbcommunity.yaml
- kubectl apply -f https://raw.githubusercontent.com/mongodb/mongodb-kubernetes-operator/master/config/manager/manager.yaml

## Test MongoDB
1. Direct connection to a pod: 
- Port Forwarding (first shell interface): kubectl port-forward -n test svc/mongodb-service 27017:27017
- Direct connection (second shell interface):  mongosh mongodb://localhost:27017
2. Use the app at the http: movierating.local