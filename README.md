# Nutriheros

Nutriheros is a child-friendly mobile nutrition application designed to help children aged 7-12 build healthier eating habits through food scanning, personalised recommendations, educational stories, and small daily challenges. The app turns nutrition guidance into a playful superhero-themed experience so children can learn what foods support goals such as stronger muscles, better focus, good mood, clear vision, and overall wellbeing.

The project includes an Expo React Native mobile app and a FastAPI backend. The mobile app provides the user interface, profile management, camera-based food scanning flow, goal-based food recommendations, stories, and mini-games. The backend supports food image analysis, nutrition assessment, healthier alternative suggestions, daily challenge data, and integration with a PostgreSQL food catalogue.

## Key Features

- **Food scanning**: Children can scan a food item using the device camera and receive a child-friendly health assessment.
- **Healthier alternatives**: The app suggests healthier food swaps when a scanned food is less suitable.
- **Personalised profile**: Users can create a profile with age, avatar, food likes/dislikes, and foods they cannot eat.
- **Goal-based recommendations**: Food suggestions are organised around child-friendly health goals such as strength, growth, vision, focus, immunity, and mood.
- **Stories and food facts**: Educational story screens and food facts help explain healthy eating in a simple way.
- **Hero World activities**: Includes daily healthy challenges and the Meal Maker mini-game to encourage repeated engagement.
- **Backend nutrition support**: The FastAPI service provides scan analysis, daily challenges, caching, and food catalogue data.

## Tech Stack

### Mobile App

- Expo
- React Native
- TypeScript
- Expo Router
- AsyncStorage
- Expo Camera

### Backend

- FastAPI
- PostgreSQL
- SQLAlchemy
- OpenAI+Qwen integration
- Uvicorn

## Project Structure

```text
.
|-- app/                    # Expo Router screens and app navigation
|-- components/             # Reusable UI components and feature components
|-- services/               # Frontend API, profile, game, story, and challenge services
|-- assets/                 # Images, fonts, and other static assets
|-- nutri-health-api/       # FastAPI backend service
|-- tests/                  # Test documentation and reports
|-- DATA_DICTIONARY.md      # Database and data model documentation
`-- README.md               # Project overview and setup guide
```

## Getting Started

### Prerequisites

- Node.js and npm
- Expo CLI or `npx expo`
- Python 3.11+ for the backend
- PostgreSQL for backend data storage
- OpenAI+Qwen keys for image analysis

### Run the Mobile App

1. Install dependencies:
   
   ```bash
   npm install
   ```

2. Start the Expo development server:
   
   ```bash
   npx expo start
   ```

3. Open the app using one of the Expo options:
   
   - Android emulator
   - iOS simulator
   - Expo Go
   - Web preview

### Run the Backend API

1. Go to the backend folder:
   
   ```bash
   cd nutri-health-api
   ```

2. Create and activate a virtual environment:
   
   ```bash
   python -m venv venv
   ```
   
   On Windows:
   
   ```bash
   venv\Scripts\activate
   ```
   
   On macOS/Linux:
   
   ```bash
   source venv/bin/activate
   ```

3. Install backend dependencies:
   
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file based on `.env.example` and configure:
   
   ```text
   DATABASE_URL=your_postgresql_connection_string
   GEMINI_API_KEY=your_gemini_api_key
   ```

5. Start the API server:
   
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```

6. Open the API documentation:
   
   - Swagger UI: `http://localhost:8000/docs`
   - ReDoc: `http://localhost:8000/redoc`

## Useful Commands

```bash
npm run start      # Start the Expo app
npm run android    # Run on Android
npm run ios        # Run on iOS
npm run web        # Run web preview
npm run lint       # Run Expo linting
```

## Documentation

- [Backend README](nutri-health-api/README.md)
- [Data Dictionary](DATA_DICTIONARY.md)
- [Seed Workflow](nutri-health-api/data/README-seed-workflow.md)
- [Pair Programming Document](PAIR_PROGRAMMING.md)

