### Monitoring and Debugging

In the [Google Cloud Console](https://console.cloud.google.com/), you can monitor your deployed application and view logs. This can be helpful if something goes wrong with the deployment. The debugger is not yet available for Python 3.4, but you can follow [these instructions](https://cloud.google.com/debugger/docs/setting-up-python-on-app-engine) to setup with Python 2.7.

[[images/debug.png]]

### Cloud Storage

If you have a lot of binary data (images, etc.), you may want to store it in [Google Cloud Storage](https://cloud.google.com/storage/). [Here's a tutorial](https://cloud.google.com/python/getting-started/using-cloud-storage) for setting that up.

### Docker

If you want to run your application on [Docker containers](https://www.docker.com/), try [Google Container Engine](https://cloud.google.com/container-engine/docs/), which uses [Kubernetes](http://kubernetes.io/). Here's a [Kubernetes Course](https://www.udacity.com/course/scalable-microservices-with-kubernetes--ud615) by Udacity.