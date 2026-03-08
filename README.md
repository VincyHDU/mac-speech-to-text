# mac-speech-to-text OpenClaw Skill

Complete the voice conversation loop! Convert speech/audio to text on macOS. Works with voice messages from chat apps (Feishu, Telegram, etc.) and local audio files.

## Features

- **Multiple Recognition Engines**: Google Web Speech (free), CMU Sphinx (offline), and more
- **Audio Format Support**: OGG, WAV, FLAC, AIFF, MP3
- **Multi-language**: English, Chinese, Japanese, Korean, and more
- **Voice Message Ready**: Specifically designed for chat app voice messages
- **Real-time Capable**: Can be integrated for live transcription
- **Complementary to mac-speaker**: Complete voice conversation loop

## Quick Start

```python
from mac_speech_to_text import MacSpeechToText

# Initialize
stt = MacSpeechToText()

# Convert voice message to text
result = stt.process_voice_message("voice_message.ogg")
if result["success"]:
    print(f"Transcribed: {result['transcribed_text']}")

# List available engines
engines = stt.list_engines()
for engine in engines:
    if not engine["requires_api_key"]:
        print(f"{engine['name']}: {engine['description']}")
```

## Installation

```bash
# Install dependencies
pip install SpeechRecognition pydub

# Install ffmpeg for audio conversion (macOS)
brew install ffmpeg

# Copy skill to OpenClaw skills directory
cp -r mac-speech-to-text ~/.openclaw/skills/
```

## Usage Examples

### Basic Transcription
```python
from mac_speech_to_text import MacSpeechToText

stt = MacSpeechToText()

# Process a voice message (auto-converts OGG to WAV)
result = stt.process_voice_message(
    "voice_message.ogg",
    engine="google",
    language="en-US"
)

if result["success"]:
    print(f"✅ Transcribed: {result['transcribed_text']}")
    print(f"   Engine: {result['engine']}")
    print(f"   Language: {result['language']}")
else:
    print(f"❌ Failed: {result.get('error', 'Unknown error')}")
```

### Offline Transcription
```python
# Use CMU Sphinx for offline recognition (no internet required)
result = stt.process_voice_message(
    "audio.wav",
    engine="sphinx",
    language="en-US"
)
```

### Multi-language Support
```python
# Chinese transcription
result = stt.process_voice_message("chinese_voice.ogg", language="zh-CN")

# Japanese transcription  
result = stt.process_voice_message("japanese_voice.ogg", language="ja-JP")

# French transcription
result = stt.process_voice_message("french_voice.ogg", language="fr-FR")
```

### Audio File Information
```python
# Get audio file details
info = stt.get_audio_info("audio.wav")
print(f"Duration: {info.get('duration', 'N/A')} seconds")
print(f"Sample rate: {info.get('frame_rate', 'N/A')} Hz")
print(f"Channels: {info.get('channels', 'N/A')}")
```

## Complete Voice Conversation Loop

Combine with `mac-speaker` for full voice conversation:

```python
from mac_speech_to_text import MacSpeechToText
from mac_speaker import MacSpeaker

def handle_voice_conversation(audio_path):
    """Complete voice conversation: speech → text → AI → speech"""
    
    # Step 1: Speech to text
    stt = MacSpeechToText()
    transcription = stt.process_voice_message(audio_path)
    
    if not transcription["success"]:
        return "Could not understand audio"
    
    user_message = transcription["transcribed_text"]
    print(f"User said: {user_message}")
    
    # Step 2: Process message (AI response, command, etc.)
    # This could be any AI/LLM processing
    response = generate_response(user_message)
    
    # Step 3: Text to speech
    speaker = MacSpeaker()
    speaker.speak(response)
    
    return response

def generate_response(user_message):
    """Example response generation"""
    responses = {
        "hello": "Hello! How can I help you today?",
        "how are you": "I'm doing well, thank you for asking!",
        "what time is it": f"The current time is {datetime.now().strftime('%H:%M')}",
    }
    
    # Simple keyword matching (replace with AI/LLM)
    for keyword, response in responses.items():
        if keyword in user_message.lower():
            return response
    
    return f"I heard you say: '{user_message}'. What would you like me to do?"
```

## Supported Recognition Engines

### Free/No API Key Required
| Engine | Type | Accuracy | Notes |
|--------|------|----------|-------|
| **Google Web Speech** | Online | Good | Free, internet required |
| **CMU Sphinx** | Offline | Fair | No internet, pre-installed |

