# Skynet scheduler for Kubernetes

Skynet is a scheduler for Kubernetes, that dynamically adjusts workload resources based on user-defined performance targets and runtime metrics. Skynet optimizes hardware efficiency by collocating more applications on the same nodes, as long as they acheive their targets.

## Acknowledgements

This project has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 825061 (EVOLVE - [website](https://www.evolve-h2020.eu), [CORDIS](https://cordis.europa.eu/project/id/825061)).


# Installation

    # Add to the NFS_Path file a Path to your shared filed system
    # Add to the REGISTRY your docker registry and port

    # If the deployment of Virtual Clusters is needed, then:
    # Add to the KERNEL file the version of the kernel
    # Add to the OFED file the version of the MELLANOX OFED drivers you need to install 
    # Add to the REPO file the URL prefix of the kernel and kernel-headers you need to install (eg. http://mirror.centos.org/centos/7/updates/x86_64/Packages)

# Setup Prometheus

    # Build Prometheus Operator Docker Image
    cd skynet-prometheus/prometheus-operator/ && make container
    # Push Prometheus Operator Docker Image to the Docker registry
    make container-push
    # Deploy the Operator 
    make deploy

    # Build Prometheus Docker Image
    cd skynet-prometheus/prometheus/ && make container
    # Push Prometheus Docker Image to the Docker registry
    make container-push
    # Deploy Prometheus
    make deploy

    # Build the Custom Metric Server Docker Image
    # Deploy Custom Metrics Server
    cd skynet-prometheus/metrics-server
    make deploy

# Setup Skynet

    # Write the skynet init command on the "skynet_init_command.sh" the #skynet init script.

    # Usage of Skynet 
    # Usage of ./skynet:
    #    -Allow_MPI_Colocation string
    #            -Allow_MPI_Colocation 1 (0 disbale MPI JOB Colocation) (default "1")
    #    -Allow_Spreading_of_Tasks string
    #            -Allow_Spreading 1 ("0" Max Loaded Node Selection, "1" Least Loaded Node Selection) (default "1")
    #    -Allow_Task_Colocation string
    #            -Allow_Task_Colocation 1 (0 disable Colocation) (default "1")
    #    -CPU_Node_Capacity string
    #            -CPU_Node_Capacity 24 (CPU threads) (default "24")
    #    -Exclude_Nodelist string
    #            -Exclude_Nodelist <Node-1,Node-2..,Node-n> (eg. node1,node2,nodeN)
    #    -Include_Nodelist string
    #            -Include_Nodelist <Node-1,Node-2..,Node-n> (eg. node1,node2,nodeN)
    #    -Kube_Config_Path string
    #            Path to Kubernetes Configuration file (default "/home/master/.kube/Config")
    #    -Max_Node_Capacity string
    #            -Max_Node_Capacity 1 (100% Node Capacity) (default "1")
    #    -Namespaces string
    #            -Namespaces <namespace-1,namespace-2..,namespace-n> (default "default")
    #    -PID_Scale string
    #            -PID_Scale 5 (PID Scaler larger values accelerate resource scaling while losing accuracy) (default "3")
    #    -Scheduler_Name string
    #            -Scheduler Name (default "Skynet")
    # 
    # Command Example
    # ./skynet -CPU_Node_Capacity 48 -Namespaces georgzerb,default -Include_Nodelist ns56,ns57,ns58,ns59,ns60,ns62,ns63

    # Build Skynet Docker Image 
    cd skynet/ && make container
    # Push Skynet's Docker Image to the Docker Registry
    make container-push
    # Deploy Skynet 
    make deploy

# Demo Memcached Deployment
    # We can run the Memcached under several different Modes
    
    # Setup externalIPs 
    # Open the memcached.yaml file
    # Add to the ycsb-mem service the cluster's Nodes IPs, in order to expose the service

    # Mode 1 (Dynamic Resource Management "enabled"-- Horizontal Pod Autoscaling "enabled")
    # In this mode Skynet adjusts Deployment's resources both verically and horizontally
    # Change deployment annotation "dynamic-resource-management" to "1"
    # Change deployment annotation "HPA" to "1"

    # Mode 2 (Dynamic Resource Management "enabled"-- Horizontal Pod Autoscaling "disabled")
    # In this mode Skynet adjusts Deployment's resources only Vetrically 
    # Change deployment annotation "dynamic-resource-management" to "1"
    # Change deployment annotation "HPA" to "0"

    # Mode 3 (Dynamic Resource Management "disabled"
    # In this mode Skynet allocates Deployment's resources statically
    # Change deployment annotation "dynamic-resource-management" to "0"
    # Change deployment annotation "cpu-bandwidth" to the desired core count in "millicores" per Pod.
    # Change deployment annotation "net-bandwidth" to the desired network bandwidth in "MB/s" per Pod.
    # Change deployment spec "replicas" to the desired Pod replica count

    # Deployment
    # Build Memcached Docker Image 
    cd Demo/memcached-docker-image && make container
    # Push Memcached Docker Image to the Docker Registry
    make container-push
    # Deploy Memcached
    make deploy

    # Load Memcached by using the YCSB Suite
    We expose memcahed through externalIPs on Port 81



# Demo Virtual Cluster Deployment
    # If Infiniband or RoCE adapters are available to the cluster's Nodes
    # we can run Slurm HPC workloads through Skynet by using Virtual Clusters

    # Deployment
    # Build Virtual MPI Node Docker Image 
    cd Demo/Virtual-Cluster-Slurm && make container
    # Push Virtual MPI Node Docker Image to the Docker Registry
    make container-push
    # Label the Cluster's Nodes set able to run the Cluster.
    # For each Node run the command bellow by changing the "NodeName"
    kubectl label node "NodeName" mpi=1
    # Deploy Virtual-Cluster
    make deploy
