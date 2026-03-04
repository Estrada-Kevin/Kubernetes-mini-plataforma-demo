# Proyecto Kubernetes - Mini plataforma web DEMO
Este repositorio contiene un proyecto práctico de Kubernetes que despliega una aplicación web simple utilizando varios recursos fundamentales de Kubernetes.

El objetivo del proyecto es demostrar cómo desplegar y gestionar una aplicación containerizada utilizando configuraciones externas, credenciales seguras, balanceo de tráfico y mecanismos de actualización controlada.

Este proyecto utiliza Nginx como servidor web y muestra cómo integrar diferentes componentes del ecosistema Kubernetes en un entorno funcional.

# Arquitectura del proyecto
La arquitectura implementada es la siguiente:
Usuario -> Ingress -> Service (NodePort) -> Deployment -> Pods (3 réplicas) -> ConfigMap + Secret.

El tráfico entra al cluster a través de un Ingress, que enruta las solicitudes hacia un Service. 
El Service distribuye el tráfico entre múltiples Pods gestionado por un Deployment.

Los Pods utilizan:
- ConfigMap para cargar contenido HTML personalizado.
- Secret para inyectar credenciales como variables de entorno.

# Estructura del repositorio
- configmap.yaml
Define el ConfigMap que contiene el contenido HTML servido por Nginx.

- deployment.yaml
Define el Deployment de la aplicación con múltiples réplicas.

- service.yaml
Define el Service que expone la aplicación dentro del cluster.

- ingress.yaml 
Define la regla de Ingrses que enruta el tráfico hacia el Service.

- secret.yaml
Define el Secret que contiene las credenciales utilizadas por la aplicación.

# Requisitos
Para ejecutar este proyecto se necesita:
- Kubernetes
- Kubectl
- Minikube
- Ingress Controller habilitado

# Despliegue del proyecto
Primero se debe crear el namespace: 

- kubectl create namespace mini-plataforma

Luego se aplican los recursos de Kubernetes:

- kubectl apply -f configmap.yaml
- kubectl apply -f secret.yaml
- kubectl apply -f deployment.yaml
- kubectl apply -f service.yaml
- kubectl apply -f ingress.yaml

Para verificar que los recursos se desplegaron correctamente: 

- kubectl get pods -n mini-plataforma
- kubectl get svc -n mini-plataforma
- kubectl get ingress -n mini-plataforma

# Acceso a la aplicación 
La aplicación se expone a través de un Ingress configurado con el host: 

- web.local

En entornos locales puede ser necesario agregar una entrada en el archivo host del sistema.

Ejemplo:

- 192.168.49.2 web.local (entrada del archivo hosts)

Luego se puede acceder a la aplicación mediante:

192.168.49.2 web.local

En algunos entornos locales como Windows + WSL2 puede ser necesario utilizar port-forward: 

- kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8081:80

Y acceder mediante: 

- curl -H "Host: web.local" http://127.0.0.1:8081

# Pruebas realizadas en el proyecto
Durante el desarrollo de este proyecto se validaron varios comportamientos importantes de Kubernetes:

- Self-Healing -> Al eliminar manualmente un Pod, el deployment crea automáticamente uno nuevo para mantener el número de réplicas.
- Rolling Update -> Se actualizó la imagen del contenedor para verificar que Kubernetes realiza actualizaciones graduales sin downtime.
- Rollback -> Se utilizó el historial del Deployment para revertir una actualización.
- Configuración externa -> El contenido de la aplicación se gestiona mediante ConfigMap.
- Gestión de credenciales -> Las credenciales se almacenan en un Secret y se inyectan como variables de entorno.

# Objetivo del proyecto 
Este proyecto fue creado como práctica para comprender los conceptos fundamentales de Kubernetes y demostrar la integración de varios recursos dentro de un entorno funcional.

La aplicación desplegada es intencionalmente muy simple. El objetivo del proyecto no es la complejidad de la aplicación, sino el uso de Kubernetes como plataforma de orquestación para gestionar su despliegue, configuración y acceso.

Los principales conceptos aplicados incluyen: 
- Despliegue declarativo
- Configuración externa
- Gestión segura de credenciales
- Balanceo de carga
- Actualizaciones controladas
- Recuperación automática de fallos
