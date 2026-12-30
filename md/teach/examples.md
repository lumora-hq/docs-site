# Examples

Three whole examples, to test a reader or a writer against.

## Ink on two pages

A notebook called “Romans 8” with two pages. The first has grid paper, a pen stroke of three
samples, a highlighter stroke of two that was partly erased, and one stroke that was erased
altogether. The second is a dark A4 page with no ink. A third page was erased.

`manifest.json`

```json
{
  "created": "2026-12-25T10:00:00.000Z",
  "format": "xyz.lumorahq.teach.notebook",
  "formatVersion": 1,
  "id": "6f1c2a9e-4b7d-4e5a-9c3f-2d8a1b0e7f64",
  "pages": [
    {"id":"1b4e28ba-2fa1-4d3b-a3f5-ef19b5a7c801","order":"V","orderModified":"2026-12-25T10:00:00.000Z"},
    {"id":"9a7d3c10-55e2-4f0b-8c6e-3b2f1d4a6e02","order":"V0W","orderModified":"2026-12-25T10:03:20.000Z"}
  ],
  "removedPages": [
    {"id":"c0d1e2f3-0a1b-4c2d-8e3f-4a5b6c7d8e03","removed":"2026-12-25T10:04:10.000Z"}
  ],
  "title": "Romans 8",
  "titleModified": "2026-12-25T10:05:00.000Z"
}
```

`pages/1b4e28ba-2fa1-4d3b-a3f5-ef19b5a7c801/page.json`

```json
{
  "formatVersion": 1,
  "paper": {
    "background": [1,1,1,1],
    "line": [0.78,0.8,0.84,1],
    "pattern": "grid",
    "spacing": 32
  },
  "paperModified": "2026-12-25T10:01:00.000Z",
  "size": {
    "height": 720,
    "width": 1280
  },
  "sizeModified": "2026-12-25T10:00:00.000Z"
}
```

`pages/1b4e28ba-2fa1-4d3b-a3f5-ef19b5a7c801/ink.json`

```json
{
  "formatVersion": 1,
  "modified": "2026-12-25T10:02:20.250Z",
  "pointLayout": ["x","y","timeOffset","width","height","opacity","force","azimuth","altitude","secondaryScale"],
  "removedStrokes": [
    "f0e1d2c3-b4a5-4697-8879-6a5b4c3d2e13"
  ],
  "strokes": [
    {"color":[0,0,0,1],"createdAt":"2026-12-25T10:02:00.500Z","id":"2c9f8a71-6d3e-4b52-9f10-7a8b9c0d1e11","points":[120,200,0,3,3,1,0.4,0.785,1.047,1,180.5,201.25,0.017,3.2,3.1,1,0.62,0.785,1.047,1,240.125,203,0.033,2.8,2.8,1,0.35,0.79,1.05,1],"randomSeed":0,"tool":"pen","transform":[1,0,0,1,0,0]},
    {"color":[1,0.85,0.1,0.5],"createdAt":"2026-12-25T10:02:15.000Z","id":"7e6d5c4b-3a29-4180-b7c6-d5e4f3a2b112","mask":[["M",100,170],["L",250,170],["Q",260,180,250,190],["C",200,195,150,195,100,190],["Z"]],"points":[100,180,0,18,6,1,1,0,1.571,1,300,182,0.25,18,6,1,1,0,1.571,1],"randomSeed":7,"tool":"marker","transform":[1,0,0,1,12.5,-4]}
  ]
}
```

The pen stroke’s first sample is at x 120, y 200, at 0 seconds, with a tip 3 by 3, opacity 1,
force 0.4, azimuth 0.785, altitude 1.047 and secondary scale 1. Its second sample starts at the
eleventh number, `180.5`.

`pages/9a7d3c10-55e2-4f0b-8c6e-3b2f1d4a6e02/page.json`