### API Key Required
| Engine | Best For | Cost |
|--------|----------|------|
| Google Cloud Speech | High accuracy | Paid |
| Wit.ai (Facebook) | Natural language | Free tier |
| Microsoft Azure | Enterprise | Paid |
| IBM Watson | Business solutions | Paid |
| Houndify | Voice search | Free tier |

## Audio Format Requirements

For best results:
- **Format**: WAV (16-bit PCM)
- **Sample rate**: 16000 Hz (16kHz)
- **Channels**: Mono (1 channel)
- **Bit depth**: 16-bit

The skill automatically converts:
- OGG → WAV (common in chat apps)
- MP3 → WAV
- FLAC → WAV
- AIFF → WAV

## Language Codes

| Language | Code | Engine Support |
|----------|------|----------------|
| English (US) | `en-US` | All engines |
| English (UK) | `en-GB` | Google, Sphinx |
| Chinese (Mandarin) | `zh-CN` | Google |
| Chinese (Taiwan) | `zh-TW` | Google |
| Japanese | `ja-JP` | Google |
| Korean | `ko-KR` | Google |
| French | `fr-FR` | Google, Sphinx |
| German | `de-DE` | Google, Sphinx |
| Spanish | `es-ES` | Google, Sphinx |
| Italian | `it-IT` | Google |
| Russian | `ru-RU` | Google |

## System Requirements

- **macOS** 10.9 or later
- **Python** 3.6+
- **Dependencies**: `SpeechRecognition`, `pydub`
- **Audio tools**: `ffmpeg` (recommended)

## Troubleshooting

### Common Issues

**"No module named 'speech_recognition'"**
```bash
pip install SpeechRecognition pydub
```

**"ffmpeg not found"**
```bash
brew install ffmpeg
```

**Poor transcription accuracy**
1. Check audio quality (background noise, volume)
2. Try different engine: `engine="google"` (usually best)
3. Ensure proper sample rate (16kHz recommended)
4. Use WAV format instead of compressed formats

**"Could not request results"** (online engines)
- Check internet connection
- Try offline engine: `engine="sphinx"`
- Google Web Speech may have temporary issues

**"UnknownValueError: Speech unrecognizable"**
- Audio may be too short, too noisy, or silent
- Try speaking more clearly
- Increase audio volume

### Debug Mode
```python
# Get detailed system info
info = stt.get_system_info()
print(f"Available engines: {info['available_engines']}")
print(f"Offline capable: {info['offline_capable']}")

# Check audio file
audio_info = stt.get_audio_info("audio.wav")
print(f"Audio details: {audio_info}")
```

## Performance Tips

1. **Short audio**: Keep voice messages under 30 seconds for best results
2. **Good quality**: Use microphone close to mouth, reduce background noise
3. **WAV format**: Convert to WAV 16kHz mono before processing
4. **Engine selection**: 
   - **Google**: Best accuracy, requires internet
   - **Sphinx**: Offline, slower, lower accuracy
5. **Batch processing**: Process multiple files sequentially

## Integration Examples

### With OpenClaw Chat
```python
# When receiving a voice message in OpenClaw
def handle_voice_message(audio_path):
    stt = MacSpeechToText()
    result = stt.process_voice_message(audio_path)
    
    if result["success"]:
        # Send transcription to AI for processing
        ai_response = openclaw.process_message(result["transcribed_text"])
        
        # Convert AI response to speech
        speaker = MacSpeaker()
        speaker.speak(ai_response)
        
        return ai_response
```

### Real-time Transcription
```python
# Basic real-time transcription example
import pyaudio
import wave
from mac_speech_to_text import MacSpeechToText

def record_and_transcribe(duration=5):
    """Record audio and transcribe immediately"""
    # Record audio (simplified example)
    # ... recording code ...
    
    # Save to temporary file
    temp_file = "/tmp/recording.wav"
    
    # Transcribe
    stt = MacSpeechToText()
    result = stt.process_voice_message(temp_file)
    
    return result
```

## License

MIT License - See LICENSE file

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new features
4. Submit a pull request

## Related Projects

- [mac-speaker](https://github.com/VincyHDU/mac-speaker): Text-to-speech skill
- [mac-camera](https://github.com/VincyHDU/mac-camera): Photo/video capture skill
- [OpenClaw](https://github.com/openclaw/openclaw): Main framework
- [ClawHub](https://clawhub.com): Skill marketplace

---

**Complete your voice conversation capabilities!** 🎤 → 📝 → 🤖 → 🔊