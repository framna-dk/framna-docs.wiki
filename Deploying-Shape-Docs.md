You may deploy Shape Docs in any way you see fit for your infrastructure. At a high level, there are the following two recommended ways of deploying Shape Docs.

### Deploy in a Docker container

Shape Docs can be deployed in a Docker container after it is built and pushed to a registry as shown below.

```bash
docker build -t example/shape-docs:latest .
docker push example/shape-docs:latest
```

This builds the Docker image defined by the [Dockerfile](https://github.com/shapehq/shape-docs/blob/develop/Dockerfile) residing in the repository and pushes it to a registry.

At [Shape](https://shape.dk), we push the Docker image to [Elastic Container Registry](https://aws.amazon.com/ecr/) on AWS and deploy the image using [Elastic Container Service](https://aws.amazon.com/ecs/).

### Deploy as a regular Node app

For anyone unfamiliar with Docker, the most straightforward way to deploy Shape Docs is likely by deploying it like a regular Node app. This is similar to running Shape Docs locally as detailed in the [[Running Shape Docs Locally|Running Shape Docs Locally]] article.

After all [[the environment variables|Setting-Environment-Variables]] have been configured, [[the prerequisites have been installed|Running Shape Docs Locally#install-prerequisites]], and [[the Node modules have been installed using npm|Running Shape Docs Locally#install-npm-dependencies]], Shape Docs can be built using the following command:

```bash
npm run build
```

The built application can then be started by executing this command:

```bash
npm run start
```

The application can also be run in [standalone mode](https://nextjs.org/docs/pages/api-reference/next-config-js/output#automatically-copying-traced-files) by running the `node` CLI directly:

```bash
node .next/standalone/server.js
```