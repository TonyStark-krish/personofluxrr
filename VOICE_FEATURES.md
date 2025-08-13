# PersonaFlux - Voice-Enhanced Interactive Storytelling 🎭🔊

PersonaFlux now features advanced voice synthesis capabilities that bring your anime characters to life with natural, customizable voices!

## 🎤 Voice Features

### **Anime Voice Profiles**
- **Cheerful Girl**: Upbeat and energetic female voice
- **Shy Girl**: Soft and gentle female voice  
- **Cool Guy**: Calm and confident male voice
- **Energetic Boy**: Young and enthusiastic male voice
- **Mysterious Voice**: Deep and enigmatic voice
- **Wise Elder**: Mature and thoughtful voice

### **Smart Voice Adaptation**
- **Character-Based Selection**: Automatically chooses voice based on character traits, age, and gender
- **Emotional Responsiveness**: Voice pitch and speed adjust based on emotional context
- **Real-time Customization**: Adjust pitch, speed, and volume on the fly

### **Advanced Voice Controls**
- **Auto-Speak**: Character messages are automatically spoken
- **Voice Queue**: Queue multiple messages for seamless conversation flow
- **Pause/Resume**: Control speech playback
- **Manual Trigger**: Click voice buttons to replay messages

## 🛠️ Technical Implementation

### **Web Speech API Integration**
- Uses browser's built-in Text-to-Speech (completely free!)
- Cross-platform compatibility
- No external API dependencies for voice synthesis

### **Voice Service Architecture**
```typescript
// Automatic voice profile selection
const voiceProfile = voiceService.getVoiceProfileForCharacter(
  character.traits,
  character.age, 
  character.gender
);

// Speak with emotional context
await voiceService.speak(message, voiceProfile);
```

### **Voice Store Management**
- Zustand-based state management
- Queue management for speech
- Real-time voice status tracking

## 🎮 How to Use Voice Features

### **1. Character Creation**
1. Create your character with name, age, and traits
2. Select gender for voice optimization
3. Test voice preview with different profiles
4. The system automatically suggests the best voice match

### **2. Interactive Story**
1. Start your story adventure
2. Use voice controls in the chat interface
3. Enable/disable auto-speak
4. Customize voice settings in real-time
5. Click speaker icons to replay messages

### **3. Voice Customization**
- **Pitch Control**: 0.1 - 2.0 (higher = more high-pitched)
- **Speed Control**: 0.1 - 2.0 (higher = faster speech)
- **Volume Control**: 0.0 - 1.0 (0 = silent, 1 = full volume)

## 🎯 Voice Profiles by Character Type

| Character Traits | Recommended Voice | Pitch | Speed |
|-----------------|-------------------|-------|-------|
| Cheerful, Happy | Cheerful Girl | 1.5 | 1.1 |
| Shy, Quiet | Shy Girl | 1.3 | 0.9 |
| Cool, Confident | Cool Guy | 0.8 | 0.95 |
| Energetic, Active | Energetic Boy | 1.2 | 1.2 |
| Mysterious, Secretive | Mysterious Voice | 0.7 | 0.8 |
| Wise, Intelligent | Wise Elder | 0.9 | 0.85 |

## 🔧 Browser Compatibility

### **Fully Supported**
- Chrome/Chromium (recommended)
- Edge
- Safari (iOS/macOS)
- Firefox (limited voice selection)

### **Voice Quality Notes**
- **Best**: Chrome/Edge with Windows voices
- **Good**: Safari with iOS/macOS voices
- **Basic**: Firefox with basic system voices

## 🎨 Customization Options

### **Environment Variables**
```bash
# Voice feature toggles
NEXT_PUBLIC_ENABLE_VOICE=true
NEXT_PUBLIC_DEFAULT_VOICE_ENABLED=true
NEXT_PUBLIC_AUTO_SPEAK_CHARACTER_MESSAGES=true
```

### **Voice Profile Customization**
```typescript
// Create custom voice profile
const customProfile: VoiceProfile = {
  id: 'custom-voice',
  name: 'My Custom Voice',
  description: 'Personalized voice settings',
  pitch: 1.1,
  rate: 1.0,
  volume: 0.8,
  language: 'en-US',
  gender: 'female',
  personality: 'friendly'
};
```

## 🚀 Performance Features

### **Smart Optimization**
- **Pre-built Response Templates**: Instant responses for common interactions
- **Voice Caching**: Reduces repeated voice initializations
- **Adaptive Quality**: Adjusts based on browser capabilities
- **Memory Management**: Efficient conversation history handling

### **Queue Management**
- Non-blocking speech synthesis
- Intelligent message queuing
- Graceful error handling
- Smooth conversation flow

## 🎭 Emotional Voice Adaptation

The system automatically adjusts voice characteristics based on emotional context:

- **Happy/Excited**: Higher pitch, faster rate
- **Sad/Worried**: Lower pitch, slower rate  
- **Angry**: Much lower pitch, varied rate
- **Mysterious**: Deeper pitch, slower rate
- **Friendly**: Slightly higher pitch, normal rate

## 🔊 Audio Features

### **Speech Enhancement**
- Text preprocessing for natural speech
- Punctuation-based pausing
- Abbreviation expansion
- Emphasis on exclamations

### **Voice Controls UI**
- Visual speaking indicators
- Real-time voice status
- Intuitive control buttons
- Voice profile selection

## 🛡️ Error Handling

- Graceful fallbacks when voice is unavailable
- Clear user feedback for voice issues
- Browser compatibility detection
- Automatic retry mechanisms

## 🎪 Demo Commands

Try these voice-optimized interactions:

1. **"Hello there!"** - Friendly greeting
2. **"I'm excited about this adventure!"** - Energetic response
3. **"I'm worried about what might happen..."** - Concerned tone
4. **"That's absolutely amazing!"** - Happy exclamation
5. **"Something mysterious is happening..."** - Mysterious tone

## 📱 Mobile Support

- iOS Safari: Excellent voice quality
- Android Chrome: Good voice quality  
- Mobile-optimized voice controls
- Touch-friendly interface

## 🎯 Future Enhancements

- **Voice Training**: Learn from user preferences
- **Multi-language Support**: Expand beyond English
- **Voice Effects**: Add reverb, echo, filters
- **Voice Cloning**: Custom voice generation (planned)

---

**Experience PersonaFlux with immersive voice interactions! Your anime characters have never felt more alive! 🎭✨**
