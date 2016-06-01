### Monitoring and Debugging

In the [Google Cloud Console](https://console.cloud.google.com/), you can monitor and debug your deployed application:

[[images/debug.png]]

You can follow [these instructions](https://cloud.google.com/debugger/docs/setting-up-python-on-app-engine#build_push_and_deploy_your_application) to setup Stackdriver Debugger.

### Cloud Storage

If you have a lot of binary data (images, etc.), you may want to store it in [Google Cloud Storage](https://cloud.google.com/storage/). [Here's a tutorial](https://cloud.google.com/python/getting-started/using-cloud-storage) for setting that up.

### Docker

If you want to try running your application on [Docker containers](https://www.docker.com/), try [Google Container Engine](https://cloud.google.com/container-engine/docs/), which uses [Kubernetes](http://kubernetes.io/).