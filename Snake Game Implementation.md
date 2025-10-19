# Claude Code: Worldcoin Mini App - Snake Game Implementation

## Project Overview
Create a fully functional, mobile-responsive "Snake" game as a Worldcoin Mini App using React 19.0.0, Next.js 15.2.3, World ID Kit, and Mini Kit. The game should be production-ready with exceptional UI/UX, themed design, smooth animations, and complete documentation.

## Phase 1: Codebase Analysis & Setup

### 1.1 Initialize Project
```bash
npx @worldcoin/create-mini-app@latest snake-game-mini-app
```

### 1.2 Analyze Existing Structure
Please thoroughly analyze the generated codebase and document:
- Project structure and file organization
- Existing configurations (Next.js, TypeScript, Tailwind, etc.)
- Default World ID Kit and Mini Kit implementations
- API routes and their purposes
- Environment variables and configuration requirements
- Build and deployment scripts

### 1.3 Review Integration Documentation
Carefully review and summarize key implementation patterns from:
- **Mini App Setup**: https://docs.world.org/mini-apps/quick-start/installing
- **MCP Documentation**: https://docs.world.org/mcp
- **World ID Integration**: https://docs.world.org/world-id/id/getting-started

Document:
- Authentication flow with World ID
- Mini Kit payment integration patterns
- Best practices for Mini App development
- Security considerations

## Phase 2: Snake Game Core Implementation

### 2.1 Game Mechanics Requirements

Implement the classic Snake game with these specifications:

