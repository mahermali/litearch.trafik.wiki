# LiteArch Lab
We provide a LAB that's easy to use and experiment with.
The LAB can be coned from the following repository:

[LiteArch.Labs](https://github.com/mahermali/litearch.lab)

With the LAB you will get:
1. **install.sh**: which will provision Nomad and Consul Cluster using Multipass Ubuntu Hypervisor (so make sure you run it on Ubuntu Machine), the script will provision some demo apps and redis server to be used as storage for traffic samples.
2. **links.sh**: after the install script is complete, you can run the following script: ./links.sh to get the following links:
    * **Fabio**:
    * **Nomad UI**:
    * **Consul**: 
    * **Portal**:
    * **API**: 
3. Jobs:
    * **api.nomad**: Nomad job to install LiteArch.Trafik.Api service
    * **collector.nomad**: Nomad job to install a group of two tasks: one of them is the sampler task which will use TcpDump shell script to take samples of the containers traffic and forward it on local port 50777 to another service in the same group called the collector which will push the data to redis.
    * **consolidator.nomad**: is a batch job which will run by default every 3 minutes to consolidate redis collected data ad produce the topology
    * **portal.nomad**: Nomad job to deploy trafik portal and register it with Fabio

# Running the LAB
1. Clone the repository [LiteArch.Labs](https://github.com/mahermali/litearch.lab)
2. Make sure multipass is installed: `mulitpass version`
3. Run the installation script: ./install
4. Wait until the script completes
5. Run: ./links.sh to access the portal, nomad, consul, fabio and api links

# LAB verification
After following the previous steps, running mulitpass list should display something similar to:
![](https://www.dropbox.com/s/k4tkjr6gvxuq380/Screenshot%20from%202021-03-08%2020-52-44.png?dl=0)
