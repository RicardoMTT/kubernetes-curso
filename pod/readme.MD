Este proyecto se esta creando un pod a traves de un manifest (archivo .yml)

# Comando apply
Este comando es un comando que comprueba que es lo que tenemos ( si no tenemos algun pod , lo creo, y si lo tengo lo modifico)

kubectl apply -f nginx.yml

# Ver pods

kubectl get pods

# Ver pods

kubectl get pod/nginx-pod -o yaml

# Borrar pod

kubectl delete pod/nginx-pod