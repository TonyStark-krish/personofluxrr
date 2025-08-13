# PersonaFlux Gameplay System

A comprehensive gameplay enhancement system that transforms your character interactions into an engaging game-like experience with progression, achievements, quests, and relationships.

## 🎮 Features

### Character Progression
- **Level System**: Characters gain experience and level up through interactions
- **Skill Points**: Earned through leveling, used for character enhancement
- **Stats System**: 6 core attributes (Charisma, Intelligence, Empathy, Creativity, Humor, Wisdom)
- **Special Traits**: Unlockable character traits that provide unique abilities

### Quest System
- **Dynamic Quests**: Auto-generated and manually created quests
- **Quest Types**: Conversation, Story, Relationship, Exploration, Achievement quests
- **Progress Tracking**: Real-time quest progression with rewards
- **Difficulty Scaling**: Easy to Expert difficulty levels

### Achievement System
- **Milestone Rewards**: Unlock achievements for various accomplishments
- **Rarity System**: Common to Mythic rarity achievements
- **Categories**: Conversation, Relationship, Quest, Collection, Special, Meta
- **Progress Tracking**: Track progress toward achievements in real-time

### Relationship System
- **Dynamic Relationships**: Build relationships with characters
- **Relationship Types**: Friend, Rival, Mentor, Student, Romantic, Family, Neutral
- **Affection & Trust**: Dual metrics for relationship depth
- **Memorable Moments**: Track significant interactions and their impact

### Inventory System
- **Item Collection**: Collect accessories, consumables, and special items
- **Item Effects**: Items provide stat boosts and unlock special abilities
- **Rarity System**: Common to Legendary item rarities
- **Stackable Items**: Support for consumable item stacking

### Content Unlocking
- **Appearance Options**: Unlock new outfits, hairstyles, and accessories
- **Voice Options**: Unlock new voice types and emotional ranges
- **Animation Options**: Unlock special animations and expressions
- **Special Features**: Unlock advanced gameplay features

## 🏗️ Database Schema

The system extends the basic character table with comprehensive gameplay features:

### Core Tables
- `gameplay_characters` - Enhanced character data with gameplay stats
- `quests` - Quest definitions and templates
- `achievements` - Achievement catalog
- `items` - Item catalog with effects
- `gameplay_sessions` - Session tracking for analytics
- `gameplay_events` - Event system for notifications
- `gameplay_metrics` - Analytics and performance tracking

### Key Features
- **Row Level Security (RLS)** - User data isolation
- **Real-time Subscriptions** - Live updates for character changes
- **Automated Functions** - Experience calculation, level progression
- **Performance Indexes** - Optimized for gameplay queries

## 🚀 Quick Start

### 1. Database Setup

Run the gameplay schema SQL file to set up the database:

```sql
-- Execute the schema file
\i src/database/gameplay_schema.sql
```

### 2. Character Creation

```typescript
import { enhancedCharacterService } from '@/services/enhancedCharacterService';

// Create a new gameplay character
const character = await enhancedCharacterService.createGameplayCharacter({
  name: "Alex",
  personality: "Friendly and curious",
  backstory: "A young adventurer seeking knowledge",
  initial_stats: {
    charisma: 60,
    intelligence: 70
  }
}, userId);
```

### 3. Basic Integration

```typescript
import { useGameplayIntegration } from '@/hooks/useGameplayIntegration';

function CharacterChat({ characterId }) {
  const { 
    character, 
    progression, 
    awardExperience, 
    processConversation 
  } = useGameplayIntegration({ 
    characterId,
    enableRealTimeUpdates: true 
  });

  const handleConversationEnd = async () => {
    await processConversation({
      conversationLength: 120, // seconds
      userSatisfaction: 8.5,   // 1-10 scale
      emotionalTone: 'positive',
      topics: ['friendship', 'adventure']
    });
  };

  return (
    <div>
      <h2>Level {progression?.level} - {character?.character_name}</h2>
      {/* Your chat interface */}
    </div>
  );
}
```

### 4. Progression Dashboard

```typescript
import CharacterProgressionDashboard from '@/components/CharacterProgressionDashboard';

function GameplayPage({ characterId }) {
  return (
    <CharacterProgressionDashboard characterId={characterId} />
  );
}
```

## 📊 Analytics & Metrics

### Gameplay Metrics
- Session duration and frequency
- Progression rates
- User satisfaction trends
- Content exploration rates
- Achievement unlock rates

### Character Development
- Stat progression over time
- Relationship development speed
- Quest completion patterns
- User engagement levels

## 🎯 Quest System

### Creating Custom Quests

```typescript
// Quest definition
const customQuest = {
  id: 'quest_master_conversationalist',
  title: 'Master Conversationalist',
  description: 'Have 50 meaningful conversations',
  type: 'conversation',
  difficulty: 'hard',
  requirements: [
    {
      type: 'conversation_count',
      target: 50,
      description: 'Complete 50 conversations'
    }
  ],
  experience_reward: 500,
  total_progress: 50
};
```

### Quest Progression

