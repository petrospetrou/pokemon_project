# Pokémon image demo

Open **`demo.html` in a browser**. No Python, notebook kernel or local server is needed.

1. Keep an internet connection available for the browser prediction engine.
2. Click **Upload a picture**, drag an image onto the image area, or click **Try an example**.
3. Read the predicted name and top-three softmax scores. Select another picture to try again.

The single HTML file includes the selected saved model and three validation examples.
Pictures are processed locally in the browser. The approximately 30 MB file size comes
mostly from the embedded model. New notebook training runs do not automatically replace it.

The model recognises the dataset's 150 classes. Other Pokémon and unrelated images still
receive a known-class prediction. Scores are not calibrated certainty. The notebooks remain
the reference implementation; browser decoding can differ for transparent pictures.

Validation on 2026-12-15: Chromium's top three matched the notebook on 20 validation images
(maximum score difference 0.000026). Portrait, landscape, grayscale, opaque PNG and rotated
JPEG checks also passed. Upload, drag-and-drop, repeat selection, invalid-file handling,
responsive layout and recovery after a blocked runtime download were checked.

The checkpoint/ONNX hashes and pretrained-weight licence are embedded in the HTML's
`model-info` metadata. The browser runtime is pinned to ONNX Runtime Web 1.22.0.
