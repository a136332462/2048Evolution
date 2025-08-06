# 2048 Game Project Documentation

## Project Overview

This is a modern 2048 game project built with Next.js 15, developed in TypeScript, supporting multiple languages (Chinese, English, Japanese), featuring rich game functionality and beautiful user interface.

**Official Website**: https://www.2048-online.com  
**Technical Support**: support@2048-online.com

## Technology Stack

- **Frontend Framework**: Next.js 15.3.0
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Zustand
- **Internationalization**: next-intl
- **UI Components**: Radix UI + Custom Components
- **Animation**: Framer Motion
- **Sound Effects**: Custom Sound System
- **Data Storage**: LocalStorage + Supabase

## Project Structure

### Core Game Components (`components/game/`)

#### Main Game Components
- **Game2048.tsx**: Main game component, integrating all game features
- **GameBoard.tsx**: Game board component, handling grid rendering and interactions
- **GameTile.tsx**: Game tile component, handling tile display and animations
- **GameControls.tsx**: Game control component (undo, restart, settings)
- **GameStats.tsx**: Game statistics component (score, moves, best score)
- **GameModal.tsx**: Game modal component (win, lose, settings)

#### Theme System
- **ThemeSelector.tsx**: Theme selector component
- **themes/**: Theme-specific game components
  - `FoodThemeGame.tsx`: Food theme game
  - `AnimalThemeGame.tsx`: Animal theme game
  - `MagicThemeGame.tsx`: Magic theme game
  - `PixelThemeGame.tsx`: Pixel theme game
  - `SpaceThemeGame.tsx`: Space theme game

#### Game Modes
- **StoryMode.tsx**: Story mode component
- **StoryLevelGame.tsx**: Story level game component
- **DailyChallenge.tsx**: Daily challenge component

#### Achievement and Collection System
- **AchievementDisplay.tsx**: Achievement display component
- **CollectionDisplay.tsx**: Collection display component
- **LeaderboardAndCollection.tsx**: Leaderboard and collection system component
- **LeaderboardDisplay.tsx**: Leaderboard display component

#### Auxiliary Features
- **SoundControl.tsx**: Sound control component
- **SkillSystem.tsx**: Skill system component
- **SurpriseMechanism.tsx**: Surprise mechanism component
- **GameContainer.tsx**: Game container component
- **GameFAQ.tsx**: Game FAQ component

### Game Pages (`app/[locale]/game/`)

#### Main Game Page
- **page.tsx**: Main game page, including game and collection display

#### Story Mode Pages
- **story/level-1/page.tsx**: Level 1 - Beginner Chef
- **story/level-2/page.tsx**: Level 2 - Animal Friends
- **story/level-3/page.tsx**: Level 3 - Magic Academy
- **story/level-4/page.tsx**: Level 4 - Master Chef
- **story/level-5/page.tsx**: Level 5 - Legendary Beasts

#### Theme Mode Pages
- **theme/food/page.tsx**: Food theme page
- **theme/animal/page.tsx**: Animal theme page
- **theme/magic/page.tsx**: Magic theme page
- **theme/pixel/page.tsx**: Pixel theme page
- **theme/space/page.tsx**: Space theme page

### State Management (`stores/`)

- **gameStore.ts**: Core game state management
- **achievementStore.ts**: Achievement system state management
- **collectionStore.ts**: Collection system state management
- **dailyChallengeStore.ts**: Daily challenge state management

### Core Systems (`lib/`)

- **themeSystem.ts**: Theme system management
- **soundSystem.ts**: Sound system management
- **leaderboardSystem.ts**: Leaderboard system
- **storyMode.ts**: Story mode system

## Game Features

### 1. Core Gameplay
- **Classic 2048 Gameplay**: Slide to merge identical numbers, reach 2048 to win
- **Multiple Grid Sizes**: Support for 3x3 to 10x10 grids
- **Keyboard and Touch Controls**: Support for arrow keys, WASD, and touch swipes
- **Game History**: Support for undo operations, can undo multiple moves

### 2. Theme System
- **5 Beautiful Themes**: Food, Animal, Magic, Pixel, Space
- **Theme Switching**: Real-time theme switching, changing game appearance
- **Theme Unlocking**: Unlock new themes through game progress
- **Theme Collections**: Each theme has unique collection system

### 3. Story Mode
- **5 Story Levels**: Each level has unique storyline and objectives
- **Dialogue System**: Story dialogues at level start and end
- **Star Rating**: Earn 1-3 stars based on performance
- **Progress Saving**: Automatic story mode progress saving

### 4. Daily Challenges
- **Daily Updates**: New challenge objectives every day
- **Multiple Challenge Types**: Reach specific scores, moves, tile values, etc.
- **Reward System**: Complete challenges to earn skill rewards
- **Progress Tracking**: Real-time challenge progress display

### 5. Achievement System
- **Rich Achievements**: Various types of achievements to unlock
- **Progress Statistics**: Game statistics and achievement progress
- **Achievement Notifications**: Real-time notifications for unlocked achievements
- **Achievement Display**: Detailed achievement display interface

### 6. Skill System
- **4 Skills**: Refresh, Freeze, Rotate, Copy
- **Skill Acquisition**: Earn skills through daily challenges and special events
- **Strategic Usage**: Skill usage requires strategic planning
- **Skill Effects**: Each skill has unique effects

### 7. Collection System
- **Theme Collections**: Each theme has unique collectibles
- **Collection Progress**: Display collection completion rate
- **Collection Display**: Detailed collectible display interface
- **Unlock Conditions**: Unlock collectibles through gameplay

### 8. Leaderboard System
- **Score Rankings**: Record and display highest scores
- **Multi-dimensional Statistics**: Average scores, game counts, etc.
- **Data Export**: Support for leaderboard data export
- **Data Import**: Support for leaderboard data import

### 9. Sound System
- **Theme Sound Effects**: Each theme has unique sound effects
- **Sound Control**: Adjustable volume and sound on/off
- **Sound Feedback**: Sound effects for moves, merges, victories, etc.

### 10. Multi-language Support
- **Three Languages**: Chinese, English, Japanese
- **Complete Translation**: All game content has complete translations
- **Language Switching**: Real-time game language switching
- **Localization**: Date, number format localization

## Technical Features

### 1. Performance Optimization
- **React.memo**: Component memoization optimization
- **useCallback/useMemo**: Function and value memoization
- **Virtualization**: Virtualized rendering for large datasets
- **Lazy Loading**: Lazy loading of components and resources

### 2. Responsive Design
- **Mobile First**: Priority adaptation for mobile devices
- **Breakpoint Design**: Multiple breakpoints for different screens
- **Touch Optimization**: Touch device interaction optimization
- **Adaptive Layout**: Self-adaptive layout based on screen size

### 3. Accessibility
- **Keyboard Navigation**: Complete keyboard navigation support
- **Screen Reader**: Screen reader support
- **High Contrast**: High contrast mode support
- **Focus Management**: Proper focus management

### 4. SEO Optimization
- **Metadata**: Complete page metadata
- **Structured Data**: JSON-LD structured data
- **Multi-language SEO**: Multi-language SEO support
- **Performance Metrics**: Optimized Core Web Vitals

### 5. Data Persistence
- **LocalStorage**: Local data storage
- **Supabase**: Cloud data synchronization
- **Data Backup**: Support for data export backup
- **Data Recovery**: Support for data import recovery

## Development Guide

### Environment Requirements
- Node.js 18+
- pnpm 8+
- TypeScript 5+

### Installation and Running
```bash
# Install dependencies
pnpm install

# Development mode
pnpm dev

# Build project
pnpm build

# Start production server
pnpm start
```

### Project Configuration
- **next.config.mjs**: Next.js configuration
- **tailwind.config.ts**: Tailwind CSS configuration
- **tsconfig.json**: TypeScript configuration
- **package.json**: Project dependencies and scripts

### Code Standards
- **ESLint**: Code quality checking
- **Prettier**: Code formatting
- **TypeScript**: Type checking
- **Component Standards**: Unified component development standards

## Deployment Instructions

### Supported Platforms
- **Vercel**: Recommended deployment platform
- **Netlify**: Supported deployment
- **Self-hosted**: Traditional deployment support

### Environment Variables
```env
# Database configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_key

# Other configurations
NEXT_PUBLIC_SITE_URL=your_site_url
```

## Project Highlights

1. **Modern Technology Stack**: Using the latest frontend technologies
2. **Rich Game Content**: Multiple themes and modes
3. **Excellent User Experience**: Smooth animations and interactions
4. **Complete Feature System**: From basic game to advanced features
5. **Internationalization Support**: Complete multi-language support
6. **Extensible Architecture**: Easy to add new features
7. **Performance Optimization**: Excellent performance
8. **Mobile Optimization**: Perfect mobile experience

## Future Plans

1. **More Themes**: Add more game themes
2. **Multiplayer Mode**: Support multiplayer battles
3. **Cloud Sync**: Improve cloud data synchronization
4. **Social Features**: Add social sharing features
5. **AI Opponent**: Add AI battle mode
6. **Achievement Expansion**: More achievement types
7. **Custom Themes**: User custom themes
8. **Tournaments**: Regular game tournaments

---

**Official Website**: https://www.2048-online.com  
**Technical Support**: support@2048-online.com

*This project is licensed under MIT License. Contributions and suggestions are welcome.*
