# My Assistant

A voice + chat assistant that runs on an open model through Ollama. No cloud AI services involved.

## 1. Run the brain (on your PC)
1. Install Ollama (https://ollama.com) and run: `ollama pull qwen2.5:7b`
2. Let your phone reach it: set env var `OLLAMA_HOST=0.0.0.0` and restart Ollama.
3. Find your PC's local IP (e.g. 192.168.1.10). Phone and PC must be on the same Wi-Fi.

## 2. Build the APK
1. Push this folder to a GitHub repo.
2. Open the Actions tab, run "Build APK", then download `my-assistant-apk` from the run.
3. Install app-debug.apk on your phone.

## 3. Use it
Open Settings in the app, enter `http://YOUR_PC_IP:11434` and your model name.
Tap the mic to talk once, or turn on Hands-free and say "Nova, what's the time?".

## Test in a browser first
Open www/index.html in Chrome (use a model with tool support, e.g. qwen2.5 or llama3.1).
For browser tests set `OLLAMA_ORIGINS=*` before starting Ollama.
