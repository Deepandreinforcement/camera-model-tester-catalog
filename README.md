# InferCam: model catalog

This repository holds **only** `catalog.json`, the list of models that the InferCam iOS app
offers to download, and the app's [privacy policy](privacy.html) and [support](support.html)
pages. It contains no code and no model files.

Contact: infercam.support@gmail.com

## Where the models come from

- The models listed here (YOLO26 detection, pose and segmentation)
  **belong to Ultralytics** and are licensed under **AGPL-3.0**.
- Every entry points at Ultralytics' own GitHub release assets
  (`github.com/ultralytics/assets/releases`). When a user taps "Download" in the app, the file is
  downloaded **directly from Ultralytics**. **We do not host, mirror or modify these files.**
- Complying with the Ultralytics license terms (AGPL-3.0, or an Ultralytics Enterprise license) is
  the responsibility of the user. See https://www.ultralytics.com/license.

## What the app does with an entry

- Downloads the file from the listed URL only after the user taps "Download".
- Checks the file size and its SHA-256 (the values Ultralytics publishes) before using it.
- Runs the model on the phone. No image, video or detection result ever leaves the device.

## Why this list is separate

If Ultralytics moves or replaces a file, this list can be fixed without an app update.
The app always follows this list, also when it is empty: removing an entry here stops new
downloads of it in every installed app. When editing the list, set `updated` to the current date.

## Entry format (schema 1)

```json
{
  "id": "yolo26n",
  "name": "YOLO26n",
  "task": "detect",
  "status": "available",
  "provider": "Ultralytics",
  "license": "AGPL-3.0",
  "url": "https://github.com/ultralytics/assets/releases/download/v8.4.0/yolo26n.onnx",
  "bytes": 9941957,
  "sha256": "...",
  "verified": { "ultralytics": "8.4.216", "opset": 20, "maxBoxErrorPx": 0.005 }
}
```

`verified`: before an entry is added, the exact file is run on a test image both with
Ultralytics and with the app's own inference pipeline; the detections must match.