```json
{
  "formatVersion": 1,
  "paper": {
    "background": [0.07,0.08,0.09,1],
    "line": [0.24,0.26,0.29,1],
    "pattern": "blank",
    "spacing": 32
  },
  "paperModified": "2026-12-25T10:03:20.000Z",
  "size": {
    "height": 842,
    "width": 595
  },
  "sizeModified": "2026-12-25T10:03:20.000Z"
}
```

`pages/9a7d3c10-55e2-4f0b-8c6e-3b2f1d4a6e02/ink.json`

```json
{
  "formatVersion": 1,
  "modified": "2026-12-25T10:03:20.000Z",
  "pointLayout": ["x","y","timeOffset","width","height","opacity","force","azimuth","altitude","secondaryScale"],
  "removedStrokes": [],
  "strokes": []
}
```

## Text and pictures

A page with an image, the first page of a PDF, and a heading of two lines over them. One other
object was removed. The notebook’s manifest has `"formatVersion": 2`; everything else about it is
as above.

`pages/4d1f6a30-8c2b-4e97-a5d1-7b3c9e0f2a41/objects.json`

```json
{
  "formatVersion": 2,
  "modified": "2026-12-25T10:06:00.000Z",
  "objects": [
    {"contentModified":"2026-12-25T10:01:00.000Z","frame":[40,120,640,480],"frameModified":"2026-12-25T10:01:30.500Z","id":"0b9d8c7e-6f5a-4b3c-9d2e-1f0a9b8c7d61","order":"V","orderModified":"2026-12-25T10:01:00.000Z","picture":{"asset":"fbff827b7e149569fa3964adbd7d4c011c7dda660aa90e6b53482238a1084970.png","fit":"fit"}},
    {"contentModified":"2026-12-25T10:02:00.000Z","frame":[720,120,420,543.529412],"frameModified":"2026-12-25T10:02:00.000Z","id":"5e4d3c2b-1a09-4f8e-8d7c-6b5a49382716","order":"V0W","orderModified":"2026-12-25T10:02:00.000Z","picture":{"asset":"1517dfb902e695459199f12a5c2788399318d6772e3c23c30e76b4a2e431b97a.pdf","fit":"fill","pdfPage":1}},
    {"contentModified":"2026-12-25T10:05:00.000Z","frame":[40,32,900,58],"frameModified":"2026-12-25T10:03:00.000Z","id":"c7b6a594-8372-4160-9f5e-4d3c2b1a0f98","order":"V1","orderModified":"2026-12-25T10:03:00.000Z","text":{"alignment":"leading","color":[0.1,0.2,0.6,1],"size":48,"string":"The gates of \"Jerusalem\"\nNehemiah 3","weight":"bold"}}
  ],
  "removedObjects": [
    "e1f2a3b4-c5d6-4e7f-8091-a2b3c4d5e6f7"
  ]
}
```

## A cover

A page with a line of text and a cover over it, which was moved after it was put there. The
notebook’s manifest has `"formatVersion": 3`.

`pages/7c2e4a90-3d5f-4b16-8e0a-6f9b1c3d5e27/objects.json`

```json
{
  "formatVersion": 3,
  "modified": "2026-12-25T10:04:00.000Z",
  "objects": [
    {"contentModified":"2026-12-25T10:01:00.000Z","frame":[40,120,900,58],"frameModified":"2026-12-25T10:01:00.000Z","id":"3a5c7e91-0b2d-4f46-8a6c-9e1b3d5f7a20","order":"V","orderModified":"2026-12-25T10:01:00.000Z","text":{"alignment":"leading","color":[0,0,0,1],"size":48,"string":"The belt of truth","weight":"semibold"}},
    {"contentModified":"2026-12-25T10:02:00.000Z","cover":{},"frame":[32,112,620.5,74],"frameModified":"2026-12-25T10:03:00.000Z","id":"d4f6a8c0-1e3b-4a5d-b7c9-0f2e4d6c8b13","order":"V0W","orderModified":"2026-12-25T10:02:00.000Z"}
  ],
  "removedObjects": []
}
```
