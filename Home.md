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