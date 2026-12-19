# balloon-dataset

A collection of comics for training a balloon detection model

## Trained Models

| Category | Model / Description | Download |
|---|---|---|
| YOLOv26 | Manga balloon and panel detection model (exported from manga-panel-detector-yolo26n) | [manga-panel.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/manga-panel.zip) |
| YOLOv8 | Chinese webtoon model trained on SQ | [chinese_webtoon.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/chinese_webtoon.zip) |
| YOLOv8 | Korean webtoon model | [korean_webtoon.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/korean_webtoon.zip) |
| YOLOv8 | Model trained on 8k Manga, Webtoon, Manhua and Western Comic style Images by comic-translate | [comic-speech-bubble.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/comic-speech-bubble.zip) |
| YOLOv8 | Japanese manga and Artist CG model | [japanese-manga.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/japanese-manga.zip) |
| YOLOv8 | Japanese manga and Artist CG model (single line mode) | [japanese-lines.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/japanese-lines.zip) |
| RFDETR | Japanese manga and Artist CG model (single line mode) | [japanese-lines-rfdetr.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/japanese-lines-rfdetr.zip) |
| RFDETR | Comic text and panel model from forkger/manga-panel-rfdetr: It can detect text and panels. | [comic-text-and-panel.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/comic-text-and-panel.zip) |
| RFDETR | koharu-layout-rfdetr-seg-2xl-1152: It can detect text, panels and balloons. It can generate the mask of text as well. | [manga-with-layout.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/manga-with-layout.zip) |
| RFDETR | koharu-layout-rfdetr: 768p lite version of the koharu layout rfdetr model by [XianScan](https://github.com/ArbenApura/xianscan-rust). It can detect text, panels and balloons. It cannot generate the mask of text. 5 times faster on CPU. | [manga-with-layout-768px.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/manga-with-layout-768px.zip) |
| Scaled YOLOv4 | Comics model trained on eBDtheque | [yolo_darknet.zip](https://github.com/xulihang/ObjectDetector/releases/download/models/yolo_darknet.zip) |
| Other Models | PPOCRv6 for manga | [PPOCRv6-manga-det.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/PPOCRv6-manga-det.zip) |


## Use the Models in ImageTrans

Make a folder, put the model files in it and put the folder under ImageTrans's `models` folder. Then, you can select which model to use in the project settings.

PS: if you have the model in `.pt` format and would like to use GPU, you can use this server to run the inference: https://github.com/xulihang/YOLO-Server

## Other Models

PPDocLayout: <https://github.com/xulihang/PP_DocLayout_ONNX> It can detect text and document layout, and restore the reading order.

## Recommended Japanese Manga Models

The default manga models equipped in ImageTrans can translate quickly, but are not very accurate.

For accurate manga translation, you can use the `koharu-layout-rfdetr-seg-2xl-1152` model along with [baberuOCR](https://github.com/xulihang/ImageTrans_plugins/tree/master/baberuOCR), which can detect sound effect words.

For colored Japanese CG images, the RFDETR CG model is recommended.

## Blog

[How to Train a YOLOv8 Object Detection Model](https://www.basiccat.org/how-to-train-yolov8-object-detection-model/)
