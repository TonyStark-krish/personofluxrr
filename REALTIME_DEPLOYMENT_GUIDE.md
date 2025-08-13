# PersonaFlux Real-Time Chat System - Deployment Guide

## Overview

This is a complete real-time chat system with AI character integration, built for professional scale deployment. The system includes real-time messaging, user presence tracking, character interactions, and text-to-speech capabilities.

## Architecture

- **Frontend**: Next.js 15.4.6 with TypeScript and TailwindCSS
- **Database**: Supabase (PostgreSQL) with real-time subscriptions
- **AI Integration**: Google Gemini AI for character responses
- **Voice**: Web Speech API for text-to-speech
- **Animations**: Framer Motion for smooth UI interactions

## Features

### ✅ Real-Time Database
- Live message synchronization across all connected users
- User presence tracking and online status
- Real-time statistics updates
- Session management and analytics
- Row-level security (RLS) for data protection

### ✅ AI Character System
- Character creation and customization
- Personality-driven responses using Google Gemini AI
- Emotion tracking and context-aware conversations
- Voice configuration and TTS integration
- Character stats and progression system

### ✅ Professional Scale Features
- Optimized database schema with proper indexing
- Real-time subscriptions with WebSocket connections
- Error handling and connection resilience
- Performance monitoring and analytics
- Scalable architecture for multiple users

## Setup Instructions

### 1. Environment Configuration

Create a `.env.local` file with the following variables:

```bash
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Google Gemini AI
GOOGLE_API_KEY=your_google_api_key

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 2. Database Setup

1. Create a new Supabase project at [supabase.com](https://supabase.com)
2. Run the SQL schema from `src/database/simplified_schema.sql` in your Supabase SQL editor
3. Enable real-time features for the following tables:
   - `users`
   - `characters`
   - `conversations`
   - `messages`
   - `user_presence`

### 3. Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

### 4. Production Deployment

For production deployment on Vercel:

1. Connect your GitHub repository to Vercel
2. Add environment variables in Vercel dashboard
3. Deploy the application

```bash
# Build for production
npm run build

# Start production server
npm start
```

## Database Schema

### Core Tables

1. **users** - User accounts with preferences and authentication
2. **characters** - AI characters with personality and voice settings
3. **conversations** - Chat conversations between users and characters
4. **messages** - Individual messages with metadata and emotion tracking
5. **user_presence** - Real-time user presence and online status
6. **user_sessions** - Session tracking and analytics

### Key Features

- **Real-time triggers**: Automatic notifications for new messages and presence updates
- **RLS policies**: Secure data access based on user authentication
- **Optimized indexes**: Fast queries for large-scale operations
- **Analytics functions**: Built-in statistics and reporting capabilities

## API Endpoints

### Real-Time Service (`realtimeDBService.ts`)

- `createUser(userData)` - Create new user account
- `updateUser(userId, updates)` - Update user information
- `createCharacter(characterData)` - Create AI character
- `updateCharacter(characterId, updates)` - Update character settings
- `createConversation(userId, characterId)` - Start new conversation
- `sendMessage(conversationId, content, senderId)` - Send message
- `subscribeToMessages(conversationId, callback)` - Real-time message updates
- `subscribeToPresence(callback)` - User presence tracking
- `getStats()` - System statistics and analytics

## Component Usage

### InteractiveChat Component

```tsx
import InteractiveChat from '@/components/InteractiveChat';

<InteractiveChat
  userId="user-id"
  characterId="character-id"
  className="h-96"
  onMessageSent={(message) => console.log('Sent:', message)}
  onCharacterResponse={(response) => console.log('Response:', response)}
/>
```

### Key Props

- `userId`: Current user identifier
- `characterId`: AI character to chat with
- `className`: Optional CSS classes
- `onMessageSent`: Callback for user messages
- `onCharacterResponse`: Callback for character responses

## Performance Optimization

### Database Optimizations

- **Indexes**: Optimized indexes for frequently queried columns
- **Connection pooling**: Efficient database connection management
- **Query optimization**: Minimized database calls with batching
- **Real-time subscriptions**: Selective subscriptions to reduce overhead

### Frontend Optimizations

- **Code splitting**: Lazy loading of components
- **Memoization**: React.memo for performance-critical components
- **Debouncing**: Input debouncing for search and typing indicators
- **Virtual scrolling**: For large message lists

## Monitoring and Analytics

### Built-in Analytics

- Real-time user count and presence tracking
- Message volume and conversation statistics
- Character interaction metrics
- System performance monitoring

### Custom Analytics

```typescript
// Get system statistics
const stats = await realtimeDB.getStats();
console.log('Total users:', stats.totalUsers);
console.log('Online users:', stats.onlineUsers);
console.log('Total messages:', stats.totalMessages);
```

## Security Features

### Row-Level Security (RLS)

- Users can only access their own data
- Characters are linked to their creators
- Messages are scoped to conversation participants
- Presence data is publicly readable but privately writable

### Data Validation

- Input sanitization and validation
- Rate limiting for API calls
- Authentication required for all operations
- Secure environment variable handling

## Troubleshooting

### Common Issues

1. **Real-time not working**: Check Supabase real-time settings and enable for all tables
2. **AI responses not generating**: Verify Google API key and rate limits
3. **TTS not working**: Ensure HTTPS for Web Speech API in production
4. **Database connection issues**: Check Supabase connection limits and RLS policies

### Debug Mode

Enable debug logging by setting:

```typescript
// In development
const DEBUG = process.env.NODE_ENV === 'development';
```

## Scaling Considerations

### Database Scaling

- **Connection pooling**: Use Supabase connection pooling for high traffic
- **Read replicas**: Consider read replicas for analytics queries
- **Partitioning**: Partition large tables by date for better performance
- **Archiving**: Archive old messages to maintain performance

### Application Scaling

- **Horizontal scaling**: Deploy multiple instances behind a load balancer
- **CDN**: Use CDN for static assets and media files
- **Caching**: Implement Redis for session and frequently accessed data
- **Background jobs**: Use queue system for heavy processing

## Support and Maintenance

### Regular Maintenance

- Monitor database performance and query patterns
- Update dependencies regularly for security patches
- Review and optimize RLS policies
- Clean up old sessions and archived data

### Backup Strategy

- **Automated backups**: Supabase provides automatic daily backups
- **Point-in-time recovery**: Available for Pro plans
- **Data export**: Regular exports for disaster recovery
- **Environment parity**: Maintain staging environment for testing

## Demo and Testing

Access the live demo at `/demo` to test all features:

- Real-time messaging with character Alex
- Live statistics dashboard
- Presence tracking and online status
- TTS and voice interactions
- Professional-scale real-time database operations

The system is now ready for production deployment with all professional-scale features implemented and tested.
