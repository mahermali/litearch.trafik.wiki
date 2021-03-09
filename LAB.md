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
![](https://uc456f3debf069119cb0b6c1bf0d.previews.dropboxusercontent.com/p/thumb/ABGeR9RcqcSz_leEn9Qz04CopJ1gCjZgS4STyNZwOnT6VJJI7OVr0VHZSP-qDHoNVsOMTGZ6HMR9ziVMlHxOmWWpdBWjbs4VFoKk6WgKH-_VgVcHwz78kidZnt7qBhj5Lc0UvN8lhur8L57fLxL8BCT6LOPbjRx3W-X8B92QfCM6hPs53b_zbCTcTMhWZ7MReax7wAeQ9bDr6S4bniUPWukxdau_M2OXu4C4OEQjZRLAx9ezpQ4uUYdfLhNQYvvPeSL44wP55A6ejB7hgeC5l096_RykrSoiKRg9PS4gNGiyl2f33kNfp-8MOvs3zR73FRDVmPFBuhfmh3F3J6efIDeflCCXdnko4I6k41kKKRZAgsvDhqkwHUV6eSwJxoSXGWlIrUW-3LscLaXCgIJtPTXo/p.png?fv_content=true&size_mode=5)

Clicking on the protal Link will display the network topology:
![](https://uc7b26d0be5bfbffa4669bdd386d.previews.dropboxusercontent.com/p/thumb/ABFbTmCDK2K6_xil1KIXoGyQ5i-Inw5BqUCe5TLFEvCh2l1yug4NrBb5By0HHhpnXtgmeOd4m6Gqi8-qJgUIpNm0Ff-0Oj6Ekibc-T2sg8xcmV_l3mGraP6t8dR6D1K4pd64-VvRM6Qhc6emnnDmcY3yFxN9QYwFW1e4o6iLunX6vTkWmqTO0_MnE8n7rB0SsvWSER-uiW2Bmwel4B3eiTwKZ4m2a_15Zk-4L6PDEeihkel4wx_c_sbGVk_M1afU-Pe_KGDb84KAOHy8ekgrpV4CcBRaAglcPLMQT-TMo5UX0IYOcXFTbL9YJztpRkAaEv-TRMQOJfsEZZYrN4v5ylu3DV0WnHWlRVPTY2xIBRfYdz_nxI02VaktwcGOrQhQu-90REXAzU-aVaPCafQlq5BS/p.png?size=2048x1536&size_mode=3)