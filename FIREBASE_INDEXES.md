# Firebase Firestore Indexes for ChatApp

## Required Composite Indexes

To ensure optimal performance and avoid "missing index" errors, create these indexes in your Firebase Console:

### 1. Chats Collection Index
- **Collection**: `chats`
- **Fields**: 
  - `participants` (Array)
  - `updatedAt` (Descending)
- **Query Scope**: Collection
- **Purpose**: Efficiently query user's chats ordered by last activity

### 2. Messages Collection Index
- **Collection**: `messages`
- **Fields**:
  - `chatId` (Ascending)
  - `timestamp` (Ascending)
- **Query Scope**: Collection
- **Purpose**: Efficiently query messages for a specific chat in chronological order

### 3. Pinned Messages Index
- **Collection**: `messages`
- **Fields**:
  - `chatId` (Ascending)
  - `isPinned` (Ascending)
  - `pinnedAt` (Descending)
- **Query Scope**: Collection
- **Purpose**: Efficiently query pinned messages for a specific chat

## How to Create Indexes

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: `chat-application-c83fc`
3. Navigate to **Firestore Database** → **Indexes** tab
4. Click **"Create Index"**
5. Fill in the details for each index above
6. Wait for indexes to build (usually 1-5 minutes)

## Current Status

✅ **Chats index**: `participants` + `updatedAt` - **Enabled**  
✅ **Messages index**: `chatId` + `timestamp` - **Enabled**  
🔄 **Pinned messages index**: `chatId` + `isPinned` + `pinnedAt` - **Building...**

## Benefits After Index Creation

- **Better Performance**: Queries will be faster and more efficient
- **Proper Ordering**: Data comes pre-sorted from Firestore
- **Scalability**: Can handle much larger datasets
- **No Fallback Mode**: App will use optimized queries instead of in-memory sorting

## Fallback Mode

The app currently works in "fallback mode" which:
- Fetches data without proper ordering
- Sorts messages and chats in memory
- Works but is less efficient for large datasets
- Will automatically switch to indexed queries once indexes are ready

## Data Structure

The app uses this Firestore structure:
```
chats/{chatId} - Chat metadata and participant info
messages/{messageId} - Individual messages with chatId reference
users/{userId} - User profiles and settings
```

## Performance Tips

1. **Limit Query Results**: Use `limit()` to prevent loading too many documents
2. **Real-time Updates**: Use `onSnapshot()` for live updates
3. **Efficient Filtering**: Filter at the database level when possible
4. **Pagination**: Consider implementing pagination for very long chat histories
