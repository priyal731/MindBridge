# CreatoAI - Design Document

## How CreatoAI Works (Simple Version)

Think of CreatoAI like a restaurant:
- **Frontend** = The dining area where customers (users) interact
- **Backend** = The kitchen where food (content) is prepared
- **Database** = The pantry where ingredients (data) are stored
- **AI Service** = The chef's special recipes

```
User's Browser (What you see)
         ↓
    Web Server (Handles requests)
         ↓
   Backend Code (Processes everything)
         ↓
    AI Service (Generates content)
         ↓
    Database (Saves your stuff)
```

## Technology Stack (What We'll Build With)

### Frontend (What Users See)
- **React**: Makes the website interactive and fast
- **Tailwind CSS**: Makes it look pretty
- **Axios**: Talks to the backend

Why these? They're popular, well-documented, and student-friendly!

### Backend (Behind the Scenes)
- **Node.js + Express**: Handles all the logic
- **PostgreSQL**: Stores user data and content
- **OpenAI API**: The AI brain that generates content

Why these? Easy to learn, lots of tutorials available!

## Main Parts of the App

### 1. Pages Users Will See

**Dashboard (Home Page)**
- Welcome message
- Big buttons for each feature
- Your recent content
- Upcoming posts from calendar

**Content Generator Page**
- Tabs for each type (Video Ideas, Captions, Scripts, Presentations)
- Simple form to fill out
- Generate button
- Results show up below
- Save, Copy, or Try Again buttons

**Content Library Page**
- All your saved content
- Search bar
- Folders to organize
- Click to view or edit

**Calendar Page**
- Monthly calendar view
- Drag content to schedule
- Set reminders
- Mark as posted

**Profile Page**
- Edit your info
- Change password
- Language settings
- Delete account option

### 2. Backend (Server Side)

The backend has different jobs:

**User Management**
- Sign up new users
- Log in existing users
- Reset passwords
- Keep sessions secure

**Content Management**
- Save generated content
- Organize in folders
- Search and filter
- Export files

**AI Generation**
- Send requests to OpenAI
- Format the AI responses
- Handle errors
- Make sure it's fast

**Calendar Management**
- Save scheduled posts
- Send reminder emails
- Track what's been posted

## Database Design (Where We Store Data)

We'll use PostgreSQL - it's like organized filing cabinets for data.

### Tables We Need:

