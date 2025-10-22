## Install MongoDB Kubernetes Community Operator
1. The first step is to clone the operator wWe recommend to be in the mongodb directory):
```bash
git clone https://github.com/mongodb/mongodb-kubernetes-operator.git
```
2. You'll then need to apply their custom crd operator:
```bash
kubectl apply -f .\mongodb-kubernetes-operator\config/crd/bases/mongodbcommunity.mongodb.com_mongodbcommunity.yaml
```
3. Then apply their config files (secrets & other setups):
```bash
kubectl apply -n <YOUR-NAMESPACE> -k .\mongodb-kubernetes-operator\config/rbac/
```
Change the <YOUR-NAMESPACE> to the one you want to use. <br/> <br/>
4. Replace the password <your-password-here> to fit yours, it is located in the file config/samples/mongodb.com_v1_mongodbcommunity_cr.yaml
5. You can then create the manager:
```bash
kubectl create -n <YOUR-NAMESPACE> -f .\mongodb-kubernetes-operator\config/manager/manager.yaml
```
6. And finally apply the operator itself, it will create the replica sets:
```bash
kubectl apply -n <YOUR-NAMESPACE> -f .\kubernetes\mongodb\mongodb-kubernetes-operator\config/samples/mongodb.com_v1_mongodbcommunity_cr.yaml
```
7. In our case we used a second set of credentials:
```bash
kubectl apply -f .\kubernetes\mongodb\mongodb-auth-setup.yaml
```
The namespace is hardcoded inside so you'll need to modify these files.  <br/> <br/>
8. The app will automatically connect to the db and display its content