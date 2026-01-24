#  MusiclyBit - Online Music Streaming Web Application

##  Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Scripts](#scripts)
- [Component Architecture](#component-architecture)
- [Database Schema](#database-schema)
- [API Integration](#api-integration)
- [State Management](#state-management)
- [Authentication Flow](#authentication-flow)
- [Performance Optimizations](#performance-optimizations)
- [Security Considerations](#security-considerations)
- [Deployment](#deployment)
- [Future Roadmap](#future-roadmap)
- [License](#license)

##  Overview

MusiclyBit is a modern, responsive web application for streaming music with real-time features, user authentication, and a community-driven song request system. The application provides a Spotify-like experience with personalized libraries, favorite management, and social features.

**Live Demo**: [https://openmusiclybit.vercel.app/]
**Repository**: [https://github.com/satyajeetsinghz/musiclybitapp](https://github.com/satyajeetsinghz/musiclybitapp)

##  Features

###  Core Features
- **Music Streaming**: Play, pause, skip, and seek through songs
- **Playlist Management**: Create, edit, and organize playlists
- **Favorite System**: Save albums and tracks to personal library
- **Search & Discovery**: Browse music by albums, artists, and genres
- **Song Requests**: Community-driven song request system with voting
- **Responsive Design**: Fully responsive across mobile, tablet, and desktop

###  User Features
- **Google Authentication**: Secure login via Firebase Auth
- **Personal Library**: User-specific favorites and playlists
- **Profile Management**: User profiles with preferences
- **Real-time Updates**: Live sync of favorites and playlists

###  UI/UX Features
- **Modern Interface**: Clean, dark-themed UI with smooth animations
- **Audio Visualization**: Real-time audio visualization
- **Keyboard Shortcuts**: Comprehensive keyboard controls
- **Media Session API**: Integration with OS media controls
- **Offline Support**: Basic offline functionality with service workers

##  Tech Stack

### Frontend
- **React 19** - UI library with modern features
- **TypeScript** - Type-safe JavaScript
- **Vite 6** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Firebase SDK** - Authentication and real-time database
- **Lucide React** - Icon library
- **React Router DOM 7** - Client-side routing

### Backend & Services
- **Firebase Authentication** - User management
- **Firestore Database** - NoSQL real-time database
- **Spotify Web API** - Music data and search
- **Vercel/Netlify** - Hosting platform

### Development Tools
- **ESLint** - Code quality
- **Prettier** - Code formatting

##  System Architecture

### High-Level Architecture Diagram
<img width="3149" height="1920" alt="mermaid_20260124_353ea2" src="https://github.com/user-attachments/assets/0d5de0b7-1472-432b-b354-b698b70f5d3a" />

### Component Interaction Flow

<img width="4068" height="2781" alt="mermaid_20260124_76ae32" src="https://github.com/user-attachments/assets/6b3c669e-2e64-4bd5-b562-23d8d76a23c1" />


### Data Flow Architecture

<img width="3814" height="1223" alt="mermaid_20260124_8e9df3" src="https://github.com/user-attachments/assets/2fc8a707-0a4c-4300-a4cb-4c4fa58b4255" />


##  Project Structure

```
musiclybit/
├── public/
│   ├── assets/
│   │   ├── player ico/
│   │   └── musics/
│   └── index.html
├── src/
│   ├── assets/
│   │   └── assets.ts          # Static data (albums, songs)
│   ├── components/
│   │   ├── BannerAd.tsx
│   │   ├── Login.tsx
│   │   └── Navbar.tsx
│   ├── context/
│   │   ├── AuthContext.tsx    # Authentication state
│   │   ├── MusicContext.tsx   # Music player state
│   │   ├── SpotifyAPI.ts      # Spotify API integration
│   │   └── SpotifyAuth.ts     # Spotify authentication
│   ├── screens/
│   │   ├── ArtistSidebar.tsx
│   │   ├── MainContent.tsx    # Main dashboard
│   │   ├── MusicPage.tsx
│   │   ├── PodcastsPage.tsx
│   │   ├── Sidebar.tsx
│   │   └── SongRequest.tsx    # Community requests
│   ├── utils/
│   │   └── MusicPlayer.tsx    # Audio player component
│   ├── types.ts               # TypeScript definitions
│   ├── firebaseConfig.ts      # Firebase configuration
│   ├── App.tsx                # Root component
│   ├── App.css
│   ├── index.css
│   ├── main.tsx               # Application entry point
│   └── vite-env.d.ts
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── .eslintrc.js
├── .env.example
└── README.md
```

##  Installation & Setup

### Prerequisites
- Node.js 18+ and npm 9+
- Firebase account and project
- Spotify Developer account (optional, for enhanced features)

### Step-by-Step Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/musiclybit.git
   cd musiclybit
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Firebase**
   - Create a Firebase project at [firebase.google.com](https://firebase.google.com)
   - Enable Authentication (Google provider)
   - Enable Firestore Database
   - Get your Firebase configuration

4. **Set up Spotify API** (Optional)
   - Create a Spotify app at [developer.spotify.com](https://developer.spotify.com)
   - Get Client ID and Client Secret
   - Add `http://localhost:3000` to redirect URIs

5. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Edit `.env.local` with your credentials:
   ```
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   
   # Optional Spotify integration
   VITE_SPOTIFY_CLIENT_ID=your_spotify_client_id
   VITE_SPOTIFY_CLIENT_SECRET=your_spotify_client_secret
   ```

6. **Run the development server**
   ```bash
   npm run dev
   ```

7. **Build for production**
   ```bash
   npm run build
   npm run preview
   ```

## 🔧 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_FIREBASE_API_KEY` | Firebase API key | Yes |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase auth domain | Yes |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID | Yes |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket | Yes |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID | Yes |
| `VITE_FIREBASE_APP_ID` | Firebase app ID | Yes |
| `VITE_SPOTIFY_CLIENT_ID` | Spotify client ID | No |
| `VITE_SPOTIFY_CLIENT_SECRET` | Spotify client secret | No |
| `VITE_APP_URL` | Application URL | No |

##  Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint with auto-fix |
| `npm run type-check` | TypeScript type checking |
| `npm run format` | Format code with Prettier |
| `npm run test` | Run test suite |
| `npm run test:watch` | Run tests in watch mode |
| `npm run analyze` | Analyze bundle size |
| `npm run qa` | Run quality assurance checks |
| `npm run audit` | Security audit |
| `npm run audit:fix` | Fix security issues |

##  Component Architecture

### Component Hierarchy

<img width="4185" height="3143" alt="mermaid_20260124_4d0103" src="https://github.com/user-attachments/assets/a0e87681-798d-4ca0-9900-70bcd6ec2500" />


### Key Components Description

#### 1. **App.tsx** - Root Component
- Manages authentication state
- Controls routing and layout
- Handles global error boundaries
- Provides context providers

#### 2. **MainContent.tsx** - Dashboard
- Primary content area
- Displays albums, top picks, pop central
- Handles album selection and detail views
- Navigation between sections

#### 3. **MusicPlayer.tsx** - Audio Player
- Full-featured audio playback
- Media Session API integration
- Volume and playback controls
- Progress tracking and seeking

#### 4. **SongRequest.tsx** - Community System
- Spotify search integration
- Song request and voting system
- Real-time updates via Firestore
- User management of requests

#### 5. **AuthContext.tsx** - Authentication
- Google OAuth integration
- User state management
- Firestore synchronization
- Session persistence

##  Database Schema

### Firestore Collections Structure

<img width="2299" height="2740" alt="mermaid_20260124_b10246" src="https://github.com/user-attachments/assets/8511b6a4-9c79-496d-9df8-4e3008e140b5" />



### Data Models

#### User Document
```typescript
{
  uid: string;
  email: string;
  displayName?: string;
  photoURL?: string;
  favorites: Album[]; // Embedded array
  createdAt: Timestamp;
  lastLogin: Timestamp;
}
```

#### Song Request Document
```typescript
{
  id: string;
  title: string;
  artist: string;
  imageUrl: string;
  spotifyId: string;
  requestedByUsers: Array<{
    uid: string;
    name: string;
    photoURL: string;
    timestamp: Timestamp;
  }>;
  upvotes: string[]; // User IDs
  upvoteCount: number;
  createdAt: Timestamp;
  updatedAt: Timestamp;
  status: 'pending' | 'approved' | 'rejected';
}
```

##  API Integration

### Spotify API Integration



### API Endpoints Used
- `GET /v1/search` - Search tracks, albums, artists
- `GET /v1/tracks/{id}` - Get track details
- `GET /v1/albums/{id}` - Get album details
- `GET /v1/artists/{id}` - Get artist information

### Firebase Services
- **Authentication**: Google sign-in, session management
- **Firestore**: User data, favorites, song requests
- **Security Rules**: Data access control

##  State Management

### Context Architecture

<img width="3132" height="1999" alt="mermaid_20260124_06de59" src="https://github.com/user-attachments/assets/07d05383-d49e-4424-b9e5-89e8eea3c998" />


### State Flow Diagram

<img width="3374" height="2465" alt="mermaid_20260124_e5a954" src="https://github.com/user-attachments/assets/8c469086-7c9f-4c19-91a8-18b1f05ed513" />


##  Authentication Flow

<img width="3223" height="2623" alt="mermaid_20260124_aebd8d" src="https://github.com/user-attachments/assets/66f59d3f-7ed5-40be-bd50-fe4a4a813bf4" />


##  Performance Optimizations

### Bundle Optimization
```typescript
// vite.config.ts optimization
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom', 'react-router-dom'],
          firebase: ['firebase'],
          ui: ['lucide-react', 'react-icons'],
        }
      }
    }
  }
})
```

### Code Splitting Strategy
- Route-based splitting with React.lazy
- Component-level splitting for heavy UI
- Dynamic imports for third-party libraries

### Caching Strategy
- **Firestore**: Real-time caching with onSnapshot
- **Spotify**: Token caching with expiration
- **Assets**: CDN optimization with cache headers
- **Service Workers**: Offline asset caching

##  Security Considerations

### Current Security Measures
- Firebase security rules implementation
- Environment variable management
- XSS protection with React
- CORS configuration

### Required Improvements
```typescript
// SECURITY TODO LIST
- [ ] Implement backend proxy for Spotify credentials
- [ ] Add rate limiting for API calls
- [ ] Implement CSRF protection
- [ ] Add input sanitization
- [ ] Set up security headers
- [ ] Implement audit logging
```

### Firestore Security Rules
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    match /songRequests/{requestId} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
      allow delete: if request.auth != null && 
                    resource.data.requestedByUsers.hasAny([request.auth.uid]);
    }
  }
}
```

##  Deployment

### Build Process
```bash
# Production build
npm run build

# Analyze bundle
npm run analyze

# Preview locally
npm run preview
```

### Deployment Platforms

#### Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

#### Netlify
```bash
# Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod
```

#### Firebase Hosting
```bash
# Install Firebase CLI
npm i -g firebase-tools

# Build and deploy
npm run build
firebase deploy --only hosting
```

##  Future Roadmap

### Phase 1: Core Enhancements (Current)
- [ ] Backend proxy for Spotify API
- [ ] Advanced playlist management
- [ ] User profile customization
- [ ] Social features (follow, share)

### Phase 2: Advanced Features
- [ ] Offline playback support
- [ ] Audio visualization
- [ ] Podcast integration
- [ ] Live radio stations
- [ ] Lyrics synchronization

### Phase 3: Scale & Monetization
- [ ] Premium subscription model
- [ ] Artist verification
- [ ] Analytics dashboard
- [ ] Mobile app (React Native)
- [ ] Internationalization

### Phase 4: AI & Personalization
- [ ] AI-powered recommendations
- [ ] Mood-based playlists
- [ ] Voice commands
- [ ] Smart playlists
- [ ] Collaborative filtering

##  Contributing

### Development Workflow
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to the branch
5. Open a Pull Request

### Commit Convention
```
feat: new feature
fix: bug fix
docs: documentation
style: formatting
refactor: code restructuring
test: adding tests
chore: maintenance
```

### Code Standards
- Follow TypeScript strict mode
- Use functional components with hooks
- Implement proper error boundaries
- Write comprehensive tests
- Document complex logic

##  License

MIT License - see [LICENSE](LICENSE) file for details.

##  Acknowledgments

- **Spotify** for the Web API
- **Firebase** for backend services
- **React Team** for the amazing library
- **Tailwind CSS** for the utility framework
- **All contributors** who helped shape this project

##  Support

- **Issues**: [GitHub Issues](https://github.com/satyajeetsinghz/musiclybitapp/issues)
- **Email**: satyajeetsingh.in@gmail.com

---

<div align="center">
  <p>© 2026 MusiclyBit. All rights reserved.</p>
</div>

## System Architecture Summary

### Key Design Decisions

1. **Micro-frontend Architecture**: Modular component structure for scalability
2. **Real-time Database**: Firestore for live updates without polling
3. **Progressive Enhancement**: Core functionality works without JavaScript
4. **Offline-first Approach**: Service workers for basic offline support
5. **Security-first**: Firebase security rules and environment variables

### Scalability Considerations

- **Horizontal Scaling**: Stateless frontend, scalable Firebase backend
- **CDN Integration**: Assets served via CDN for global performance
- **Database Indexing**: Firestore composite indexes for complex queries
- **Cache Strategy**: Multi-layer caching for optimal performance

### Monitoring & Observability

- **Error Tracking**: Sentry integration for error monitoring
- **Performance Monitoring**: Web Vitals and custom metrics
- **User Analytics**: Firebase Analytics for user behavior
- **Server Logs**: Cloud logging for backend operations

##  Quick Start for Developers

```bash
# 1. Clone and install
git clone https://github.com/yourusername/musiclybit.git
cd musiclybit
npm install

# 2. Configure environment
cp .env.example .env.local
# Edit .env.local with your credentials

# 3. Run development server
npm run dev

# 4. Open browser
# http://localhost:3000
```

For detailed setup instructions, refer to the [Installation & Setup](#installation--setup) section.

##  Useful Links

- [Live Demo](https://openmusiclybit.vercel.app/)
---

**MusiclyBit** is continuously evolving. Check back regularly for updates and new features!
