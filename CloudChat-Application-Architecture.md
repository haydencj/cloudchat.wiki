## Client Routes

### Authentication Routes
```
/login          - Login page
/signup         - User registration page
/logout         - Logout handler
```
Authentication routes may change if we use Auth0.

### Main Application Routes
```
/                    - Dashboard/home (shows recent conversations)
/messages            - Messages overview
/messages/$userId    - Individual conversation view
/profile             - User profile settings
/users               - User directory to find people to message
```

## API Routes (Remix Resource Routes)

### Authentication
```
/api/auth/signup
- POST: Create new user account
  Request: { email, password, name }
  Response: { userId, email, name }

/api/auth/login
- POST: Authenticate user
  Request: { email, password }
  Response: { token, userId, email, name }
```
Again, will be different if use Auth0

### Messages
```
/api/messages
- GET: Fetch user's conversations list
  Response: [{ conversationId, participants, lastMessage, timestamp }]

/api/messages/$conversationId
- GET: Fetch messages for a conversation
  Response: [{ messageId, senderId, content, timestamp }]
- POST: Send new message
  Request: { content }
  Response: { messageId, timestamp }

/api/messages/$conversationId/read
- POST: Mark conversation as read
  Response: { success: true }
```

### Users
```
/api/users
- GET: Search/list users
  Query params: ?search=string
  Response: [{ userId, name, email }]

/api/users/$userId
- GET: Get user profile
  Response: { userId, name, email, joinDate }
```

## Database Schema

```sql
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE conversations (
  id TEXT PRIMARY KEY,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE conversation_participants (
  conversation_id TEXT REFERENCES conversations(id),
  user_id TEXT REFERENCES users(id),
  PRIMARY KEY (conversation_id, user_id)
);

CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  conversation_id TEXT REFERENCES conversations(id),
  sender_id TEXT REFERENCES users(id),
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE message_reads (
  message_id TEXT REFERENCES messages(id),
  user_id TEXT REFERENCES users(id),
  read_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (message_id, user_id)
);
```