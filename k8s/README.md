**# xops-app manifests**



**Namespace: `xops`**



**Apply locally (debug):**

**```bash**

**kubectl create ns xops || true**

**kubectl apply -n xops -f k8s/**

**kubectl -n xops port-forward svc/xops-app 8081:80**

**# open http://localhost:8081**









#### 