## Project Purpose

Nutriheros aims to make nutrition education more approachable for children by combining practical food analysis with playful learning. Instead of presenting nutrition as complex medical information, the app uses simple language, visual feedback, goals, rewards, and interactive activities to help children understand food choices and develop healthier habits over time.

---

## 14.0 Troubleshooting for Developers

This section provides technical troubleshooting steps for common development issues.

### 14.1 Checking Backend Logs

**Local Development:**
```bash
# Run with verbose logging
cd nutri-health-api
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload --log-level debug
```

**Production (Render.com):**
- Navigate to your service dashboard on Render.com
- Click the "Logs" tab to view real-time logs
- Use the "Download Logs" option for historical analysis

**Key Log Locations:**
- Authentication events: Look for `auth.py` log entries
- Database operations: Check SQLAlchemy connection logs
- API requests: FastAPI access logs show all incoming requests
- AI service: Gemini API calls and responses are logged in `gemini.py`

### 14.2 Verifying Database Connection

**PostgreSQL Connection Check:**
```bash
# Test connection string from command line
psql "$DATABASE_URL"

# Or use Python to test
cd nutri-health-api
python -c "from app.database import engine; print(engine.connect().close())"
```

**Common Issues:**
| Issue | Solution |
|-------|----------|
| Connection refused | Ensure PostgreSQL is running; check host/port |
| Authentication failed | Verify username/password in DATABASE_URL |
| Database doesn't exist | Create database or update connection string |
| SSL errors | Add `?sslmode=require` to connection string |

**Environment Variable Check:**
```bash
# Verify DATABASE_URL is set
echo $DATABASE_URL

# Should look like:
# postgresql://user:password@host:port/dbname
```

### 14.3 Testing API Endpoints

**Using cURL:**
```bash
# Health check
curl http://localhost:8000/health

# Get authentication token
curl -X POST "http://localhost:8000/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=demo&password=demo123"

# Test scan endpoint (with auth)
TOKEN="your_jwt_token_here"
curl -X POST "http://localhost:8000/scan" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@test-image.jpg"

# Get stories list
curl http://localhost:8000/stories \
  -H "Authorization: Bearer $TOKEN"

# Get daily challenge
curl http://localhost:8000/daily-challenge/next
```

**Using Swagger UI:**
1. Start the backend server
2. Open `http://localhost:8000/docs` in browser
3. Click "Authorize" button and enter credentials
4. Test endpoints interactively

**Using Postman:**
- Import OpenAPI spec from `http://localhost:8000/openapi.json`
- Configure Authorization: Bearer Token
- Set up environment variables for base URL and token

### 14.4 Reinstalling Dependencies

**Frontend (React Native/Expo):**
```bash
# Clean install
cd /workspace
rm -rf node_modules package-lock.json
npm cache clean --force
npm install

# If issues persist
npx expo start -c  # Clear Metro bundler cache
```

**Backend (FastAPI/Python):**
```bash
cd nutri-health-api

# Deactivate and recreate virtual environment
deactivate  # if active
rm -rf venv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Reinstall dependencies
pip install --upgrade pip
pip install -r requirements.txt

# Verify installation
pip list | grep -E "fastapi|uvicorn|sqlalchemy|psycopg2"
```

**Common Dependency Issues:**
| Issue | Solution |
|-------|----------|
| psycopg2 installation fails | Install system deps: `apt-get install libpq-dev` |
| Node modules conflict | Delete `node_modules` and reinstall |
| Expo version mismatch | Update Expo: `npm install expo@latest` |
| Python version error | Ensure Python 3.11+ is installed |

### 14.5 Checking Environment Variables

**Required Environment Variables:**

**Backend (.env file in nutri-health-api/):**
```bash
# Database
DATABASE_URL=postgresql://user:password@host:port/dbname

# Authentication
SECRET_KEY=your_generated_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_HOURS=24

# AI Services
GEMINI_API_KEY=your_gemini_api_key

# Optional
CORS_ORIGINS=http://localhost:8081,http://localhost:19006
ENVIRONMENT=development
SEED_ON_STARTUP=false
```

