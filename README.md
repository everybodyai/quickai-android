# QuickAI for Android

The releases of QuickAI for Android: chat with AI models on the phone itself, or with the models of your own computer.
Download the newest one from [Releases](https://github.com/everybodyai/quickai-android/releases/latest) or from
[QuickAI's site](https://quickai.everybodyai.dev/#download). The app is not on the app stores.

- Runs small AI models on the phone with llama.cpp. The Models page offers models chosen for phones from QuickAI's
  recommended list, checks every file as it arrives, and shows which models fit the phone's memory.
- Chats with the models of your own computer on the same network. With QuickAI 0.2.15 or later on the computer, start a
  model there, choose **Connect an app › Phone**, turn on **Let phones connect**, and scan the code it shows
  (**Computers › Scan a code**): the phone then lists each model that runs there. A llama-server, Ollama, LM Studio or
  another server of the OpenAI chat API is connected by its address.
- Shows a model's thinking apart from its answer, stops an answer at once, and stops a model that goes in circles.
  **Let models think before they answer** in Settings asks models to answer at once when it is off; a model that always
  thinks says so in its line.
- Voice, experimental and off until you turn it on: talk a message, hear the answers read aloud, or hold a spoken
  conversation. What the microphone hears is written down on the phone; the speech model and the voice are downloaded
  only when first needed. While a conversation goes on behind other apps, Android shows a notification.
- Keeps chats on the phone. A chat with a computer is sent to that computer, and model downloads come from Hugging Face.

## Install

Download the APK on the phone and open it. Android asks once to allow installs from that app. A new version installs
over the old one and keeps your chats, computers and models.

It needs Android 9 or later. Scanning a code asks for the camera, only when you scan. To run models on the phone, it
needs a 64-bit ARM processor with the ARMv8.2 dot product (most phones from 2018 on); without one, it can still chat with
a computer.

To check a download: `sha256sum -c QuickAI-<version>-android.apk.sha256`.

## Licences

The app is free to use. Its engine is QuickAI's (MIT License). Its voice uses
[quickai-whisper](https://github.com/everybodyai/quickai-whisper) (whisper.cpp, MIT License) and
[quickai-voice](https://github.com/everybodyai/quickai-voice) (GNU GPL 3.0), with sherpa-onnx (Apache License 2.0) and
ONNX Runtime (MIT License); models run with llama.cpp (MIT License); the scanner uses CameraX and ZXing (Apache License
2.0). Their licences come with the app, and **Settings › About QuickAI** lists them.

## Problems

Report a problem in [QuickAI's issues](https://github.com/everybodyai/quickai/issues), and say that it is the Android
app. The desktop application is [QuickAI](https://github.com/everybodyai/quickai).

AI can make mistakes. Check what matters, and ask a professional about legal, medical or financial questions.
