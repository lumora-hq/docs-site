# Use AI help

Present can lay out lyrics, make slides from sermon notes, suggest songs, read paper and listen to the service, all on your own Mac.

AI help is off until you turn it on, and Present works the same without it. It uses open models that run on the Mac, so it costs nothing. It suggests; you decide what goes into the library, the plan or onto a screen.

## Turn it on

**Switch it on**

Open **Settings › Assistant** and turn on the switch at the top.

**Download the models you want**

Press **Download…** beside each. Present asks first, and says where the file comes from. It checks the file before using it.

**Try it before Sunday**

The first use may have to get ready for a moment, and Present won’t do that while something is live. Use each part once beforehand.

![Settings, at Assistant: AI assistance is on. Below are the models for writing, search and listening, each with its size, its licence and whether it fits this Mac.](/shots/present/assistant.webp)

| Model | For | Download | Memory in use |
|---|---|---|---|
| **Writing**: Qwen3.5 4B | Lyrics, sermon slides, song suggestions, translated captions | 3.03 GB | 3.4 GB |
| **Search**: Qwen3 Embedding 0.6B | Finding songs and slides by what they are about | 639 MB | 900 MB |
| **Listening**: Whisper large-v3 turbo | Passages, following songs, captions | 574 MB | 1.1 GB |

The first two have the Apache 2.0 licence, and Whisper the MIT licence. They come from Hugging Face. After the download they need no internet. A button for a job appears only when AI is on and its model is there.

An Intel Mac can run them, but much more slowly.

## Lay out pasted lyrics

In a song’s editor, paste the words and press **Lay out…**. Present finds the verses and choruses and breaks the lines for slides. You choose how many **Lines on a slide**. The words stay exactly as you pasted them. Check the names of the parts, then press **Use this layout**.

## Make slides from sermon notes

In **Library › Presentations**, press **From sermon notes…** and paste the notes. Present picks out points, sayings and Bible passages. The words on a slide are the preacher’s own, and the verses come from your installed Bible.

A speaker can also [send the words from Lumora Teach](/teach/with-present#make-slides-from-your-pages). They wait above the presentations until you touch **Open** or **Remove**.

What stands in square brackets, or after `NB`, is never read and never on a slide. Present also leaves out what sounds like a note to the preacher, but it can miss one, so read every slide.

## Find songs for a service

In **Plan**, press **Suggest songs** and type a theme or a passage. Present looks only in your own library, and also uses the readings in the plan. Under each song is the line that fits and when you last sang it. **Add** puts it in the plan.

![Plan with the Suggest songs panel open: the theme is Coming home, and below are songs that fit, each with a line of its words and when it was last sung.](/shots/present/suggest-songs.webp)

## Search by meaning

With the search model, the search in the toolbar (⌘F) also finds songs and slides that are close in meaning. They are marked **Close in meaning** and come after those that have your words. Present reads the library once for this, by itself; **Settings › Assistant** says how far it is.

## Bring in songs from paper

In **Library**, press **From paper…** and drop in PDFs, scans or photos of song sheets and bulletins, at most 30 pages at a time. This needs no download: macOS reads the letters. The writing model helps only to find where verses and choruses begin.

![Songs and slides from paper: a picture of the page at the left with the song’s place marked, and its words at the right to correct.](/shots/present/from-paper.webp)

Nothing is stored until you press **Add to the library**. It reads print, not handwriting, and doesn’t keep chords.

## Listen to the service

Present can offer a passage when the preacher names it, find the verse being sung, and write captions. [Listen and show captions](/present/listening) has the steps.

## What stays on the Mac

Everything, unless you set up a service of your own as below. The sound of a service, the captions and your library search never leave the Mac, whatever you set up. Present keeps a record of which model ran and for how long, never of what was asked or answered.

While something is live, AI works slowly on purpose, and waits if a screen misses a frame.

## Use an AI account you already have

You don’t need one. If your church has an account with Claude or OpenAI, or runs a model on its own computer with Ollama or LM Studio, find **Your own AI account** in **Settings › Assistant**.

**Set the service up**

Press **Set up…**, and type the model’s name and the key. For OpenAI or a compatible server, type its address too. The key is kept in the Mac’s Keychain. Nothing is sent yet.

**Choose it for a job**

Under **Where each job runs**, choose the service for one job. Present shows which server it goes to and what is sent, and waits for **Use this service**.

| Job | What is sent |
|---|---|
| **Laying out lyrics** | The lyrics you paste |
| **Slides from sermon notes** | The notes, without what stands in square brackets or after `NB` |
| **Song suggestions** | The theme, the names of the readings and the titles of your songs |
| **Reading paper song sheets** | The words read from the page, not the picture |

It is sent each time you use that job, and only then. The service may charge your church’s account, and its own terms say what it keeps. If the service fails, the job fails; Present doesn’t quietly do it another way.

**Tested with stand-ins**

We have tried this with stand-in servers, not yet with a real account at Claude or OpenAI. Press **Test** after you set one up: it sends one short question.
