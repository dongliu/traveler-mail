# traveler-mail
Mailpit docker container for traveler development

## The base docker images

See https://hub.docker.com/r/axllent/mailpit

## Usage

Clone this repo to your local environment. Make sure you have the `traveler-dev` network in the docker.
```
docker network list
```

If not, run the following in your console to create the network.

```
docker network create -d bridge --subnet 172.18.1.0/24 traveler-dev
```

run `docker compose up` to start the containers. The images will be downloaded and initialize for the first time run.

### verification

You can check the state of the mailpit service via its web UI at
<https://localhost:8025> .

```
curl smtp://localhost:1025 --mail-from "traveler@example.com" --mail-rcpt "dong@example.com" -T ./verification-email.txt
```

We should see the new email on <https://localhost:8025> after run the above command in local consol.
