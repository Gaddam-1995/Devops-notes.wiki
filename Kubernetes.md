1) In Kubernetes only pods & Nodes will have IP addresses, not the containers
2) whereas in docker everything will have Ip addresses
3) Replication controller will create replicas in other nodes as well
4) Replica sets will create replica of the container only in the particular node 

****`Yaml in Kubernetes`****

https://user-images.githubusercontent.com/114181864/236227720-67dc4a44-2679-448f-a328-5feebec9c30a.png

Kubernetes Architecture

https://github.com/Gaddam-1995/Devops-notes/assets/114181864/41cec66e-9242-47e8-b128-88b1f647c806

Deployment:

    Rolling updates: These represent, the updates will occur for every alternate pod.


**Kubernetes service:**

This acts as a mediator between the laptop and the pod in the node the mediator is a service

service types:
                Node Port --- The port range is 30000 - 32767 (The algorithm used in it is "Random SessionAffinity")
                Cluster IP
                Load balancer































































