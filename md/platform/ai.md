# Let AI draft the words

Captions, chapters, a title and more, made from a recording on your own server. Nobody sees a draft until someone approves it.

After a service, Platform can go through the recording and draft what goes with it. The models are openly licensed and run on the church’s own server, so nothing is sent anywhere.

It is off twice over. Whoever runs the server gives it the models, and each church then turns on what it wants.

![A message in the console, open in a sheet over the list. Under What goes with it, Captions, Chapters, and Title and description each have a Go over button. Summary and questions has none yet, and a Draft it button.](/shots/platform/drafts.webp)

## What it can make

| | What you get | It needs |
|---|---|---|
| **Captions** | Captions, and the transcript that search reads | The Whisper model |
| **Chapters** | Where each part begins, and what it is | The language model, and transcripts on |
| **Title and description** | A title, a short line, a description, the passage and the speaker | The same |
| **Summary and questions** | A short summary, and questions for small groups | The same, and approved captions |
| **Captions in other languages** | Up to eight languages | The same, and approved captions |
| **Clips to share** | Up to six moments to download and post yourself | The same, and approved captions |
| **Picture** | Up to four frames of the recording to choose from | The language model, and the part of it that sees |
| **Topic search** | Answers to “what was taught about this?”, with the moment in the message | The embedding model, and approved captions |
| **More like this** | Messages with a like subject or passage | The same |

The last two write nothing. They choose from what the church has approved and published, so there is no draft to go over.

**What the Watch apps show**

Captions in every language, chapters, titles, descriptions and pictures appear in the apps once they are approved. Summaries, [topic search](/watch/api/catalogue/search-topics) and More like this are in the API for an app of your own. The Watch apps for TVs don’t show them yet.

## Give the server the models

This is for whoever runs the server. The programs are in the image already. The models aren’t: you download them once.

**Download what you want**

In `deploy/compose`:

```bash
curl -L -o models/ggml-large-v3-turbo-q5_0.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin
```

| For | File | Size | Licence |
|---|---|---|---|
| Captions | [`ggml-large-v3-turbo-q5_0.bin`](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin) | 574 MB | MIT |
| Everything made from a transcript | [`Qwen3.5-4B-Q4_K_M.gguf`](https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF/resolve/main/Qwen3.5-4B-Q4_K_M.gguf) | 3.03 GB | Apache 2.0 |
| Pictures, beside that one | [`mmproj-Qwen3.5-4B-Q8_0.gguf`](https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF/resolve/main/mmproj-Qwen3.5-4B-Q8_0.gguf) | 367 MB | Apache 2.0 |
| Topic search and More like this | [`Qwen3-Embedding-0.6B-Q8_0.gguf`](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/main/Qwen3-Embedding-0.6B-Q8_0.gguf) | 639 MB | Apache 2.0 |

**Name them in .env**

Name only those you have:

```bash
LUMORA_WHISPER_MODEL=/var/lib/lumora/models/ggml-large-v3-turbo-q5_0.bin
LUMORA_LLM_MODEL=/var/lib/lumora/models/Qwen3.5-4B-Q4_K_M.gguf
LUMORA_LLM_VISION_MODEL=/var/lib/lumora/models/mmproj-Qwen3.5-4B-Q8_0.gguf
LUMORA_EMBEDDING_MODEL=/var/lib/lumora/models/Qwen3-Embedding-0.6B-Q8_0.gguf
```

**Start it again**

```bash
docker compose up -d
```

If a church asks for something whose model isn’t there, the job waits until it is.

The language model takes about 4 GB of memory while it works. The work is done after a service, at a low priority and on half the processors, so a stream or a recording never waits for it. `LUMORA_AI_THREADS` sets another number.

On a server with four processors and no graphics card, an hour of speech takes about an hour to transcribe, and about another for each further language. With Apple silicon it takes minutes.

## Turn it on for a church

The console has no page for this yet. An owner or administrator does it with one call to [Update AI settings](/watch/api/ai/update-ai-settings), and [a token](/platform/get-a-token):

```bash
curl -X PUT https://watch.harborlight.example/api/v1/churches/harbor-light/admin/ai \
  -H "Authorization: Bearer $LUMORA_TOKEN" -H "Content-Type: application/json" \
  -d '{
    "transcripts": { "enabled": true, "language": "en" },
    "chapters": { "enabled": true },
    "details": { "enabled": true },
    "summaries": { "enabled": true },
    "translations": { "enabled": true, "languages": ["es"] },
    "clips": { "enabled": false },
    "posters": { "enabled": true },
    "search": { "enabled": false },
    "related": { "enabled": false }
  }'
```

- **Send all of it.** What you leave out is turned off.
- **Say the language.** If you don’t, the model works it out from the first half minute, and music there can mislead it.
- **It is for recordings from now on.** For an older message, someone asks for a draft in the console.

## Go over a draft

An owner, administrator, media manager or publisher does this in the console.

**Open the message**

Under **Media**, choose it. **What goes with it** lists each thing and how it stands. If there is nothing yet, **Draft them** or **Draft it** asks for it. That button is for an owner, administrator or media manager.

**Go over it**

Choose **Go over**, and correct what is wrong. Captions are beside the recording, so you can listen as you read.

![A draft of captions in the console: each line with its time, to correct in place, and the recording beside them.](/shots/platform/captions.webp)

**Approve it**

**Approve** puts it where viewers see it. **Turn it down** throws it away. For a title and description you tick the parts you want, and choose **Use what is ticked**.

Clips are for staff alone. You download each one, and nothing is posted for you.

## Use a service of your own

A church that pays for OpenAI or Claude, or runs a model server of its own, can give a task to that. It is off by default, and chosen one task at a time.

**Register it**

Whoever runs the server keeps the key where only the server reads it, and says where that is:

```bash
docker compose exec server lumora-admin ai-service add \
  --church harbor-light --id claude --name "Our Claude account" \
  --kind anthropic --key-ref file:/run/secrets/claude
```

For OpenAI, or anything that speaks as it does, it is `--kind openai_compatible`, with `--base-url` for a server of your own.

**Read what is sent**

An owner or administrator [asks for the disclosure](/watch/api/ai/get-ai-disclosure) of a task. It says in words what will go where.

**Give it the task**

[Assign the task](/watch/api/ai/assign-ai-task) with the `agree` that the disclosure gave. [Take it back](/watch/api/ai/unassign-ai-task) whenever you like.

| Task | What is sent to the service |
|---|---|
| Transcripts | The sound of each recording. Claude can’t do this one |
| Chapters | The first words of every half minute of the transcript |
| Title and description | The transcript |
| Summary, clips | The approved transcript |
| Other languages | The approved captions |
| Picture | About a dozen stills from the recording |
| Topic search | The approved transcripts, and what people type to search |

If the service fails, the task fails. The server never turns to a local model instead, or from a local model to a service.

**Read before you approve**

Models mishear names and passages, and get sung words wrong most often. Translations have been read over only in Spanish and French, and topic search tried only in English. No hosted service has been tried with a real account yet.
