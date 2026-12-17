# Pokémon image demo

Open **`demo.html` in a browser**. No Python, notebook kernel or local server is needed.

1. Keep an internet connection available for the browser prediction engine.
2. Browse all **1,013 test images**: filter by Pokémon, choose an image, or use the arrow buttons.
   **Random test image** chooses a sample within the current filter.
3. Alternatively, click **Upload a Pokémon image** or drag your own image onto the image area.
4. Read the top model match and top-three softmax scores. Test samples also show their true label.

The single HTML file includes the selected saved model and all original test images.
Pictures are processed locally in the browser. The approximately 43 MB file contains the
model and test samples. New notebook training runs do not automatically replace the model.
Every selected image runs fresh inference; test browsing does not modify the saved metrics.

Use an image of one of the dataset's 150 supported Pokémon. People, objects and unsupported
Pokémon cannot be reliably identified. The model always ranks its supported classes and has
no “unknown” class or Pokémon-presence detector. The page makes this limitation visible
before upload and alongside results. Even a high softmax score does not confirm that a
Pokémon is present. No confidence threshold or automatic rejection has been added.
The notebooks remain the reference implementation; browser decoding can differ for transparent pictures.

Validation on 2026-12-15: Chromium's top three matched the notebook on 20 validation images
(maximum score difference 0.000026). Portrait, landscape, grayscale, opaque PNG and rotated
JPEG checks also passed. Upload, drag-and-drop, repeat selection, invalid-file handling,
responsive layout and recovery after a blocked runtime download were checked.

Catalogue checks matched every embedded sample ID, label and image byte-for-byte to the
fixed test manifest. Browser checks covered first/last samples, class filtering, previous/next
boundaries, filtered random selection and upload recovery. A few test images were inferred
to verify the requested controls; no aggregate evaluation was repeated or model tuning done.

The checkpoint/ONNX hashes and pretrained-weight licence are embedded in the HTML's
`model-info` metadata. The browser runtime is pinned to ONNX Runtime Web 1.22.0.

Input-scope wording checks (2026-12-17): Chromium desktop and phone layouts, repeated
upload, invalid-image handling and recovery passed. A validation-image upload produced
exactly the same top-three scores as the previous HTML. Embedded model, configuration,
images and preprocessing/inference logic were preserved; no training or test-image
inference was performed for this update. The interface explains the classifier's scope;
it does not automatically reject unrelated images.
