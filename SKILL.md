# mac-speech-to-text Skill

## Description
Speech-to-text (STT) skill for macOS. Converts audio/speech to text using multiple recognition engines. Completes the voice conversation loop with mac-speaker skill.

## Activation
Activate when user mentions:
- Speech recognition
- Voice-to-text
- Audio transcription
- Convert voice to text
- STT
- "transcribe this audio"
- "what did I say in this recording?"

## Prerequisites
- macOS
- Python speech_recognition library: `pip install SpeechRecognition pydub`
- ffmpeg for audio conversion: `brew install ffmpeg`

## Features
- **Multiple engines**: Google Web Speech (free), CMU Sphinx (offline), and more
- **Audio conversion**: Automatically converts OGG, MP3, etc. to WAV
- **Multi-language**: Support for English, Chinese, Japanese, and more
- **Voice message processing**: Specifically designed for chat app voice messages
- **Real-time ready**: Can be integrated for live transcription

## Usage Examples

### Basic transcription:
```python
from mac_speech_to_text import MacSpeechToText

stt = MacSpeechToText()
result = stt.process_voice_message("voice_message.ogg")
if result["success"]:
    print(f"Transcribed: {result['transcribed_text']}")
```

### With specific engine:
```python
# Use offline Sphinx engine
result = stt.process_voice_message("audio.wav", engine="sphinx")

# Use Google Web Speech (free, internet required)
result = stt.process_voice_message("audio.ogg", engine="google", language="zh-CN")
```

### List available engines:
```python
engines = stt.list_engines()
for engine in engines:
    if not engine["requires_api_key"]:
        print(f"{engine['name']}: {engine['description']}")
```

## Integration with OpenClaw
This skill completes the voice conversation loop:

1. **User sends voice message** → Feishu/chat app
2. **mac-speech-to-text** → Converts audio to text
3. **AI processes text** → Generates response
4. **mac-speaker** → Converts response to speech
5. **User hears response** → Complete voice conversation

## Supported Audio Formats
- **OGG** (from Feishu, Telegram, etc.)
- **WAV** (recommended, 16kHz mono)
- **FLAC** (lossless)
- **AIFF** (Apple format)
- **MP3** (requires ffmpeg)

## Recognition Engines

### Free/No API Key Required:
- **Google Web Speech API** - Free, internet required, good accuracy
- **CMU Sphinx** - Offline, no internet, lower accuracy

### API Key Required:
- Google Cloud Speech
- Wit.ai (Facebook)
- Microsoft Azure
- IBM Watson
- Houndify

## Language Support
- English (en-US, en-GB)
- Chinese (zh-CN, zh-TW)
- Japanese (ja-JP)
- Korean (ko-KR)
- French (fr-FR)
- German (de-DE)
- Spanish (es-ES)
- Italian (it-IT)
- Russian (ru-RU)

## Troubleshooting

**"No module named 'speech_recognition'"**
```bash
pip install SpeechRecognition pydub
```

**"ffmpeg not found"**
```bash
brew install ffmpeg
```

**"Could not understand audio"**
- Check audio quality
- Try different engine
- Ensure proper sample rate (16kHz recommended)

**"Network error"** (for online engines)
- Check internet connection
- Try offline Sphinx engine

## Related Skills
- [mac-speaker](../mac-speaker/): Text-to-speech (complementary)
- [mac-camera](../mac-camera/): Photo/video capture
- [audio-processing](../audio-processing/): Audio manipulation

## Complete Voice Conversation Example
```python
from mac_speech_to_text import MacSpeechToText
from mac_speaker import MacSpeaker

def voice_conversation(audio_path):
    # Step 1: Speech to text
    stt = MacSpeechToText()
    result = stt.process_voice_message(audio_path)
    
    if not result["success"]:
        return "Could not transcribe audio"
    
    user_message = result["transcribed_text"]
    
    # Step 2: Process message (AI, etc.)
    response = f"I heard you say: {user_message}. How can I help?"
    
    # Step 3: Text to speech
    speaker = MacSpeaker()
    speaker.speak(response)
    
    return response
```