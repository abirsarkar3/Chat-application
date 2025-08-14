# User Search & Chat Creation Feature

## Overview
This feature allows users to search for other users by email, phone number, or name, and start direct or group chats with them.

## Features

### 🔍 **User Search**
- **Email Search**: Exact match by email address
- **Phone Number Search**: Exact match by phone number (with country code)
- **Name Search**: Partial match by display name (if no exact email/phone matches)
- **Real-time Results**: Live search with 500ms debouncing
- **Exclude Current User**: Search results automatically filter out the current user

### 💬 **Chat Creation**
- **Direct Chats**: One-on-one conversations
- **Group Chats**: Multi-user conversations with custom names
- **Automatic Navigation**: New chats are automatically created and can be navigated to

### 📱 **Phone Number Support**
- **Optional Registration**: Users can optionally add phone numbers during sign-up
- **International Format**: Supports country codes and various phone number formats
- **Validation**: Basic pattern validation for phone number input

## How It Works

### 1. **User Registration**
```typescript
// Users can register with:
- Email (required)
- Display Name (required)
- Phone Number (optional)
- Profile Picture (auto-generated if not provided)
```

### 2. **User Search**
```typescript
// Search by email (exact match)
searchUsers("user@example.com")

// Search by phone (exact match)
searchUsers("+1234567890")

// Search by name (partial match)
searchUsers("John")
```

### 3. **Chat Creation**
```typescript
// Direct chat
createChat([user1Id, user2Id], "direct")

// Group chat
createChat([user1Id, user2Id, user3Id], "group", "Team Chat")
```

## User Interface

### **Search Input**
- Placeholder: "Search by email, phone number, or name..."
- Debounced search (500ms delay)
- Loading states during search
- Clear feedback for no results

### **Search Results**
- User avatar with online/offline status
- Display name and email
- Phone number (if available)
- Click to start direct chat

### **Group Creation**
- Select multiple users
- Custom group name
- Visual feedback for selected members
- Validation (minimum 2 members)

## Technical Implementation

### **Files Modified**
- `lib/user-search.ts` - User search service
- `components/chat/new-chat-dialog.tsx` - Search UI
- `components/auth/auth-screen.tsx` - Phone number registration
- `components/chat/chat-sidebar.tsx` - Chat creation handling

### **Key Functions**
```typescript
// Search users
searchUsers(searchTerm: string): Promise<SearchableUser[]>

// Get user by ID
getUserById(uid: string): Promise<SearchableUser | null>

// Check user existence
checkUserExists(searchTerm: string): Promise<boolean>
```

### **Data Structure**
```typescript
interface SearchableUser {
  uid: string
  displayName: string
  email: string
  phoneNumber?: string
  photoURL?: string
  isOnline: boolean
  lastSeen: Date
}
```

## Usage Examples

### **Starting a Direct Chat**
1. Click "New Chat" button
2. Select "Direct Chat" tab
3. Search for user by email/phone/name
4. Click on user result to start chat

### **Creating a Group Chat**
1. Click "New Chat" button
2. Select "Group Chat" tab
3. Enter group name
4. Search and select members
5. Click "Create Group"

### **Search Tips**
- **Email**: Use exact email address for best results
- **Phone**: Include country code (e.g., +1 for US)
- **Name**: Type at least 3 characters for name search
- **Real-time**: Results update as you type

## Error Handling

### **Search Errors**
- Network failures
- Invalid search terms
- No results found
- User-friendly error messages

### **Chat Creation Errors**
- Invalid participants
- Missing group names
- Firebase operation failures
- Automatic retry mechanisms

## Future Enhancements

### **Planned Features**
- [ ] Contact import from phone
- [ ] Recent searches
- [ ] Search history
- [ ] Advanced filters
- [ ] Bulk user selection
- [ ] Search suggestions

### **Performance Optimizations**
- [ ] Search result caching
- [ ] Pagination for large results
- [ ] Indexed search queries
- [ ] Offline search support

## Testing

### **Test Scenarios**
1. **Email Search**: Search by exact email address
2. **Phone Search**: Search by phone number with/without country code
3. **Name Search**: Search by partial display name
4. **No Results**: Handle empty search results gracefully
5. **Chat Creation**: Verify direct and group chat creation
6. **Error Handling**: Test network failures and invalid inputs

### **Edge Cases**
- Users without phone numbers
- Users with special characters in names
- International phone number formats
- Duplicate search results
- Concurrent searches

## Security Considerations

### **Data Privacy**
- Users can only search for registered users
- Phone numbers are optional and private
- Search results respect user privacy settings
- No unauthorized user information exposure

### **Rate Limiting**
- Debounced search to prevent abuse
- Firebase security rules for user data
- Input validation and sanitization
- Protected user document access
