# Example Voting App

## Vote image smoke test

The workflow `.github/workflows/vote-smoke.yml` builds `./vote/Dockerfile` without `--target`, so the image is the `final` stage. The job passes only when `GET /` on the published host port `8080` returns HTTP 200.

Restart the check with a new commit on `assessment-ci`, or with Re-run job in Actions. Locally, from the repository root, the same commands as the workflow:

```shell
docker build -f ./vote/Dockerfile -t vote-smoke:ci ./vote
docker run -d --name vote-smoke -p 8080:80 vote-smoke:ci
ok=0
for attempt in $(seq 1 30); do
  code="$(curl --silent --output /dev/null --write-out '%{http_code}' --max-time 2 http://127.0.0.1:8080/ || true)"
  echo "attempt ${attempt}/30: HTTP ${code}"
  if [ "$code" = "200" ]; then
    ok=1
    break
  fi
  sleep 1
done
docker logs vote-smoke
docker rm -f vote-smoke
test "$ok" = "1"
```

The check does not show that a vote is written to Redis, or that result, worker, and Postgres are up. It catches an image that builds but does not listen on the published port or does not return HTTP 200.

A red check exits non-zero. A request to a host port that was not published finishes without HTTP 200. `docker logs vote-smoke` still shows gunicorn listening on container port 80, and `docker rm -f vote-smoke` removes the container. That failing request is a local rehearsal only. The workflow keeps host port 8080 and a 30 second wait.

Runner: `ubuntu-24.04`. Docker Engine on that runner: `28.0.4` (`linux/amd64`), from the green run of `f017c9f71127b37b2058d33c3650c94f917c5cbc`: https://github.com/f1b0nacc1-afk/example-voting-app/actions/runs/48665698760. That run checked out `8f07b385f10871ae34541cde71a0e888f0b1d47b`. Checkout action: `actions/checkout@v4` (`11d5960a326750d5838078e36cf38b85af677262`). The final commit on `assessment-ci` is the child of `f017c9f71127b37b2058d33c3650c94f917c5cbc` that records these versions.

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.
