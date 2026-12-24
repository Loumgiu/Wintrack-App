# Composants d'autres auteurs

L'installeur et l'application Android de Wintrack contiennent les composants ci-dessous, non modifiés, chacun sous sa propre licence.

| Composant | Version | Licence |
|---|---|---|
| [mediapipe](https://pypi.org/project/mediapipe/0.10.21/) | 0.10.21 | Apache-2.0 |
| [opencv-contrib-python](https://pypi.org/project/opencv-contrib-python/4.11.0.86/) | 4.11.0.86 | Apache-2.0 |
| [numpy](https://pypi.org/project/numpy/1.26.4/) | 1.26.4 | BSD-3-Clause |
| [PySide6_Essentials](https://pypi.org/project/PySide6_Essentials/6.12.1/) | 6.12.1 | LGPL-3.0 |
| [shiboken6](https://pypi.org/project/shiboken6/6.12.1/) | 6.12.1 | LGPL-3.0 |
| [sherpa-onnx](https://pypi.org/project/sherpa-onnx/2.0.4/) | 2.0.4 | Apache-2.0 |
| [sounddevice](https://pypi.org/project/sounddevice/0.5.6/) | 0.5.6 | MIT |
| [cffi](https://pypi.org/project/cffi/2.1.1/) | 2.1.1 | MIT-0 |
| [comtypes](https://pypi.org/project/comtypes/1.5.0/) | 1.5.0 | MIT |
| [absl-py](https://pypi.org/project/absl-py/2.5.1/) | 2.5.1 | Apache-2.0 |
| [attrs](https://pypi.org/project/attrs/26.1.0/) | 26.1.0 | MIT |
| [flatbuffers](https://pypi.org/project/flatbuffers/26.12.11/) | 26.12.11 | Apache-2.0 |
| [protobuf](https://pypi.org/project/protobuf/4.25.9/) | 4.25.9 | BSD-3-Clause |
| [matplotlib](https://pypi.org/project/matplotlib/3.11.2/) | 3.11.2 | Matplotlib (PSF) |
| [contourpy](https://pypi.org/project/contourpy/1.3.3/) | 1.3.3 | BSD-3-Clause |
| [cycler](https://pypi.org/project/cycler/0.12.1/) | 0.12.1 | BSD-3-Clause |
| [fonttools](https://pypi.org/project/fonttools/4.69.1/) | 4.69.1 | MIT |
| [kiwisolver](https://pypi.org/project/kiwisolver/1.5.1/) | 1.5.1 | BSD-3-Clause |
| [packaging](https://pypi.org/project/packaging/26.4/) | 26.4 | Apache-2.0 ou BSD-2-Clause |
| [pillow](https://pypi.org/project/pillow/13.0.0/) | 13.0.0 | MIT-CMU |
| [pyparsing](https://pypi.org/project/pyparsing/3.3.4/) | 3.3.4 | MIT |
| [python-dateutil](https://pypi.org/project/python-dateutil/4.0.0/) | 4.0.0 | BSD-3-Clause ou Apache-2.0 |
| [pycparser](https://pypi.org/project/pycparser/3.12/) | 3.12 | BSD-3-Clause |

- **Python 3.11** : Python Software Foundation License, https://docs.python.org/3.11/license.html
- **Qt 6** (avec PySide6) : LGPL v3, https://www.gnu.org/licenses/lgpl-3.0.html. Code source : https://download.qt.io/official_releases/
- **FFmpeg** (avec OpenCV) : LGPL v2.1, https://ffmpeg.org/download.html
- **ONNX Runtime** (avec sherpa-onnx) : MIT, https://github.com/microsoft/onnxruntime
- **PortAudio** (avec sounddevice) : MIT, https://www.portaudio.com
- **ZXing core 3.5.3** (QR codes, dans l'application Android) : Apache-2.0, https://github.com/zxing/zxing
- **PyInstaller**, lanceur de l'exécutable : GPL v2 avec exception, https://pyinstaller.org
- **gaze-estimation-adas-0002**, Intel Corporation : Apache-2.0, https://github.com/openvinotoolkit/open_model_zoo
- **Nemotron 3.5 ASR Streaming 0.6B**, NVIDIA (dictée) : OpenMDW-1.1, https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b
- **Whisper Turbo**, OpenAI (dictée) : MIT, https://github.com/openai/whisper

Les deux modèles de voix sont convertis par [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). Le texte de leurs licences est installé avec eux.
