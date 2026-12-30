# Add sermon pages

The preacher’s pages, to read on the TV beside the recording.

A message can have one PDF with it: notes, a drawing, the passage marked up. On a TV, people open it from the message’s page.

## In the console

**Make the PDF**

In [Lumora Teach](/teach), open the notebook and choose **Share as PDF**. Any other PDF does as well, up to 50 MB and 200 pages, without a password.

**Add it to the message**

In Platform’s console, open the message under **Media**. Under **Sermon pages** choose **Add sermon pages**, then **Choose a PDF** and **Add them**. An owner, administrator or media manager can do this.

They are a draft now, and nobody but staff sees them.

![A message in the console with its sermon pages: the file’s name, how many pages it has, that they are a draft, and Publish the pages.](/shots/platform/sermon-pages.webp)

**Publish them**

**Publish the pages**, as an owner, administrator or publisher. If the message isn’t out yet, they come out with it.

**Replace** puts another file in its place. That is a draft again, and people see no pages until you publish it. **Take the pages down** hides them, and **Remove** deletes the file.

## On a TV

The message’s page has a **Sermon pages** button when there are some. It is there on Apple TV, Google TV, Android TV and Fire TV. The apps for LG, Samsung and Roku don’t have it, since those TVs can’t draw a PDF.

| Press | What it does |
|---|---|
| Left and right | Turn the page |
| OK, or a press on the Apple TV remote | Make an upright page larger |
| Up and down | Move through a large page |
| Back | Leave |

Pages of a message for members only are for members only too.

**Not yet tried on a real TV**

Open one message’s pages on your own TV before you tell people about them.

## From a script

- [Add them](/watch/api/admin/add-sermon-pages) with the PDF as the body. Send the `id` of the pages there now as `replaces` when there are some.
- [Publish them](/watch/api/admin/publish-sermon-pages), or [take them down](/watch/api/admin/unpublish-sermon-pages).

```bash
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages?file_name=Christmas%20Eve.pdf" \
  -H "Authorization: Bearer $LUMORA_TOKEN" -H "Content-Type: application/pdf" \
  --data-binary @"Christmas Eve.pdf"
```

An app of your own finds them in the message’s [`sermon_pages`](/watch/api/catalogue/get-message). Its `uri` gives [the PDF](/watch/api/catalogue/get-sermon-pages). It is the file as the church sent it, so don’t run any script or follow any link in it.
