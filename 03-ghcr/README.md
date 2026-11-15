# 03-ghcr: Running the App From a Container Registry

In [02-compose](../02-compose/README.md), Compose builds the *fetcher* image from source. This works for development, but it 
isn't how an app is normally deployed. A server shouldn't need the source code or a build toolchain. It should pull a ready-made, versioned 
image from a registry and run it.

This stage does exactly that. The *fetcher* image is published to the GitHub Container Registry (ghcr.io), and [`compose.ghcr.yaml`](compose.ghcr.yaml) runs the app from the published image, with no build step.

## Run It

```shell title:"Run the app from ghcr.io"
cd 03-ghcr                                  # up.sh and down.sh expect to run from here
docker compose -f compose.ghcr.yaml up -d   # pull the images and start everything (or ./up.sh)
curl localhost                              # get the dad joke
                                            # or open http://localhost in a browser
docker compose -f compose.ghcr.yaml down    # stop and remove containers and network (or ./down.sh)
```

The file isn't named `compose.yaml`, so Compose won't find it on its own, every command needs `-f compose.ghcr.yaml`.
`down` leaves the `dadjoke_html` volume in place. Add `-v` to remove it as well.

## What Changed From 02-compose

Only the `fetcher` service is different:

```yaml
# 02-compose: build from source
fetcher:
  build: ../app
  image: dadjoke-fetcher:1.0.0

# 03-ghcr: pull from the registry
fetcher:
  image: ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0@sha256:d8452a79...
```

* **No `build:` key**: Compose can't build, so it has to pull. This guarantees the published image is running, not a local build that happens to share its name.
* **Full registry name**: `ghcr.io/<user>/<image>:<tag>` tells Docker where to pull from. Without the `ghcr.io/` prefix, Docker assumes Docker Hub.
* **Pinned by digest**: see [Tags vs Digests](#tags-vs-digests) below.

The `web` service is unchanged. It's the stock `nginx` image from Docker Hub, so there's nothing to publish.

## How the Image Got to ghcr.io

The image was built with the 02-compose setup, then retagged with its registry name and pushed:

```shell title:"Publish the fetcher image"
docker login ghcr.io -u jbeattie5768   # password: a GitHub personal access token with write:packages

cd 02-compose
docker compose build fetcher          # builds dadjoke-fetcher:1.0.0
docker tag dadjoke-fetcher:1.0.0 ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0
docker push ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0
```

`docker push` prints the image's digest when it finishes:

```text
1.0.0: digest: sha256:d8452a799a5294c8a58faa8d5e417213633bed8fc33d56c94dc089e384e5031d size: 856
```

The retagging step can be skipped by giving the service its registry name in the compose file and letting Compose push it:

```yaml
fetcher:
  build: ../app
  image: ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0
```

```shell
docker compose build --push fetcher
```

## Tags vs Digests

A tag like `1.0.0` is just a label, and labels can move. Anyone with push access can push a different image under the same tag, and the next pull silently gets the new one.

A digest (`sha256:...`) is a hash of the image's contents. It can't move. If even one byte of the image changed, the digest would be different.

The compose file uses both:

```text
ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0@sha256:d8452a79...
```

When both are present, Docker pulls by the digest and ignores the tag. The tag stays in for humans, to show which version the digest belongs to, and for tools like Renovate and Dependabot, which read the tag to find newer releases and update the digest for you.

A digest guarantees the image is **unchanged**, not that it's **trustworthy**. It proves you got the same bytes you pinned, but not who built them. Proving who built an image is the job of image signing, for example with Sigstore's `cosign`.

To find the digest of an image you've pushed or pulled:

```shell
docker images --digests ghcr.io/jbeattie5768/dadjoke-fetcher
docker buildx imagetools inspect ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0   # without pulling
```

## Package Visibility

New ghcr.io packages are **private**, so pulling them requires `docker login ghcr.io`. This package has been made **public**, so anyone can run this stage without logging in.

GitHub warns heavily before you make a package public, for two reasons:

* **It's effectively permanent.** A public package can't be made private again, and a public package with more than 5,000 downloads of any version can't be deleted without contacting GitHub support.
* **Everything in the image is exposed.** Anyone can pull it and inspect every layer. A secret copied in by accident is readable even if a later layer deletes it, because it still exists in the earlier layer.

Before making it public, check what the image contains:

```shell title:"Inspect the image before publishing"
docker history --no-trunc ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0          # what each layer did
docker run --rm --entrypoint ls ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0 -la /   # what ended up in /
```

This image is low-risk: an Alpine base, `bash` and `curl`, and one shell script. The [`Dockerfile`](../app/Dockerfile) copies only `update-joke.sh` rather than the whole directory, and [`.dockerignore`](../app/.dockerignore) keeps everything else out of the build context.

To show the package on the repository's page, link it to the repo: open the package on GitHub, go to **Package settings**, and connect the repository.

## Running the Fetcher on Its Own

The fetcher writes to `/html/index.html`, and `/html` only exists because Compose mounts the volume there. If you run the image by itself without a mount, the write fails:

```text
/update-joke.sh: line 14: /html/index.html: No such file or directory
```

The image isn't broken: it's missing its volume. Mount a local directory to test it on its own:

```shell
mkdir -p out
docker run --rm -v "$PWD/out:/html" ghcr.io/jbeattie5768/dadjoke-fetcher:1.0.0
cat out/index.html     # from another terminal
```

This only runs *fetcher*, so nothing is served on port 80. You need the `web` service for that.

Ctrl+c won't stop the container. The script runs as PID 1, and Linux doesn't apply the default "terminate" action to PID 1 for signals it hasn't set a handler for. Stop it from another terminal with `docker stop`, or add `--init` to the `docker run` command so a small init process runs as PID 1 and forwards the signal.

Compare with [02-compose](../02-compose/README.md), which needs the source code and a build on every machine that runs the app. Here, running the app needs only one YAML file and access to the registry.
