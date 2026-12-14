---
title: Running a 35B Local LLM on RTX 4070
description: My experience setting up a local AI coding agent with Qwen3.5,
  llama.cpp and Pi, and finding out just how far I could push 32GB of RAM
date: 2026-12-14
category: homelab
tags:
  - homelab
  - local-ai
  - llm
  - qwen
  - llama.cpp
draft: false
---

## Why?

I've been wanting to experiment with local LLMs for a while now, particularly for cybersecurity research, CTFs and general development.

Considering how much I already use AI in my day-to-day workflow, I was curious about how much of that experience I could replicate locally without relying on external API providers or paying for additional subscriptions.

I also wanted to better understand how LLMs actually operate, particularly when it comes to inference, quantisation and hardware requirements.

## Hardware

| Component | Specification   |
| --------- | --------------- |
| CPU       | Intel i7-12700F |
| GPU       | RTX 4070 12GB   |
| RAM       | 32GB DDR4-3200  |
| OS        | Windows         |

## Choosing a Model

Initially, I was planning on running Qwen3.5-9B, as it would've comfortably fit within my available VRAM.

However, after speaking to a friend about my intended use case, he suggested that 9B might be insufficient and recommended looking into something closer to 35B.

Naturally, my next question was how I was supposed to fit a 35B model onto a graphics card with 12GB of VRAM.

This led me down a rabbit hole looking into Mixture of Experts (MoE) models and quantisation.

I eventually settled on Qwen3.5-35B-A3B Q4_K_M.

Despite having approximately 35 billion parameters, the model only activates around 3 billion parameters per token. Combined with quantisation and CPU offloading, this made running the model on my hardware achievable.

The model itself was still around 22GB.

## Architecture

I decided to go with the following stack.

| Component       | Purpose                |
| --------------- | ---------------------- |
| Qwen3.5-35B-A3B | Language model         |
| llama.cpp       | Local inference engine |
| CUDA            | GPU acceleration       |
| Pi              | AI agent harness       |

Pi communicates with llama.cpp through an OpenAI-compatible API hosted locally on `127.0.0.1:8088`.

This also gives me the flexibility to swap between different models without having to reconfigure my entire workflow.

## Getting Everything Running

After two failed attempts at automating the installation through PowerShell, I gave up and manually downloaded the CUDA build of llama.cpp alongside its required runtime DLLs.

Once installed, I verified that llama.cpp could detect my GPU.

```
.\llama-server.exe --list-devices

Available devices:
  CUDA0: NVIDIA GeForce RTX 4070 (12281 MiB, 11106 MiB free)
```

I configured a 16K context window and allowed llama.cpp to automatically distribute the model between my GPU and system memory.

After roughly 29 seconds, the model loaded successfully.

I sent my first message through the built-in web interface and was honestly quite surprised by how responsive it was.

I was getting around 25 tokens per second.

Then I checked my memory usage.

## Running Out of RAM

| Resource      | Without Qwen | With Qwen |
| ------------- | ------------ | --------- |
| RAM usage     | 11.38GB      | 31.29GB   |
| Available RAM | 20.44GB      | 0.53GB    |
| VRAM usage    | ~1.15GB      | 10.92GB   |

I had essentially turned my computer into a dedicated inference server.

Sure, I could close my browser, Discord and everything else running in the background, but that would've defeated the purpose of having an AI assistant alongside my normal workflow.

I spent some time experimenting with different configurations, including:

* KV cache quantisation
* Flash Attention
* Disabling weight repacking
* Memory mapping
* GPU offloading

At one point, llama.cpp suggested disabling memory mapping for better performance. Following its recommendation immediately resulted in a memory allocation failure.

Back to memory mapping it was.

### Results

| Configuration              | Prompt Processing | Generation | Available RAM |
| -------------------------- | ----------------- | ---------- | ------------- |
| Original                   | 60.59 t/s         | 25.65 t/s  | 0.53GB        |
| Q8 Cache + Flash Attention | 29.59 t/s         | 25.30 t/s  | 0.44GB        |
| Q8 Cache + No Repack       | 42.46 t/s         | 27.76 t/s  | 0.80GB        |

These were individual tests rather than controlled benchmarks, but it became fairly obvious that system memory was going to be my biggest limitation.

## Integrating Pi

Having a locally hosted chatbot was cool, but I wanted something that could actually interact with my development environment.

I installed Pi, configured it to communicate with my local inference server and created a dedicated working directory.

My first test was asking it to list the contents of an empty directory.

Once I confirmed that tool calling was working, I gave it another task.

> Create a Python file called hello.py that prints "Local AI is working". Run it, verify the output and report the result.

Pi created the file, executed it and returned the following output.

```
$ python hello.py
Local AI is working
```

Probably the most effort I've ever put into getting Python to print a single line.

I now had a locally hosted AI agent capable of reading files, writing code and executing commands without requiring an external inference API.

## Making It Practical

I didn't particularly want to manually start the inference server and configure Pi every time I wanted to use it, so I put together a one-click Windows launcher.

The launcher handles:

* Starting llama.cpp
* Checking server availability
* Loading my preferred model
* Launching Pi in my workspace
* Automatically unloading the model after 10 minutes of inactivity

The last feature was particularly important considering how much memory the model consumed.

Thankfully, llama.cpp already supports this through a single argument.

```
--sleep-idle-seconds 600
```

This allows the model to be unloaded from memory when idle and automatically reloaded when another request is received.

## Final Thoughts

I'm honestly quite impressed with what an RTX 4070 and 32GB of RAM can achieve.

Before starting this project, I would've assumed that running a 35B model locally required significantly more expensive hardware.

While the current setup works, there's still plenty of room for improvement. I'm particularly interested in experimenting with different quantisation levels, comparing models against my previous cybersecurity labs and improving the isolation of the agent's execution environment.

I also want to revisit the original 9B model and see whether the additional memory consumption of running 35B is actually justified for my use case.

Hopefully, before I convince myself that I need another 32GB of RAM.
