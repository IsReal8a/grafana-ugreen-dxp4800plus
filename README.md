# Grafana and Ugreen DXP4800plus

![MAIN IMAGE](media/main-image.png)

## Prologue

I have that device sitting there and besides collecting dust it's just doing some things like storage and such, however, I want to do more and with that it comes the fact that you need to monitor your system performance, but never had the time, until...

I saw this post from Andreas and it gave me the motivation to do something about it.

![TrueNAS Case](media/truenas-case.png)

His project is here:

```shell
https://github.com/Unknowlars/grafana-truenas-case-canvas
```

That motivation took me to this place to use Grafana to monitor Ugreen NAS:

```
https://github.com/zwyin/ugreen-nas-grafana-dash
```

But I needed more! something like Andreas and couldn't find a good guide or project for this, so, I search everywhere, plugged things together and here is the result.

## Monitor Ugreen NAS DXP4800+ with Grafana Cloud (free tier)

### Why Grafana Cloud?
Because I don't want to deal with the maintenance of the Observability platform, I'm just offloading that to Grafana and keeping my NAS leaner, just running what I want and opn to run more things like Automation.

- Go to Grafana Cloud and if you don't have an account create one per Free:
[Grafana Cloud Free](https://grafana.com/auth/sign-up/create-user/?pg=hp&plcmt=hero-btn-1&cta=free)
- Go to `Connections > Add new connection > Hosted Prometheus metrics (or Linux Server)`.
- Copy your Remote Write URL, Username / Instance ID, and generate a Cloud Access Policy Token with metrics:write permissions.

Of course you can replace the Grafana Cloud with the Grafana OSS but you need to make some changes to the project to achieve that, not difficult though.

### Can we start the installation?

- Install Docker in your NAS.
- For Portainer, go to `Project -> Create` and name it `portainer`, load the [docker_compose.yml](config/portainer/docker-compose.yml), click Deploy and verify the container show a green Running status.
![Portainer](media/portainer.png)
- For Grafana Alloy kinda the same process but the difference is that you need to modify the yaml file and specify a directory in your NAS for the config to live, I have one specific for Docker and I have all my yaml files sorted by folder i.e. `folder/docker/grafana/docker_compose.yaml`, go to `Project -> Create` and name it `grafana-alloy`, load the [docker_compose.yml](config/portainer/docker-compose.yml), click Deploy and verify the containers show a green Running status.
![Grafana Alloy](media/grafana-alloy.png)

**Important** to use my `config.alloy` as it has just the necessaary metrics to work with and drop the ones you don't need, leaner and Grafana Cloud friendly, tweak it you need more.

### Testing 1,2,3...

If everything went well, go to your `NASIP:12345/graph` and you should have something like this:

![Grafana Alloy Flow](media/grafana-alloy-flow.gif)

### Import the Dashboard
If no errors at all, just import the [Grafana dashboard JSON](dashboard/UGREEN%20DXP4800%20Plus%20—%20Live%20Hardware%20Twin.json) to your Grafana and you should see something like this:

![Ugreen NAS dashboard](media/ugreen-dxp4800plus-grafana.gif)

Hope this helps to someone else out there!