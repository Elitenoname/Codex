# Open WebUI

## What is it?
This is a front end that provides chat GPT like web interface for Ollama.

Link - https://openwebui.com/

## Install
We will be using docker for this. The idea is it will be contained inside of here.

Create an ssl this will spit out a number that we will need for the docker command.
openssl rand -hex 32


docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  -e WEBUI_SECRET_KEY="PASTE_YOUR_SECRET_KEY_HERE" \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main


If everything worked then we should be able to browse to http://localhost:3000

## Configureing Open WebUI to use Ollama locally.

If you have Ollama set up correctly we should be able to simply point open webUI to our running ollama instance.


