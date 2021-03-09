# LiteArch Lab
We provide a LAB that's easy to use and experiment with.
The LAB can be coned from the following repository:

[LiteArch.Labs](https://github.com/mahermali/litearch.lab)

With the LAB you will get:
1. **install.sh**: which will provision Nomad and Consul Cluster using Multipass Ubuntu Hypervisor (so make sure you run it on Ubuntu Machine), the script will provision some demo apps and redis server to be used as storage for traffic samples.
2. **links.sh**: after the install script is complete, you can run the following script: ./links.sh to get the following links:
   * **Consul**: http://10.144.152.123:8500/ui/
   * **Nomad**:  http://10.144.152.123:4646/ui/
   * **Fabio**:  http://10.144.152.123:9998/
   * **Portal**:  http://10.144.152.123/trafik-portal
API URL: http:///trafik-api/topology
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
![](https://ucdddc98426b2d6c69e008dba17a.previews.dropboxusercontent.com/p/thumb/ABH8SB5yADCuGvl06E8Xtng_gbYirHfiLTEx-UWo1y_OwmEUUizeAXcV15AV4qjIPf-w5ku-r0MBtWdeR5hkiNDfSymSfHJabv5llpiGkcLMiV2QrWrm-1Ot3YlJq4KG1LmcX6OIZTDjCWjz3E0IWQRpKXpym-H-PjwSxFUUpUqiDOCWh6hD9sihajQ0pk0yeLs3r1vG6skQn21WeIpIQ2Go_U2aP9Xw-7VjW3Ebx7HnJFCxCbylJT9s84uP6aI3ht3IrEipXv2fHbN64xVB98YNcU371gjkdXwc8Ia5UOEyejKRfQnMsHqKcQZt0zcxMRj3q0wB2Cm9JvhQq5a38zSvKTZ1nZeWoriolFro78G6JHIwt14aZvQZF-JVG8J3dO5_cCbwVPlPcrQ5qHLpqUiR/p.png?fv_content=true&size_mode=5)

Run the `./links.sh` to see similar links to the following:

![](https://previews.dropbox.com/p/thumb/ABGG2II4UkTEpv6o-DFd7c_4IR6NpPiKV8ABxTWl695uiSxLaHVQlUysPG5Uvi15DwsIsR_Z7a9zFHruIkx_Sc0RPQfutxV_8WFYEM75k9Ai57qQEfVVEqWV5x91Qr8z2WBjVN5EGNr8a8a9bIFqrvs64nY2dHpaXOKmFf9eKMSl9IF0URW2VS5fwfGZjkNLClEV0hc4zKHlOWkaBis8AwVc7xonwRBRD6q-dCI8rrG98ejxoCdRSQlzwa9lwMGftQ4OHjImy3MD9Q5wTjeESolDXCfSSLvkRwxsS5p8smP__s7bBzoVpzxSVjubdgNuDPQ_uEXKud-Lg5VRf4xUU9vhzxHLky8xvp5fkrIRcamtJA/p.png?fv_content=true&size_mode=5)