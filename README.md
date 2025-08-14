# 🚀 WhatsApp-Style Chat App with AI Features

A modern, feature-rich real-time chat application built with React, Next.js, and Firebase. This app combines the familiar WhatsApp interface with cutting-edge AI capabilities and unique messaging features.

## ✨ Features

### 🎨 **UI/UX**
- **WhatsApp-inspired Interface**: Familiar chat layout with modern design
- **Dark/Light Mode**: Seamless theme switching with system preference detection
- **Smooth Animations**: Framer Motion-powered transitions and micro-interactions
- **Gradient Message Bubbles**: Beautiful gradient colors for sent messages
- **Mobile-First Design**: Responsive layout that works on all devices
- **Glass Morphism**: Modern backdrop blur effects and transparency

### 🔥 **Core Chat Features**
- **Real-time Messaging**: Instant message delivery using Firebase Firestore
- **User Authentication**: Google Sign-in and Email/Password authentication
- **Chat Rooms & Private Chats**: Support for both direct and group conversations
- **Read Receipts**: Single tick, double tick, and blue tick indicators
- **Typing Indicators**: Real-time "User is typing..." notifications
- **Media Support**: Send images, videos, audio messages, and documents
- **Emoji & GIF Support**: Rich message content with emojis

### 🤖 **AI-Powered Features**
- **Auto Language Translation**: 
  - Support for Bengali (বাংলা), Hindi (हिन्दी), English, Spanish, French, German, and more
  - Real-time message translation
  - Language-specific smart replies
- **Mood Detection**: 
  - AI analyzes message sentiment
  - Displays mood emojis (😊 😢 😠 🤩 🤔 😐)
  - Works with Bengali and Hindi text
- **Smart Reply Suggestions**: 
  - Context-aware quick reply buttons
  - Tone-based suggestions (casual, formal, friendly, professional)
- **AI Chat Summaries**: 
  - Generate conversation summaries
  - Key points extraction
  - Sentiment analysis

### 🎯 **Unique Advanced Features**
- **Offline Message Scheduling**: Schedule messages to be sent later
- **Self-Destruct Messages**: Auto-delete messages after reading
- **Voice-to-Text & Text-to-Voice**: 
  - Convert voice notes to text
  - Read any message aloud
- **Customizable Chat Themes**: 
  - 6 preset themes (Default, Sunset, Ocean, Forest, Midnight, Candy)
  - Custom wallpaper uploads
  - CSS gradient support
- **Geo-Location Sharing**: 
  - Share live location with map preview
  - Google Maps and OpenStreetMap integration
  - Address reverse geocoding
- **Message Pinning**: Pin important messages to the top of conversations
- **Enhanced Media Handling**: 
  - File upload to Firebase Storage
  - Image/video previews
  - Audio player with transcription

## 🛠️ **Technology Stack**

- **Frontend**: React 18, Next.js 14, TypeScript
- **Backend**: Firebase (Firestore, Authentication, Storage)
- **Styling**: Tailwind CSS, CSS-in-JS
- **Animations**: Framer Motion
- **UI Components**: Radix UI, shadcn/ui
- **State Management**: React Hooks, Context API
- **Real-time**: Firebase Firestore listeners
- **Deployment**: Vercel-ready

## 🚀 **Getting Started**

### Prerequisites
- Node.js 18+ 
- npm or pnpm
- Firebase project

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd whatsapp-chat-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   pnpm install
   ```

3. **Set up Firebase**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication, Firestore, and Storage
   - Copy your Firebase config to `lib/firebase.ts`

4. **Environment Variables**
   Create a `.env.local` file:
   ```env
   NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
   ```

5. **Run the development server**
   ```bash
   npm run dev
   # or
   pnpm dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🔧 **Configuration**

### Firebase Setup
1. **Authentication**: Enable Google Sign-in and Email/Password
2. **Firestore Rules**: Set up security rules for chat data
3. **Storage Rules**: Configure file upload permissions
4. **Indexes**: Create composite indexes for chat queries

### Language Support
The app supports multiple languages with AI-powered features:
- **English**: Full feature support
- **Bengali (বাংলা)**: Translation, mood detection, smart replies
- **Hindi (हिन्दी)**: Translation, mood detection, smart replies
- **Other Languages**: Basic translation support

## 📱 **Usage Guide**

### **Starting a Chat**
1. Sign in with Google or create an account
2. Click "New Chat" to start a conversation
3. Search for users or create a group chat

### **AI Features**
1. **Translation**: Click the language button to translate messages
2. **Mood Detection**: Mood is automatically detected and displayed
3. **Smart Replies**: AI suggests contextual quick responses
4. **Chat Summary**: Generate AI-powered conversation summaries

### **Advanced Features**
1. **Message Scheduling**: Schedule messages for later delivery
2. **Location Sharing**: Share your current location with map preview
3. **Theme Customization**: Choose from preset themes or upload custom wallpapers
4. **Message Pinning**: Pin important messages for easy access

### **Media & Voice**
1. **File Upload**: Drag & drop or click to upload media
2. **Voice Recording**: Record and send voice messages
3. **Voice-to-Text**: Convert voice notes to text automatically

## 🎨 **Customization**

### Themes
- **Default**: Green to blue gradients
- **Sunset**: Warm orange to red tones
- **Ocean**: Cool blue to cyan shades
- **Forest**: Natural green to emerald
- **Midnight**: Dark gray to purple
- **Candy**: Playful pink to yellow

### Wallpapers
- Preset gradient backgrounds
- Custom image URLs
- CSS gradient support
- Upload your own images

## 🔒 **Security Features**

- **Firebase Security Rules**: Database and storage access control
- **User Authentication**: Secure login with multiple providers
- **Message Encryption**: End-to-end encryption ready
- **File Upload Validation**: Secure media handling
- **Rate Limiting**: Prevent spam and abuse

## 📊 **Performance Features**

- **Real-time Updates**: Instant message delivery
- **Optimistic UI**: Immediate feedback for better UX
- **Lazy Loading**: Components load on demand
- **Image Optimization**: Next.js image optimization
- **Code Splitting**: Automatic bundle optimization

## 🚀 **Deployment**

### Vercel (Recommended)
1. Connect your GitHub repository
2. Set environment variables
3. Deploy automatically on push

### Other Platforms
- **Netlify**: Static site deployment
- **Firebase Hosting**: Firebase ecosystem integration
- **Docker**: Containerized deployment

## 🤝 **Contributing**

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 **Acknowledgments**

- **Firebase**: Backend services and real-time capabilities
- **Next.js**: React framework and optimization
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Animation library
- **Radix UI**: Accessible component primitives
- **shadcn/ui**: Beautiful component library

## 📞 **Support**

- **Issues**: [GitHub Issues](https://github.com/your-repo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/discussions)
- **Email**: support@yourdomain.com

## 🔮 **Roadmap**

- [ ] **End-to-End Encryption**: Message encryption
- [ ] **Video Calls**: WebRTC integration
- [ ] **File Sharing**: Advanced file management
- [ ] **Bot Integration**: AI chatbot support
- [ ] **Mobile App**: React Native version
- [ ] **Offline Support**: Service worker implementation
- [ ] **Push Notifications**: Firebase Cloud Messaging
- [ ] **Analytics**: Chat insights and statistics

---

**Built with ❤️ using modern web technologies**

*This app demonstrates advanced React patterns, real-time features, and AI integration - perfect for technical interviews and portfolio projects!*