**Movement System**
- Continuous movement in current direction
- Grid-based movement (suggest 20x20 or 30x30 tiles, optimize for mobile)
- Directional controls: up, down, left, right
- Prevent 180-degree reversals (can't move directly opposite)
- Input buffering to prevent missed keypresses

**Growth & Food System**
- Random food spawn positions
- Snake grows by one segment per food consumption
- Immediate new food spawn after consumption
- Visual distinction between head, body, and food

**Collision Detection**
- Wall/boundary collision = game over
- Self-collision (body) = game over
- Precise grid-based collision logic

**Scoring System**
- Points per food item collected
- Score multiplier for consecutive collections
- High score persistence (localStorage or backend)
- Display current score and high score

**Difficulty Progression**
- Gradual speed increase as score grows
- Optional: Add obstacles or shrinking play area
- Balanced difficulty curve for mobile play

**Data Structures**
- Snake body: Array of coordinate objects `[{x, y}, {x, y}, ...]`
- Head position at array start (index 0)
- Game state management with React hooks or context
- Fixed time step game loop (100-200ms initial, decreasing)

### 2.2 Technical Implementation Details

**Game Loop**
- Use `requestAnimationFrame` or `setInterval` for game ticks
- Separate render cycle from game logic
- Pause/resume functionality
- Game state: 'ready', 'playing', 'paused', 'gameOver'

**Input Handling**
- Touch controls for mobile (swipe gestures)
- Keyboard controls for desktop (arrow keys or WASD)
- On-screen directional buttons for mobile
- Input queue to handle rapid direction changes

**Responsive Design**
- Mobile-first approach
- Dynamic grid scaling based on viewport
- Portrait and landscape orientation support
- Touch-friendly controls (minimum 44x44px tap targets)

## Phase 3: UI/UX Design & Theme

### 3.1 Theme & Color Palette

Create a cohesive theme that fits the Snake game aesthetic. Suggest one of these themes or create your own:

**Option 1: Retro Arcade**
- Primary: #00FF00 (Neon Green)
- Secondary: #000000 (Black)
- Accent: #FFFF00 (Yellow)
- Background: #1A1A1A (Dark Gray)

**Option 2: Modern Minimalist**
- Primary: #4ECDC4 (Turquoise)
- Secondary: #FF6B6B (Coral)
- Accent: #FFE66D (Soft Yellow)
- Background: #2C3E50 (Dark Blue-Gray)

**Option 3: Nature/Organic**
- Primary: #27AE60 (Forest Green)
- Secondary: #E74C3C (Apple Red)
- Accent: #F39C12 (Autumn Orange)
- Background: #34495E (Slate)

Document your chosen palette with rationale.

### 3.2 UI Components

Design and implement:

**Game Board**
- Visible grid or seamless tiles
- Clear boundaries
- Smooth rendering (60 FPS target)
- Responsive canvas or grid container

**Snake Visual Design**
- Distinct head design (different color/shape)
- Smooth body segments
- Optional: Gradient along body length
- Clear visual feedback for direction

**Food/Apple Design**
- Eye-catching appearance
- Subtle pulse/glow animation
- Random spawn visual effect

**HUD (Heads-Up Display)**
- Current score (top)
- High score display
- Game controls hint (dismissible)
- Pause button
- Clean, non-intrusive layout

**Modal Screens**
- Welcome screen with instructions
- Game Over screen with final score
- High score celebration
- Pause menu
- Settings panel (if applicable)

**Control Interface (Mobile)**
- Directional pad or swipe area
- Visual feedback on touch
- Haptic feedback (if available)
- Pause button

### 3.3 Animations & Transitions

Implement smooth, purposeful animations:

**Essential Animations**
- Snake movement (smooth tile transitions)
- Food consumption (pop/collect effect)
- Score increment (count-up animation)
- Game over screen transition
- Modal fade in/out

**Enhanced Animations**
- Snake head rotation (faces movement direction)
- Body segment follow animation
- Food spawn animation (scale in)
- Collision flash effect
- Particle effects on food collection
- Pulse animation on high score

**Loading States**
- Page load animation
- World ID verification feedback
- Smooth transitions between game states

Use CSS animations, Framer Motion, or React Spring for smooth 60fps performance.

### 3.4 UI/UX Principles

Ensure the game follows these principles:

**Usability**
- Intuitive controls (no tutorial needed)
- Clear visual hierarchy
- Immediate feedback for all actions
- Error prevention (e.g., can't reverse into self)

**Accessibility**
- Sufficient color contrast (WCAG AA minimum)
- Keyboard navigation support
- Screen reader friendly menus
- Reduced motion option for animations

**Performance**
- Smooth 60 FPS gameplay
- Optimized re-renders
- Minimal bundle size
- Fast initial load (< 3s)

**Mobile UX**
- Touch-optimized controls
- Prevents accidental zoom
- Handles orientation changes
- Works offline (PWA considerations)

**Engagement**
- Clear progression (score)
- Satisfying feedback (animations, sounds optional)
- Quick restart option
- Share high score functionality

## Phase 4: Worldcoin Integration

### 4.1 World ID Integration

Implement World ID authentication:

**User Verification**
- Integrate World ID sign-in flow
- Verify uniqueness (sybil resistance)
- Store verification status
- Display user's World ID verification badge

**Use Cases in Game**
- Gated high score leaderboard (verified users only)
- Unlock special game modes after verification
- Prevent duplicate accounts in competitions
- Daily reward system

### 4.2 Mini Kit Integration

Implement Mini Kit features where applicable:

**Payment Integration** (Optional)
- In-game currency or power-ups
- Leaderboard entry fee competitions
- Cosmetic purchases (snake skins, themes)

**Transaction Handling**
- Clear payment flow
- Transaction confirmation
- Error handling
- Receipt/confirmation screen

### 4.3 Blockchain Features

Consider implementing:
- On-chain high score leaderboard
- NFT achievement system
- Tournament prize distribution
- Token rewards for milestones

## Phase 5: Advanced Features

### 5.1 Game Modes

**Classic Mode**
- Standard Snake rules
- Increasing speed
- Single-player

**Challenge Mode** (Optional)
- Obstacles in the arena
- Time-limited rounds
- Special food types (bonus points, speed boost, slow-mo)

**Multiplayer Mode** (Future Enhancement)
- Local co-op
- Online competitive
- Spectator mode

### 5.2 Progression System

- Achievement badges
- Daily challenges
- Streak tracking
- Level system based on cumulative score

### 5.3 Social Features

- Share score to social media
- Leaderboard (global, friends, verified users)
- Ghost replay of high score runs
- Challenge friends

## Phase 6: Testing & Optimization

### 6.1 Testing Checklist

Test thoroughly across:
- **Devices**: iPhone, Android phones, tablets, desktop
- **Browsers**: Safari (iOS), Chrome (Android), desktop browsers
- **Orientations**: Portrait and landscape
- **Network**: Online and offline scenarios
- **Performance**: Consistent 60 FPS on mid-range devices

### 6.2 Optimization

- Code splitting for faster initial load
- Image optimization
- Lazy loading non-critical components
- Memoization for expensive computations
- Bundle size analysis and reduction

### 6.3 Error Handling

- Graceful degradation
- Network error handling
- World ID integration errors
- Game state recovery after errors
- User-friendly error messages

## Phase 7: Documentation

### 7.1 Technical Documentation

Create comprehensive documentation including:

**README.md**
- Project overview and features
- Installation instructions
- Environment variables setup
- Build and deployment commands
- Tech stack details

**ARCHITECTURE.md**
- System architecture diagram
- Component hierarchy
- State management flow
- Data flow diagrams
- API integration patterns

**GAME_MECHANICS.md**
- Detailed game logic explanation
- Algorithm documentation (collision detection, movement, etc.)
- Difficulty curve calculations
- Scoring system breakdown

**WORLDCOIN_INTEGRATION.md**
- World ID implementation guide
- Mini Kit integration details
- Security considerations
- Transaction flow diagrams
- Testing instructions

**UI_UX_GUIDE.md**
- Design system documentation
- Color palette and usage
- Component library
- Animation specifications
- Responsive breakpoints

**API_DOCUMENTATION.md**
- API endpoints
- Request/response formats
- Authentication requirements
- Error codes and handling

### 7.2 Code Documentation

- Inline comments for complex logic
- JSDoc for all functions and components
- Type definitions (TypeScript)
- Prop documentation
- State machine diagrams

### 7.3 User Documentation

**PLAYING.md** - How to play guide
- Game rules
- Controls reference
- Scoring system
- Tips and strategies
- FAQ

**TROUBLESHOOTING.md**
- Common issues and solutions
- Browser compatibility
- Performance optimization tips
- Contact information

## Deliverables Checklist

### Code Deliverables
- [ ] Fully functional Snake game
- [ ] Mobile-responsive design
- [ ] World ID integration
- [ ] Mini Kit integration (if applicable)
- [ ] Themed UI with color palette
- [ ] Smooth animations throughout
- [ ] High score persistence
- [ ] Error handling and loading states
- [ ] Optimized performance (60 FPS)
- [ ] TypeScript types
- [ ] Unit tests (critical logic)
- [ ] E2E tests (key user flows)

### Documentation Deliverables
- [ ] README.md with setup instructions
- [ ] ARCHITECTURE.md
- [ ] GAME_MECHANICS.md
- [ ] WORLDCOIN_INTEGRATION.md
- [ ] UI_UX_GUIDE.md
- [ ] API_DOCUMENTATION.md
- [ ] PLAYING.md (user guide)
- [ ] TROUBLESHOOTING.md
- [ ] Inline code comments
- [ ] Type documentation

### Design Deliverables
- [ ] Color palette documentation
- [ ] Component design specifications
- [ ] Animation specifications
- [ ] Responsive breakpoint documentation
- [ ] Accessibility compliance report

## Development Workflow

1. **Analyze** the existing template codebase
2. **Document** current implementation and structure
3. **Design** game architecture and UI theme
4. **Implement** core game mechanics
5. **Integrate** Worldcoin features
6. **Polish** UI/UX with animations
7. **Test** across devices and scenarios
8. **Optimize** performance
9. **Document** everything thoroughly
10. **Review** and refine

## Success Criteria

The project is complete when:
- ✅ Game is fully playable on mobile and desktop
- ✅ All game mechanics work flawlessly
- ✅ UI is polished with cohesive theme
- ✅ Animations are smooth (60 FPS)
- ✅ World ID integration is functional
- ✅ Code is well-documented
- ✅ User documentation is clear
- ✅ No critical bugs or performance issues
- ✅ Passes accessibility standards
- ✅ Ready for production deployment

## Additional Notes

- Prioritize mobile experience - most players will be on phones
- Keep bundle size minimal for fast loading
- Test with actual Worldcoin integration early
- Consider progressive enhancement strategy
- Plan for future feature expansion
- Maintain clean, readable code
- Follow Next.js 15 best practices
- Leverage React 19 features where beneficial

---

**Start by analyzing the generated template, then proceed systematically through each phase. Document your progress and decisions throughout development.**