```typescript
// Update quest progress
await gameplayService.updateQuestProgress(
  characterId, 
  'quest_master_conversationalist', 
  1
);
```

## 🏆 Achievement System

### Achievement Categories

1. **Conversation Achievements**
   - First conversation
   - Conversation milestones
   - Conversation quality metrics

2. **Relationship Achievements**
   - First friend
   - Relationship milestones
   - Multiple relationships

3. **Progression Achievements**
   - Level milestones
   - Stat achievements
   - Experience milestones

4. **Collection Achievements**
   - Item collection
   - Content unlocking
   - Customization achievements

5. **Special Achievements**
   - Unique interactions
   - Hidden achievements
   - Seasonal achievements

### Custom Achievement Creation

```typescript
const customAchievement = {
  id: 'achievement_social_master',
  name: 'Social Master',
  description: 'Reach max affection with 5 characters',
  category: 'relationship',
  requirements: [
    {
      type: 'relationship_level',
      target: 100,
      description: 'Reach maximum affection with 5 characters'
    }
  ],
  experience_reward: 1000,
  rarity: 'epic'
};
```

## 🔧 Services & APIs

### Enhanced Character Service
- Character creation and management
- Progression tracking
- Migration from basic characters
- Real-time subscriptions

### Gameplay Service
- Experience and leveling
- Quest management
- Achievement checking
- Relationship updates
- Session tracking

### Database Functions
- `increment_playtime()` - Track session time
- `increment_session_count()` - Count sessions
- Experience calculation formulas
- Automated level progression

## 🎨 UI Components

### Character Progression Dashboard
- Overview tab with stats and progression
- Quest management interface
- Achievement gallery
- Relationship tracker
- Inventory management

### Integration Hooks
- `useGameplayIntegration` - Full gameplay features
- `useCharacterProgression` - Lightweight progression display
- `useCharacterActivity` - Recent achievements and events

## 🔒 Security & Privacy

### Row Level Security
- Users can only access their own character data
- Secure event and session tracking
- Protected gameplay metrics

### Data Isolation
- Complete separation of user data
- Secure real-time subscriptions
- Protected analytics aggregation

## 📈 Performance Optimization

### Efficient Queries
- Optimized indexes for gameplay operations
- Minimal data transfer for real-time updates
- Cached progression calculations

### Real-time Features
- Selective subscriptions for reduced overhead
- Batched achievement checking
- Optimized event processing

## 🚀 Advanced Features

### Dynamic Quest Generation
```typescript
// AI-generated quests based on character interactions
const dynamicQuest = await questGeneratorService.createQuest({
  characterId,
  questType: 'conversation',
  difficulty: 'medium',
  personalizedThemes: ['friendship', 'adventure']
});
```

### Relationship AI
```typescript
// Advanced relationship dynamics
await relationshipService.processInteraction({
  characterId,
  targetCharacterId,
  interactionType: 'deep_conversation',
  emotionalContext: 'supportive',
  topicRelevance: 0.8
});
```

### Adaptive Difficulty
```typescript
// Difficulty adjusts based on user performance
await difficultyService.adjustForPlayer({
  userId,
  characterId,
  performanceMetrics: {
    averageSessionLength: 900,
    questCompletionRate: 0.7,
    userSatisfactionScore: 8.2
  }
});
```

## 🎮 Game Mechanics

### Experience Formula
```
nextLevelExp = 100 * (level + 1) ^ 1.5
```

### Stat Growth
- Stats range from 0-100
- Growth through interactions and items
- Milestone rewards at 10-point intervals

### Relationship Dynamics
- Affection: Emotional connection (0-100)
- Trust: Reliability and confidence (0-100)
- Combined determines relationship type

### Item Effects
- Stat boosts (temporary or permanent)
- Conversation unlocks
- Special abilities
- Appearance modifications

## 📚 Best Practices

### Character Integration
1. Always process conversations for experience
2. Check achievements after significant actions
3. Update relationships based on interaction quality
4. Award experience for meaningful interactions

### Performance Tips
1. Use lightweight hooks for simple displays
2. Enable real-time updates only when needed
3. Batch database operations when possible
4. Cache frequently accessed character data

### User Experience
1. Provide visual feedback for progression
2. Celebrate achievements prominently
3. Show clear quest objectives
4. Make relationship progress visible

## 🔮 Future Enhancements

### Planned Features
- [ ] Multiplayer character interactions
- [ ] Seasonal events and limited-time quests
- [ ] Character customization marketplace
- [ ] Advanced AI-driven quest generation
- [ ] Cross-character relationship networks
- [ ] Community challenges and leaderboards

### Extensibility
The system is designed to be modular and extensible:
- Plugin system for custom quest types
- Extensible achievement framework
- Modular stat system
- Flexible event system

## 🤝 Contributing

To contribute to the gameplay system:

1. Follow the existing code patterns
2. Add comprehensive TypeScript types
3. Include proper error handling
4. Update documentation for new features
5. Add tests for critical functionality

## 📝 License

This gameplay system is part of the PersonaFlux project and follows the same licensing terms.

---

*Transform your character interactions into an engaging gameplay experience with PersonaFlux's comprehensive progression system!*