**Users Table** (Who's using the app)
```
- id (unique number for each user)
- email
- password (encrypted!)
- name
- language preference
- when they joined
```

**Content Table** (All generated content)
```
- id (unique number)
- user_id (who owns it)
- type (video idea, caption, script, etc.)
- title
- the actual content
- tags for organizing
- folder it's in
- is it a favorite?
- when it was created
```

**Folders Table** (For organizing)
```
- id
- user_id
- folder name
- parent folder (for subfolders)
```

**Calendar Table** (Scheduled posts)
```
- id
- user_id
- content_id (what to post)
- scheduled date
- reminder sent?
- actually posted?
- when posted
```

## API Design (How Frontend Talks to Backend)

Think of APIs like a menu at a restaurant - you order (request) and get food (response).

### User APIs
```
POST /api/register          → Create new account
POST /api/login             → Log in
POST /api/logout            → Log out
POST /api/forgot-password   → Reset password
```

### Content Generation APIs
```
POST /api/generate/video-ideas      → Get video ideas
POST /api/generate/captions         → Get captions
POST /api/generate/script           → Get script
POST /api/generate/presentation     → Get presentation
```

**Example: Generating Captions**

You send:
```json
{
  "description": "Beach sunset with friends",
  "tone": "casual",
  "language": "en"
}
```

You get back:
```json
{
  "captions": [
    "Golden hour with my favorite people ✨",
    "Beach days are the best days 🌊"
  ],
  "hashtags": [
    "#sunset", "#beach", "#friends", "#summer"
  ]
}
```

### Content Management APIs
```
GET    /api/content           → Get all your content
POST   /api/content           → Save new content
GET    /api/content/:id       → Get specific content
PUT    /api/content/:id       → Update content
DELETE /api/content/:id       → Delete content
GET    /api/content/search    → Search content
```

### Calendar APIs
```
GET    /api/calendar          → Get scheduled posts
POST   /api/calendar          → Schedule new post
PUT    /api/calendar/:id      → Update schedule
DELETE /api/calendar/:id      → Remove from calendar
```

## Design & Colors

### Color Scheme
- **Primary Color**: Purple (#8B5CF6) - for buttons and important stuff
- **Secondary Color**: Blue (#3B82F6) - for links and accents
- **Success**: Green (#10B981) - for success messages
- **Warning**: Orange (#F59E0B) - for warnings
- **Error**: Red (#EF4444) - for errors
- **Background**: White/Light Gray

### Fonts
- Headings: Bold and clear (like Poppins)
- Body text: Easy to read (like Inter)

### Layout
- Clean and simple
- Lots of white space
- Big, clear buttons
- Works on phone, tablet, and computer

## How AI Generation Works

### Talking to the AI

We send the AI specific instructions (called prompts). Here's how:

**For Video Ideas:**
```
"Generate 5 creative video ideas about [topic].
Each idea needs:
- A catchy title
- An attention-grabbing hook
- A brief description
- Estimated video length"
```

**For Captions:**
```
"Create 3 social media captions for: [description]
Tone: [casual/professional/funny]
Include emojis and make it engaging.
Also suggest 15 relevant hashtags."
```

The AI responds, we clean it up, and show it to the user!

### Making It Fast
- Save common requests so we don't ask AI twice
- Show loading animation while waiting
- If AI is slow, tell the user
- Retry if something fails

## Security (Keeping Users Safe)

### Password Security
- Never store actual passwords
- Use encryption (bcrypt)
- Require strong passwords

### Data Protection
- All communication is encrypted (HTTPS)
- Users can only see their own content
- Regular backups
- Can delete account anytime

### Preventing Abuse
- Limit how many requests per minute
- Require login for features
- Block suspicious activity

## File Structure (How to Organize Code)

```
creato-ai/
├── frontend/
│   ├── src/
│   │   ├── components/      (Reusable UI pieces)
│   │   ├── pages/           (Dashboard, Library, etc.)
│   │   ├── services/        (API calls)
│   │   ├── utils/           (Helper functions)
│   │   └── App.js           (Main app file)
│   └── public/              (Images, icons)
│
├── backend/
│   ├── routes/              (API endpoints)
│   ├── controllers/         (Business logic)
│   ├── models/              (Database models)
│   ├── middleware/          (Auth, validation)
│   ├── services/            (AI integration)
│   └── server.js            (Main server file)
│
└── database/
    └── migrations/          (Database setup)
```

## Development Steps

### Phase 1: Basic Setup (Week 1-2)
1. Set up React frontend
2. Set up Node.js backend
3. Connect to PostgreSQL database
4. Create basic login/signup

### Phase 2: Core Features (Week 3-6)
1. Build dashboard
2. Add video ideas generator
3. Add caption generator
4. Add script generator
5. Add presentation generator

### Phase 3: Extra Features (Week 7-10)
1. Build content library
2. Add calendar
3. Add folders and organization
4. Add export functionality

### Phase 4: Polish (Week 11-12)
1. Make it look pretty
2. Fix bugs
3. Test everything
4. Add help/tutorial
5. Deploy to internet

## Testing Plan

### What to Test
- Does signup/login work?
- Does AI generate good content?
- Can users save and organize content?
- Does calendar work?
- Does it work on phones?

### How to Test
- Try it yourself
- Ask friends to try it
- Check for errors in console
- Make sure it's fast

## Deployment (Putting It Online)

### Where to Host
- **Frontend**: Vercel or Netlify (free for students!)
- **Backend**: Heroku or Railway (free tier available)
- **Database**: Supabase or ElephantSQL (free tier)

### Steps to Deploy
1. Push code to GitHub
2. Connect GitHub to hosting service
3. Set up environment variables (API keys, etc.)
4. Deploy!
5. Test the live site

## Cost Estimate (Student Budget)

### Free Tier Options
- Hosting: $0 (Vercel + Railway free tiers)
- Database: $0 (Supabase free tier)
- OpenAI API: ~$5-20/month (depending on usage)
- Domain: ~$10/year (optional)

**Total: $5-20/month to start!**

### Tips to Save Money
- Use free tiers as long as possible
- Cache AI responses to reduce API calls
- Set usage limits
- Start with limited features

## Learning Resources

### For React
- React official docs
- FreeCodeCamp React course
- YouTube tutorials

### For Node.js
- Node.js official docs
- The Odin Project
- YouTube tutorials

### For PostgreSQL
- PostgreSQL tutorial
- SQL basics on W3Schools

### For OpenAI API
- OpenAI documentation
- API quickstart guide

## Common Challenges & Solutions

**Challenge**: AI responses are slow
**Solution**: Show loading animation, cache results

**Challenge**: Running out of API credits
**Solution**: Set usage limits, cache common requests

**Challenge**: Database getting full
**Solution**: Delete old content, compress data

**Challenge**: Users forgetting passwords
**Solution**: Email reset link

**Challenge**: Mobile layout looks bad
**Solution**: Use responsive design, test on phone

## Success Checklist

Before launching, make sure:
- [ ] Users can sign up and log in
- [ ] All generators work
- [ ] Content saves properly
- [ ] Calendar functions work
- [ ] Works on mobile
- [ ] Looks good
- [ ] No major bugs
- [ ] Fast enough (under 5 seconds)
- [ ] Secure (HTTPS, encrypted passwords)
- [ ] Has basic help/tutorial

## Next Steps After Launch

1. Get feedback from users
2. Fix bugs they find
3. Add requested features
4. Improve AI prompts
5. Add more languages
6. Build mobile app (maybe!)

---

Remember: Start simple, test often, and improve gradually. You don't need to build everything at once!
