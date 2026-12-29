# Foyer models

The model files Foyer's server runs, converted to ONNX: those that find and recognise faces (decision 0065 in the Foyer repository), and the one photos are searched by (0107). They're published here as release assets so the server's image can download them; each file's SHA-256 is checked before it's loaded.

## Faces (release `faces-1`)

| File | Size | SHA-256 | Made from | Licence |
|---|---|---|---|---|
| `yolov5m-face.onnx` | 88,302,370 bytes | `cdb57a6f9c8f61a59e169c30883e66d87d7d9afaeb8508200cb2cbc523a08ebb` | [deepcam-cn/yolov5-face](https://github.com/deepcam-cn/yolov5-face) at `152c688`, its `yolov5m-face.pt` weights | GPL-3.0, as the original |
| `adaface-ir101-webface12m.onnx` | 260,696,317 bytes | `cf09d54e6efcb97c464bd2227dbe178a98c793c2a9bd8ea749821c1d40917553` | [mk-minchul/AdaFace](https://github.com/mk-minchul/AdaFace) at `c60eaa7`, its IR-101 checkpoint trained on WebFace12M (backbone only) | MIT, as the original |

- **YOLOv5-face** finds faces and their five landmarks. Its source, including the code to train and export it, is the original repository above, under GPL-3.0; these weights are the original authors', unchanged apart from the conversion to ONNX.
- **AdaFace** turns a lined-up face into 512 values for recognition.

## Search (release `search-1`)

| File | Size | SHA-256 |
|---|---|---|
| `siglip2-b16-224-image.onnx` | 371,748,692 bytes | `7149b93eb403ae12268e77f6f626a8ef60a6fc1e8a1592dad47b1d60b078f89d` |
| `siglip2-b16-224-text.onnx` | 342,948,389 bytes | `4a0d9d9bec2ee1bdf7fed61197dc547c35c4ca66e53366224947f162232aec48` |
| `siglip2-b16-224-tokens.f16` | 393,216,000 bytes | `629234d7923330e343a521b7184d962add2e43ca53d68184643882f1183c7b59` |
| `siglip2-b16-224-tokenizer.json` | 34,363,039 bytes | `cb9140fae3ac5122c972d37adf83e1248471a38147ad76f8215c8872c6fd8322` |

All four are made from [google/siglip2-base-patch16-224](https://huggingface.co/google/siglip2-base-patch16-224) at `75de2d5`, SigLIP 2 B/16 by Google, under the Apache License 2.0, as the original ([a copy](LICENSE-Apache-2.0.txt), also attached to the release).

- **SigLIP 2** turns a picture, or a few words in any of 109 languages, into 768 values. A picture and the words that describe it get values close to each other.
- **Changed from the original:** its picture's side and its words' side are two ONNX files, and the vectors of its tokens are a table of their own (256,000 rows of 768 16-bit floats, little-endian), which the words' side takes as its input. The weights are otherwise the original's, as 32-bit floats. The tokenizer is the original's file.

## How they're made

Faces: with the Foyer repository's `models/convert.sh`, which pins both repositories by commit and the original weights by SHA-256, reads the checkpoints with PyTorch's safe loader, and checks AdaFace's ONNX output against PyTorch's.

Search: with its `models/convert-search.sh`, which pins the original by revision and SHA-256, and compares both ONNX files' output with PyTorch's.

The face models were trained by their authors on public research datasets, and SigLIP 2 by Google on pictures from the web with their captions. See each original repository for details.