**Frontend (services/api.ts):**
```typescript
// Check BACKEND_URL configuration
const BACKEND_URL = 'http://localhost:8000'; // Update for production
```

**Verification Commands:**
```bash
# Check if .env file exists
ls -la nutri-health-api/.env

# View environment variables (without exposing secrets)
cd nutri-health-api
python -c "import os; print('DATABASE_URL:', 'SET' if os.getenv('DATABASE_URL') else 'MISSING')"
python -c "import os; print('GEMINI_API_KEY:', 'SET' if os.getenv('GEMINI_API_KEY') else 'MISSING')"
python -c "import os; print('SECRET_KEY:', 'SET' if os.getenv('SECRET_KEY') else 'MISSING')"
```

**Common Environment Issues:**
| Issue | Symptoms | Solution |
|-------|----------|----------|
| Missing DATABASE_URL | Database connection errors | Add to .env file |
| Invalid SECRET_KEY | JWT token generation fails | Generate new 256-bit key |
| Wrong GEMINI_API_KEY | AI responses fail | Verify key in Google AI Studio |
| CORS misconfiguration | Frontend can't reach backend | Update CORS_ORIGINS |

### 14.6 Additional Debugging Tools

**Python Debugging:**
```bash
# Install debugging tools
pip install pdbpp ipython

# Run with Python debugger
python -m pdb -m uvicorn app.main:app
```

**Network Debugging:**
```bash
# Check if backend is listening
netstat -tlnp | grep 8000

# Test connectivity
curl -v http://localhost:8000/health
```

**Database Debugging:**
```bash
# Connect to PostgreSQL and inspect tables
psql "$DATABASE_URL" -c "\dt"  # List tables
psql "$DATABASE_URL" -c "SELECT COUNT(*) FROM scan_cache;"  # Check cache
```

---

## 15.0 Known Bugs / Limitations

This section documents unresolved issues, technical limitations, and known constraints in the current implementation.

### 15.1 Unresolved Issues

#### Frontend Issues
1. **Story Carousel Display**
   - Cover images may not resize correctly in carousel cards
   - Story titles can be truncated when exceeding one line
   - Back navigation from story viewer should return to story list, not exit stories section

2. **Audio Playback**
   - Audio may not stop automatically when navigating away from story viewer via certain paths
   - Background audio playback not supported on iOS without additional configuration

3. **Image Loading**
   - Large food images may cause slow loading times on slower connections
   - No image caching implemented on frontend (relies on backend cache only)

#### Backend Issues
1. **AI Response Accuracy**
   - Food recognition accuracy depends on image quality and lighting conditions
   - Nutritional estimates may vary from actual product values
   - Halal detection is heuristic-based and requires manual verification

2. **Cache Management**
   - Cache cleanup runs on demand; no automatic scheduled cleanup
   - Cache TTL is fixed at 1 day; no adaptive expiration based on usage patterns

### 15.2 Technical Limitations

#### Authentication System
- **Single User Only**: Currently supports only one hardcoded user (`demo`/`demo123`)
- **No User Registration**: No endpoint for creating new user accounts
- **No Logout Functionality**: Users cannot explicitly logout; tokens expire after 24 hours
- **No Role-Based Access**: All authenticated users have full system access
- **No Token Refresh**: No separate refresh token mechanism; full re-authentication required

#### Database
- **Auto-Migration Only**: Uses SQLAlchemy `create_all()` on startup; no schema versioning
- **No Data Backup**: No automated backup mechanism for local development databases
- **Limited Indexing**: Only primary indexes implemented; query optimization limited

#### AI Integration
- **Provider Lock-in**: Tightly coupled with Google Gemini API
- **Rate Limiting**: Subject to Gemini API quota limits (requests per minute/day)
- **No Offline Mode**: Requires internet connection for all food scanning
- **Response Variability**: AI responses may vary between identical requests

