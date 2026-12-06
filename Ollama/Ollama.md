# Ollama

## What is it?
This is how we will run LLMs locally on the computer.

## Setup

sudo pacman -Syu ollama

[NOTES]
Might be worth comparing to ollama-vulkan as i am using AMD card.

## Docker config

We need to set it so ollama can be exposed to Docker. We need to do this because the plan is to try different webUI's or front ends for ollama and docker will be the easiest.

sudo systemctl edit ollama.service

Add

[NOTE] - we added the context length for my current GPU and for opencode to use more.

[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_CONTEXT_LENGTH=8192"

Save and run the following commands

sudo systemctl daemon-reload
sudo systemctl restart ollama.service

If everything worked we can then run the below command and see the new environment.

systemctl show ollama.service -p Environment

## Set up a model.

- This is recommended for smaller graphic cards 8-16 GB
size - 7.6GB
ollama run huihui_ai/gemma-4-abliterated:12b

- the best?
size - 17GB
ollama run huihui_ai/Qwen3.8-abliterated:27b
