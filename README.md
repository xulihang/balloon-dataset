# balloon-dataset

A collection of comics for training a balloon detection model

Trained models using YOLOv26:

Manga balloon and panel detection model (exported from [manga-panel-detector-yolo26n](https://huggingface.co/leoxs22/manga-panel-detector-yolo26n)): [Download manga-panel.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/manga-panel.zip)

Trained models using YOLOv8:

* Chinese webtoon model trained on SQ: [Download chinese_webtoon.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/chinese_webtoon.zip)
* Korean webtoon model: [Download korean_webtoon.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/korean_webtoon.zip)
* Model trained on 8k Manga, Webtoon, Manhua and Western Comic style Images by [comic-translate](https://github.com/ogkalu2/comic-translate): [Download comic-speech-bubble.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/comic-speech-bubble.zip)
* [Japanese manga and Artist CG model](https://github.com/xulihang/ImageTrans-docs/issues/711): [Download japanese-manga.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/japanese-manga.zip)
* [Japanese manga and Artist CG model (single line mode)](https://github.com/xulihang/ImageTrans-docs/issues/711): [Download japanese-lines.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/japanese-lines.zip)

Trained models using RFDETR:

* [Japanese manga and Artist CG model (single line mode)](https://github.com/xulihang/ImageTrans-docs/issues/1069): [Download rfdetr.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/rfdetr.zip)
* [koharu-layout-rfdetr-seg-2xl-1152](https://hf-mirror.com/mayocream/koharu-layout-rfdetr-seg-2xl-1152/tree/main): [Download manga-with-layout.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/manga-with-layout.zip) It can detect text, panels and balloons. It can generate the mask of text as well.
* [koharu-layout-rfdetr](https://hf-mirror.com/DevilishDaoSaint/koharu-layout-rfdetr): [Download manga-with-layout-768px.zip](https://github.com/xulihang/balloon-dataset/releases/download/models/manga-with-layout-768px.zip) 768p lite version of the koharu layout rfdetr model. It can detect text, panels and balloons. It cannot generate the mask of text. 5 times faster on CPU.


Trained models using Scaled YOLOv4:

* [Japanese manga model](https://github.com/xulihang/ImageTrans-docs/issues/135)
* Comics model trained on eBDtheque: [yolo_darknet.zip](https://github.com/xulihang/ObjectDetector/releases/download/models/yolo_darknet.zip)

## Use the Models in ImageTrans

1. Put the model files in ImageTrans's folder or the project folder.
2. Enable offline balloon detection in Preferences.
3. Use the balloon detection operation in ImageTrans to detect balloons.

You can also make a folder under `models` under ImageTrans's root and put the model files in it. Then, you can select which model to use in the project settings.

PS: if you have the model in `.pt` format and would like to use GPU, you can use this server to run the inference: https://github.com/xulihang/YOLO-Server

## Other Models

* PPDocLayout: <https://github.com/xulihang/PP_DocLayout_ONNX> It can detect text and document layout, and restore the reading order.
* PPOCRv6 for manga: <https://huggingface.co/Kellenok/PP-OCRv6_manga> [download link](https://github.com/xulihang/balloon-dataset/releases/download/models/PPOCRv6-manga-det.zip)

## Recommended Japanese Manga Models

The default manga models equipped in ImageTrans can translate quickly, but are not very accurate.

For accurate manga translation, you can use the `koharu-layout-rfdetr-seg-2xl-1152` model along with [baberuOCR](https://github.com/xulihang/ImageTrans_plugins/tree/master/baberuOCR), which can detect sound effect words.

## Blog

[How to Train a YOLOv8 Object Detection Model](https://www.basiccat.org/how-to-train-yolov8-object-detection-model/)
