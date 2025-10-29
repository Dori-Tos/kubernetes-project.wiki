## Install MongoDB Kubernetes Community Operator

### 1. Clone the MongoDB Kubernetes Operator
Navigate to the mongodb directory and clone the operator repository:
```bash
git clone https://github.com/mongodb/mongodb-kubernetes-operator.git
```

### 2. Apply the Custom Resource Definition (CRD)
Install the MongoDB Community CRD:
```bash
kubectl apply -f .\mongodb-kubernetes-operator\config/crd/bases/mongodbcommunity.mongodb.com_mongodbcommunity.yaml
```

### 3. Apply RBAC Configuration
Apply the role-based access control configuration to your target namespace:
```bash
kubectl apply -n <YOUR-NAMESPACE> -k .\mongodb-kubernetes-operator\config/rbac/
```
Replace `<YOUR-NAMESPACE>` with your desired namespace.

### 4. Configure Authentication
Update the password in the file `config/samples/mongodb.com_v1_mongodbcommunity_cr.yaml`:
- Locate `<your-password-here>` and replace it with your desired password
Additionally you will need to modify the watched namespaces in the file `mongodb-kubernetes-operator/config/manager/manager.yaml`:
- Locate
```bash 
- name: WATCH_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
```
And replace it with 
```bash
- name: WATCH_NAMESPACE
          value: ""
```

### 5. Create the Operator Manager
Deploy the MongoDB operator manager:
```bash
kubectl create -n <YOUR-NAMESPACE> -f .\mongodb-kubernetes-operator\config/manager/manager.yaml
``` 

### 6. Deploy the MongoDB Community Resource
Apply the MongoDB Community resource to create the replica sets:
```bash
kubectl apply -n <YOUR-NAMESPACE> -f .\kubernetes\mongodb\mongodb-kubernetes-operator\config\samples\mongodb.com_v1_mongodbcommunity_cr.yaml
```

### 7. Apply Additional Authentication Setup
Deploy the custom authentication configuration:
```bash
kubectl apply -f .\kubernetes\mongodb\mongodb-auth-setup.yaml
```
Note: The namespace is hardcoded in these files and may need to be modified for your setup.

### 8. Verify Application Connection
The application will automatically connect to the database and display its content.

### 9. Apply Resource Limits Patch
Update the production database resource requirements:
```bash
kubectl patch statefulset production-mongodb -n production --type='strategic' --patch='{"spec":{"template":{"spec":{"containers":[{"name":"mongod","resources":{"limits":{"cpu":"250m","memory":"256Mi"},"requests":{"cpu":"100m","memory":"128Mi"}}},{"name":"mongodb-agent","resources":{"limits":{"cpu":"100m","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}}}]}}}}'
```
Or you can apply the premade patch:
```bash
kubectl apply -f kubernetes\mongodb-production-patch\mongodb-resource-patch.yaml
```

### 10. Import Data into the Database

#### Setup Port Forwarding
First, establish port forwarding to access the database:
```bash
Start-Process powershell -ArgumentList "-NoExit", "-Command", "kubectl port-forward -n production svc/production-mongodb-svc 27017:27017"
```

#### Import Collections
Navigate to the import directory and execute the following commands:
```bash
mongoimport --uri="mongodb://app-user:<db-password>@localhost:27017/app-production?authSource=admin" --collection="actors" --file="actors.json"
mongoimport --uri="mongodb://app-user:<db-password>@localhost:27017/app-production?authSource=admin" --collection="movies" --file="movies.json"
mongoimport --uri="mongodb://app-user:<db-password>@localhost:27017/app-production?authSource=admin" --collection="reviews" --file="reviews.json"
```
Replace `<db-password>` with your actual database password.