#### Storage
- **Local File Storage**: Stories and assets stored locally; not S3-ready in practice
- **No CDN**: No content delivery network for static assets
- **File Size Limits**: Images limited to 5MB; may exclude high-resolution photos

### 15.3 AI Accuracy Limitations

#### Food Recognition
- **Accuracy Range**: ~85-95% for common foods; lower for regional/discontinued items
- **Lighting Dependency**: Performance degrades in poor lighting conditions
- **Angle Sensitivity**: Top-down angles work best; side angles may reduce accuracy
- **Packaged Foods**: Barcode-based lookup more reliable than image recognition

#### Nutritional Analysis
- **Estimation Based**: Values are estimates, not laboratory measurements
- **Serving Size Assumptions**: Assumes standard serving sizes; may not match actual portions
- **Brand Variations**: May not account for brand-specific formulations
- **Preparation Methods**: Cannot detect cooking methods (fried vs. baked, etc.)

#### Health Assessments
- **General Guidance Only**: Not medical advice; should not replace professional consultation
- **Age Appropriateness**: Tailored for children 7-12; may not suit other age groups
- **Cultural Bias**: Training data may have Western/Asian bias; less accurate for other cuisines

### 15.4 Performance Issues

#### Mobile App
- **Initial Load Time**: First launch may take 5-10 seconds due to asset loading
- **Memory Usage**: Image-heavy screens may consume significant memory on older devices
- **Animation Performance**: Complex animations may stutter on low-end devices

#### Backend API
- **Cold Start**: Serverless deployment may have 2-5 second cold start latency
- **Concurrent Requests**: Default configuration handles ~50 concurrent requests; may need tuning for higher loads
- **Database Queries**: No query result caching beyond scan cache; repeated queries hit database

#### Network
- **API Response Time**: Typical response time 500ms-2s depending on AI processing
- **Large Payloads**: Story images and audio files may cause slow loading on 3G networks

### 15.5 Features Not Fully Implemented

#### User Management
- [ ] Multi-user support with individual profiles
- [ ] Parent-child account linking
- [ ] Password reset functionality
- [ ] Account deletion with data export

#### Content Management
- [ ] Admin interface for story upload/management
- [ ] Dynamic food catalog updates
- [ ] User-generated content (reviews, ratings)
- [ ] Localization for multiple languages

#### Gamification
- [ ] Social features (friend challenges, leaderboards)
- [ ] Achievement system beyond basic points
- [ ] Seasonal/holiday themed challenges
- [ ] Mascot interaction and progression

#### Analytics
- [ ] User behavior tracking
- [ ] Nutrition trend analysis
- [ ] Progress reports for parents
- [ ] A/B testing framework

#### Advanced Features
- [ ] Offline mode with local AI processing
- [ ] Augmented reality food visualization
- [ ] Voice input for food logging
- [ ] Integration with wearable devices
- [ ] Meal planning and grocery lists

### 15.6 Deployment Limitations

#### Render.com Free Tier
- **Uptime**: Service may sleep after 15 minutes of inactivity
- **Bandwidth**: Limited to 100GB/month
- **Database**: Free PostgreSQL limited to 1GB storage
- **Build Minutes**: 500 build minutes/month limit

#### Mobile App Distribution
- **TestFlight/Play Console**: Requires developer accounts for beta distribution
- **App Store Approval**: Must comply with app store guidelines for children's apps
- **Platform Coverage**: Currently optimized for Android; iOS testing limited

---

## Appendix

For more detailed information, refer to:
- [Backend README](nutri-health-api/README.md)
- [Data Dictionary](DATA_DICTIONARY.md)
- [Authentication Implementation](memory-bank/authentication-system/implementation-completed.md)
- [Stories Implementation](memory-bank/stories-implementation/implementation-completed.md)
- [User Profile Implementation](memory-bank/user-profile/implementation-completed.md)
