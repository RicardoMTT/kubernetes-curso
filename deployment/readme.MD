Un contenedor no se puede lanzar solo dentro de k8s, hay que envolverlo dentro de un pod.
pod: Objeto basico que funciona en k8s.
pero un pod no escala, no se recupera ante caidas( si se cae un pod no hay una funcionalidad que automaticamente se levante otro).
zzzzzzzzzzzzzzz
# Deployment
Usado para orquestar el despliegue de los pod, y la recuperacion ante catastrofes. Objeto con el que habitualmente
vamos a desplegar nuestros componentes. Es como la unidad de trabajo mas adecuada para empezar a desplegar mis proyectos
dentro de k8s.

Regla de oro: selector.matchLabels DEBE coincidir con template.metadata.labels, sino el Deployment no podrá gestionar sus propios Pods.

## Replicaset
Se encarga de hacer las replicas, realizan el escalado deacuerdo a lo que el cluster tenga indicado (estado deseado).

## StatefulSet
Gestiona el escalado y garantiza el orden y unicidad de los pods.

## DaemonSet
Componente que asegura que todos los nodos del cluster puedan tener una copia de un pod

## Escalar un deployment
Para que tenga mas replicas
kubectl scale deploy nginx-deploy-name --replicas=5
