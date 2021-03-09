I have a custer how to install Trafik?

# Step1: Verify raw_exec is enabled on clients
Before installing **LA Trafik** in existing cluster make sure the nodes (clients) have the **raw_exec** enabled.
This is a must to run sampler.sh which will take samples of the container traffic.
How to enable it just check the following script in the LiteArch LAB which installs the clients and enable the raw_exec capability, search for raw_exec and you will get the plugin configuration section:

[https://github.com/mahermali/litearch.lab/blob/main/client.sh](https://github.com/mahermali/litearch.lab/blob/main/client.sh)

# Step2: sampler artifact location
LA Trafik depends on a shell script to take samples of network packets, now this file will be run as part of system job with raw_exec as you can see in the collector.nomad file:
[https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/collector.nomad](https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/collector.nomad)

Now if you have corporate proxy or getting access to the github repository from your network is prohibited then you can host the file on internal HTTP server and update the collector.nomad artifact section with the new link.

# Step3: LiteArch Containers location
If you have on premise installation where there is no access to docker hub online registry or because of the new limitation of docker hub daily requests from unique IPs, you might have artifactory installed on local network.
It's then advised to pull all LiteArch images, tag them with your local repositories and push them to artifactory:

```
docker pull maherali/litearch-trafik-collector:latest
docker pull maherali/litearch-trafik-consolidator:latest
docker pull maherali/litearch-trafik-api:latest
docker pull maherali/litearch-trafik-portal:latest

docker tag maherali/litearch-trafik-collector container.internal.artifactory:443/litearch-trafik-collector:latest
docker tag maherali/litearch-trafik-consolidator container.internal.artifactory:443/litearch-trafik-consolidator:latest
docker tag maherali/litearch-trafik-api container.internal.artifactory:443/litearch-trafik-api:latest
docker tag maherali/litearch-trafik-portal container.internal.artifactory:443/litearch-trafik-portal:latest


docker login -u username -p password container.internal.artifactory:443

docker push container.internal.artifactory:443/litearch-trafik-collector:latest
docker push container.internal.artifactory:443/litearch-trafik-consolidator:latest
docker push container.internal.artifactory:443/litearch-trafik-api:latest
docker push container.internal.artifactory:443/litearch-trafik-portal:latest 
```

If you have pushed the latest images to local repositories, the new change needs to be reflected on LA Trafik nomad jobs deployed to your cluster, specifically the following files:

[https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/collector.nomad](https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/collector.nomad)

[https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/consolidator.nomad](https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/consolidator.nomad)

[https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/api.nomad](https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/api.nomad)

[https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/portal.nomad](https://github.com/mahermali/litearch.lab/blob/main/jobs/litearch/trafik/portal.nomad)