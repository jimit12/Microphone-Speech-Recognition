# Microphone Speech Recognition

Capture one spoken phrase through the default microphone and print it as text.<br>
The Python script sends the recording to Google’s speech recognition service for transcription.

## Prerequisites

- Python 3.10 or newer and a working microphone with recording permission.
- Internet access for transcription. Use a non-sensitive test phrase because the audio leaves your device.
- [SpeechRecognition](https://pypi.org/project/SpeechRecognition/) with its PyAudio microphone support.

```bash
python -m pip install "SpeechRecognition[audio]"
```

On macOS, install PortAudio first with `brew install portaudio`. On Debian or Ubuntu, installing `portaudio19-dev` and `python3-dev` can help if PyAudio needs to build from source.

## How it works

[The script](./audio_to_speech.py) uses three parts of the SpeechRecognition library.

| Component | Role |
| --- | --- |
| `sr.Microphone()` | Opens the system’s default audio input for the duration of the recording. |
| `Recognizer.listen()` | Waits for speech, records a phrase and stops after a pause. |
| `Recognizer.recognize_google()` | Sends the recorded audio for recognition and returns the transcript. |

## Run the example

**One correction is needed in the current script.** Change `r=sr.Recognition()` to `r = sr.Recognizer()` in your local copy. The [library’s microphone example](https://github.com/Uberi/speech_recognition/blob/master/examples/microphone_recognition.py) uses this constructor.

```bash
python audio_to_speech.py
```

When the terminal prints `Speak Anything`, say a short phrase and pause. A successful run prints `You said:` followed by the recognized words and then exits.

If the script prints `Sorry could not recognize your voice`, try a quieter room and check the connection. The script uses the same message for recognition and service errors. A microphone permission error can occur earlier, before the recognition step.
