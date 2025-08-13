# PersonaFlux Production Deployment Guide

## 🚀 Deployment Configuration

### Environment Variables Required

```bash
# Authentication
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# AI Services
GEMINI_API_KEY=your_gemini_api_key
NEXT_PUBLIC_GEMINI_API_KEY=your_gemini_api_key

# Application
NEXT_PUBLIC_APP_URL=your_production_url
NODE_ENV=production
```

### Vercel Deployment (Recommended)

1. **Connect Repository**
   ```bash
   # Install Vercel CLI
   npm i -g vercel
   
   # Deploy
   vercel
   ```

2. **Environment Variables Setup**
   - Go to Vercel Dashboard → Project Settings → Environment Variables
   - Add all required environment variables from above
   - Ensure `NODE_ENV` is set to `production`

3. **Build Configuration**
   ```json
   {
     "buildCommand": "npm run build",
     "outputDirectory": ".next",
     "installCommand": "npm install",
     "framework": "nextjs"
   }
   ```

### Alternative Deployments

#### Netlify
```bash
# Build command
npm run build && npm run export

# Publish directory
out
```

#### Docker Deployment
```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000
CMD ["npm", "start"]
```

### Database Setup (Supabase)

1. **Create Tables**
   ```sql
   -- Run the SQL from src/database/gameplay_schema.sql
   ```

2. **Enable Row Level Security**
   ```sql
   ALTER TABLE gameplay_characters ENABLE ROW LEVEL SECURITY;
   ALTER TABLE character_conversations ENABLE ROW LEVEL SECURITY;
   ALTER TABLE character_achievements ENABLE ROW LEVEL SECURITY;
   ALTER TABLE character_quests ENABLE ROW LEVEL SECURITY;
   ```

3. **Setup Policies**
   ```sql
   -- Users can only access their own data
   CREATE POLICY "Users can view own characters" ON gameplay_characters
     FOR SELECT USING (auth.uid() = user_id);
   
   CREATE POLICY "Users can insert own characters" ON gameplay_characters
     FOR INSERT WITH CHECK (auth.uid() = user_id);
   ```

### Performance Optimizations

1. **Image Optimization**
   - All character images are optimized using Next.js Image component
   - WebP format preferred for better compression

2. **Code Splitting**
   - Components are lazy-loaded where appropriate
   - Large services are dynamically imported

3. **Caching Strategy**
   - API responses cached for 5 minutes
   - Static assets cached for 1 year
   - Character data cached in localStorage

### Security Considerations

1. **API Rate Limiting**
   - Implement rate limiting for AI API calls
   - Use Vercel Edge Functions for API protection

2. **Input Validation**
   - All user inputs are validated and sanitized
   - Character data is validated against schema

3. **Authentication**
   - Supabase handles secure authentication
   - JWT tokens are properly validated

### Monitoring & Analytics

1. **Error Tracking**
   ```javascript
   // Add Sentry or similar
   import * as Sentry from "@sentry/nextjs";
   
   Sentry.init({
     dsn: process.env.SENTRY_DSN,
   });
   ```

2. **Performance Monitoring**
   - Use Vercel Analytics
   - Monitor Core Web Vitals
   - Track character interaction metrics

3. **Usage Analytics**
   - Track character creation rates
   - Monitor TTS usage
   - Analyze conversation patterns

### Scaling Considerations

1. **Database Scaling**
   - Supabase automatically scales
   - Consider read replicas for high traffic

2. **AI API Scaling**
   - Implement request queuing for Gemini API
   - Use multiple API keys for higher limits

3. **Static Asset Delivery**
   - Use CDN for character images
   - Optimize audio files for TTS

### Post-Deployment Checklist

- [ ] All environment variables configured
- [ ] Database tables created and policies set
- [ ] Authentication working (Google/GitHub OAuth)
- [ ] Character creation and customization functional
- [ ] TTS and voice features working
- [ ] Character animations and movements smooth
- [ ] Demo page accessible and functional
- [ ] Mobile responsiveness verified
- [ ] Error tracking configured
- [ ] Performance monitoring active

### Troubleshooting

1. **TTS Not Working**
   - Check browser compatibility
   - Verify HTTPS connection (required for speech APIs)
   - Ensure microphone permissions granted

2. **Character Images Not Loading**
   - Verify image paths are correct
   - Check Next.js Image component configuration
   - Ensure images are properly optimized

3. **AI Responses Failing**
   - Verify Gemini API key is valid
   - Check API rate limits
   - Monitor API usage in Google Cloud Console

4. **Database Connection Issues**
   - Verify Supabase URL and keys
   - Check row level security policies
   - Ensure user authentication is working

### Cost Optimization

1. **Gemini API Usage**
   - Implement response caching
   - Use shorter prompts where possible
   - Monitor token usage

2. **Supabase Usage**
   - Optimize database queries
   - Use connection pooling
   - Monitor storage usage

3. **Vercel/Hosting**
   - Optimize bundle size
   - Use Edge Functions sparingly
   - Monitor bandwidth usage

---

## 🎯 Production-Ready Features

✅ **Core Features**
- Character creation and customization
- Real-time TTS with emotion modulation
- Interactive character animations
- Voice input/output capabilities
- AI-powered conversations
- Responsive design

✅ **Technical Features**
- TypeScript for type safety
- Next.js 15 with Turbopack for fast builds
- Supabase for authentication and database
- Framer Motion for smooth animations
- Comprehensive error handling
- Mobile-responsive design

✅ **Scalability Features**
- Modular component architecture
- Efficient state management
- Optimized API calls
- Performance monitoring ready
- Easy deployment configuration

This PersonaFlux deployment is production-ready with all features working including character movement, speech synthesis with TTS, and scalable architecture!
