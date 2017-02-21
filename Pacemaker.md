#Installation
Install pacemaker on every host.

    yum install -y pacemaker pcs resource-agents

Create an "hacluster" user for each host.

    echo [PASSWORD] | passwd --stdin hacluster

The rest of these commands can be executed from one node. First, authenticate against all of the nodes.

    pcs cluster auth node1 node2 -u hacluster -p CHANGEME --force

Next we set up the cluster.

    pcs cluster setup --force --name pacemaker1 node1 node2

Lastly, we start the cluster.

    pcs cluster start --all

#Configuration
