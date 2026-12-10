# MEchelin Guide

**Crowdsourced local recommendations, ranked by locals instead of algorithms.**

MEchelin Guide is a cross-platform mobile app where residents share the places they love and others discover them on a map. Users can search in plain English ("cheap food in NYC", "romantic bars"), browse by category, and see what locals are upvoting this week.

Built solo at Hack@Brown 2026, where it placed 2nd in the Visa track.

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)

## Features

**Explore**
- Interactive map centered on the user's current location
- Natural-language search powered by OpenAI GPT-4o-mini, with a rule-based fallback (category detection and tag matching) when no API key is configured
- City-aware queries: "coffee in Providence" filters pins to that city
- Tag filters such as Food, Bars, Views, and Hidden Gems

**Share**
- Long-press anywhere on the map to add a recommendation
- AI-suggested tags generated from the pin description
- Text-only pins, so recommendations stay focused on the place

**Trending**
- Leaderboard of the most upvoted pins, filterable by day, week, or month
- Gold, silver, and bronze badges for the top three

**Profile**
- Bookmark pins to visit later
- Select up to five interest tags for personalized recommendations
- Optional payment handles so users can receive tips for good recommendations

## Tech Stack

| Layer | Technology |
|-------|------------|
| Mobile client | React Native, Expo SDK 54, React Navigation |
| Maps and location | react-native-maps, expo-location |
| Backend | Supabase (PostgreSQL with PostGIS, Row Level Security) |
| Authentication | Supabase Auth |
| Search | OpenAI GPT-4o-mini with a local fallback |

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm or yarn
- [Expo Go](https://expo.dev/go) on a physical device, or an iOS/Android simulator
- A [Supabase](https://supabase.com) project
- An OpenAI API key (optional)

### Installation

```bash
git clone https://github.com/MUNDANE-MONDAYS/MEchelin_Guide.git
cd MEchelin_Guide
npm install
npx expo start --tunnel
```

Scan the QR code with Expo Go (Android) or the Camera app (iOS).

### Database Setup

1. Create a new Supabase project.
2. In the SQL Editor, run the files in `sql/` in this order:
   1. `complete-setup.sql` (tables, functions, triggers)
   2. `fix-all-issues.sql` (Row Level Security policies)
   3. `preferences-trending.sql` (preferences and trending features)
   4. `providence-seed-data.sql` (25 sample locations in Providence, RI)
3. Under **Authentication > Providers > Email**, disable "Confirm email" for local development.
4. Copy the project URL and anon key from **Settings > API**.

### Configuration

Set your Supabase credentials in `src/lib/supabase.js`:

```javascript
const supabaseUrl = 'https://your-project.supabase.co';
const supabaseAnonKey = 'your-anon-key';
```

To enable AI search, set your key in `src/lib/ai.js`. Without it, the app falls back to local category and tag matching.

Do not commit real keys. Use a local, untracked configuration for development.

## Architecture

```
App.js                  Navigation and providers
app.json                Expo configuration
src/
  components/           Pin creation, search bar, pin details, preferences, trending
  hooks/                Auth context and Explore/Share mode context
  lib/                  Supabase client, AI search, theme constants
  screens/              Map, Trending, Profile, Auth
sql/                    Schema, security policies, feature migrations, seed data
```

### Data Model

| Table | Purpose |
|-------|---------|
| `profiles` | User profiles and interest preferences |
| `pins` | Recommendations stored with PostGIS geometry |
| `votes` | Upvotes and downvotes per pin |
| `saved_pins` | User bookmarks |
| `tips` | Tip records between users |

Server-side functions keep the client thin:

| Function | Purpose |
|----------|---------|
| `get_pins_with_votes()` | Returns pins with aggregated vote counts |
| `get_trending_pins(days, limit)` | Ranks pins by votes in a recent window |
| `get_recommendations_for_user(user_id)` | Personalized suggestions from saved interests |
| `handle_new_user()` | Creates a profile automatically on sign-up |

## Search

The search bar maps plain-language queries to filters.

| Query | Result |
|-------|--------|
| `cheap food` | Pins tagged `restaurant` and `cheap` |
| `bars in NYC` | Bars within New York City |
| `romantic date spots` | Pins tagged `romantic` |
| `hidden gems providence` | Hidden-gem pins in Providence |

City detection currently covers New York City, Providence, Boston, Los Angeles, Chicago, and San Francisco, including common aliases such as NYC, PVD, and SF.

## Theming

The retro pixel-art theme (beveled controls, window frames, no rounded corners) is defined in `src/lib/constants.js`.

```javascript
export const COLORS = {
  background: '#D4E4F7',
  surface: '#FFF8E7',
  titleBar: '#7BC9FF',
  primary: '#FF6B6B',
  text: '#5D4E37',
};
```

## Contributing

Issues and pull requests are welcome. Fork the repository, create a feature branch, and open a pull request with a clear description of the change.

## Author

Ji Yoo Park. Built at Hack@Brown 2026.
