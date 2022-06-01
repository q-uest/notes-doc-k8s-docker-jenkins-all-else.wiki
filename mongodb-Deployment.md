mongo-secret.yaml
=================

apiVersion: v1
data:
  password: cGFzc3dvcmQxMjM=
  username: YWRtaW51c2Vy
kind: Secret
metadata:
  name: mongo-creds
type: Opaque

===
mongo.yaml (with security enabled)
==================================

apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mongo
  name: mongo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
        labels:
          app: mongo
    spec:
      containers:
      - image: mongo
        name: mongo
        resources:
          limits:
            memory: "500Mi"
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongo-creds
              key: username
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mongo-creds
              key: password


=====
mongo.yaml (with out security)
===============================


apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mongo
  name: mongo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
        labels:
          app: mongo
    spec:
      containers:
      - image: mongo
        name: mongo
        resources:
          limits:
            memory: "500Mi"

=====
mongodb-client.yaml
====================

apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: mongo-client
  name: mongo-client
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-client
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: mongo-client
    spec:
      containers:
      - image: mongo
        name: mongo-client
        resources:
          limits:
            memory: "1000Mi"
        env:
        - name: mongo-client_INITDB_ROOT_USERNAME
          value: 'adminuser'
        - name: mongo-client_INITDB_ROOT_PASSWORD
          value: 'password123'

===

mongodb-svc.yaml
================

apiVersion: v1
kind: Service
metadata:
  labels:
    app: mongo
  name: mongo-nodeport-svc
spec:
  ports:
  - port: 27017
    protocol: TCP
    targetPort: 27017
    nodePort: 31055
  selector:
    app: mongo
  type: NodePort
status:
  loadBalancer: {}


===