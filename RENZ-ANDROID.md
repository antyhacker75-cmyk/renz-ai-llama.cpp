# RENZ AI for Android

RENZ AI is an Android-focused customization of llama.cpp with native
CLI tool calling for compatible local models.

## Features

| Tool | Description |
|---|---|
| open_website | Open HTTP/HTTPS websites |
| open_android_app | Request an Android app launch |
| device_info | Read basic Android platform information |

Every tool action requires explicit terminal approval.

## Requirements

- Android and Termux
- Git, CMake and Clang
- Compatible GGUF model
- Sufficient storage and memory

## Installation

    git clone https://github.com/antyhacker75-cmyk/renz-ai-llama.cpp.git
    cd renz-ai-llama.cpp

## Build on Termux

Use the existing Unix Makefiles generator:

    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build --target llama-cli -j1

Set the runtime library path:

    export LD_LIBRARY_PATH="$HOME/llama.cpp/build/bin:$PREFIX/lib"

## Start

    ./build/bin/llama-cli -m "/path/to/model.gguf" -c 8192 -t 2 -n 2048

For a custom system prompt:

    ./build/bin/llama-cli -m "/path/to/model.gguf" -c 8192 -t 2 -n 2048 --system-prompt-file "/path/to/system-prompt.txt"

Replace example paths with actual model and prompt file locations.

## Android Launcher

The open_android_app tool uses a separate RENZ Launcher application
through the renzlaunch:// URI scheme.

Install the launcher separately. Private signing keys and passwords
are not included in this repository.

## Safety

- Tool calls require explicit terminal approval.
- Website URLs are restricted to HTTP and HTTPS.
- Android package names are validated.
- Declined actions are not executed.
- Review actions before approving them.

## Upstream

Based on https://github.com/ggml-org/llama.cpp
