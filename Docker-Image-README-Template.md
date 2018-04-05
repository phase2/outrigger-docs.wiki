# Outrigger {Image Name}

> {_A short description of the image, same as the Github Repo description._}

{_Badges should all be in one row without carriage returns. Replace the `{name}` with your docker image name._}

[![GitHub tag](https://img.shields.io/github/tag/phase2/docker-{name}.svg)](https://github.com/phase2/docker-{name}) [![Docker Stars](https://img.shields.io/docker/stars/outrigger/{name}.svg)](https://hub.docker.com/r/outrigger/{name}) [![Docker Pulls](https://img.shields.io/docker/pulls/outrigger/{name}.svg)](https://hub.docker.com/r/outrigger/{name}) [![](https://images.microbadger.com/badges/image/outrigger/{name}:dev.svg)](https://microbadger.com/images/outrigger/{name}:dev "Get your own image badge on microbadger.com")

{_Longer description of what the image provides._}

For more documentation on how Outrigger images are constructed and how to work with them, please [see the documentation](http://docs.outrigger.sh/en/latest/).

## Available Versions

{_Keep this as-is, but replace `{name}` with your Docker image name._}

You can see all images available to pull from Docker Hub via the [Tags page](https://hub.docker.com/r/outrigger/{name}/tags/). Docker tag names that begin with a "change type" word such as task, bug, or feature are available for testing and may be removed at any time.

## Usage Example

{_An example of running the container. Most Outrigger-based projects use docker-compose, so that kind of example is preferred but a docker run is also very helpful._}

```
docker run ...
```

## Features

{_List of packages and tools, H3 section breakouts for more detail_}

## Environment Variables

Outrigger images use Environment Variables and [confd](https://github.com/kelseyhightower/confd)
to "templatize" a number of Docker environment configurations. These templates are
processed on startup with environment variables passed in via the docker run
command-line or via your docker-compose manifest file. Here are the "tunable"
configurations offered by this image.

{_Each environment variable might have 1-2 sentences of description. If it needs longer than that, it should probably have a sub-section within Features to elaborate._}

* **`NODE_VERSION`**: [`4`|`5`|`6`] Defaults to 4.x. Selects the major version of Node to make available to all tools via nvm. The latest minor release as of the image build will be used.
* **`PHP_XDEBUG`**: ["true"|"false"] Specify whether the PHP Xdebug extension should be enabled.

## Customization

{_This section should be considered instead as a new documentation page on docs.outrigger.sh, but if for some reason it's simple enough or not timely to do so, add a short section here with the necessary details._}

## Security Reports

Please email outrigger@phase2technology.com with security concerns.

## Maintainers

[![Phase2 Logo](https://s3.amazonaws.com/phase2.public/logos/phase2-logo.png)](https://www.phase2technology.com)