# ExpertGuru - Tutoring Management System with Firebase

A modern, comprehensive tutoring management system built with React and Firebase for efficient student, session, and payment management with real-time data synchronization.

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Firebase account

### Installation & Setup

1. **Clone the project and install dependencies:**
   ```bash
   npm install
   ```

2. **Set up Firebase:**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Firestore Database
   - Get your Firebase configuration

3. **Configure Environment Variables:**
   Create a `.env` file in the project root:
   ```env
   VITE_FIREBASE_API_KEY=your-api-key-here
   VITE_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your-project-id
   VITE_FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
   VITE_FIREBASE_APP_ID=your-app-id
   VITE_FIREBASE_MEASUREMENT_ID=your-measurement-id
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

5. **Access the application:**
   Open http://localhost:5173 in your browser

## 🔐 Demo Login Credentials

### Admin Account
- **Username:** `admin`
- **Password:** `admin123`
- **Access:** Full system management

### Tutor Accounts
- **Username:** `wazid` | **Password:** `wazid123`
- **Username:** `rahman` | **Password:** `rahman123`
- **Access:** Session management for assigned students

### Parent Accounts
- **Username:** `john.doe` | **Password:** `parent123`
- **Username:** `jane.smith` | **Password:** `parent123`
- **Username:** `mike.johnson` | **Password:** `parent123`
- **Access:** View and manage own children's information

## 🔥 Firebase Integration

### Real-time Data Synchronization
- ✅ **Live Updates**: Changes sync instantly across all users
- ✅ **Cloud Storage**: All data stored securely in Firestore
- ✅ **Offline Support**: Firebase handles offline/online sync
- ✅ **Scalable**: Automatic scaling with user growth

### Firebase Collections
- **Students**: Student profiles and academic information
- **Parents**: Parent/guardian contact information
- **Sessions**: Individual tutoring session records
- **SessionPayments**: Payment tracking and status
- **Transactions**: Complete payment transaction history
- **TutorReviews**: Parent feedback and ratings
- **AppSettings**: Application configuration
- **Subjects**: Custom and default subject management

## ✨ Key Features

### 🎯 Core Functionality
- **User Authentication** with role-based access control
- **Student Management** with comprehensive profiles
- **Parent Management** with contact information
- **Session Tracking** with individual fees and durations
- **Payment Management** with Stripe integration
- **Subject Management** with custom subjects
- **Dashboard Analytics** with real-time insights

### 🎨 User Experience
- **Responsive Design** works on all devices
- **Modern UI** with smooth animations
- **Real-time Updates** across all connected users
- **Firebase Persistence** with cloud synchronization
- **Loading States** with proper feedback
- **Error Handling** with user-friendly messages

### 🔧 Technical Features
- **Firebase Firestore** for real-time database
- **React 18** with modern hooks
- **Framer Motion** for animations
- **Tailwind CSS** for styling
- **React Icons** for iconography

## 🏗️ Architecture

### Frontend Stack
- **React 18** with modern hooks
- **React Router** for navigation
- **Framer Motion** for animations
- **Tailwind CSS** for styling
- **React Icons** for iconography

### Backend & Database
- **Firebase Firestore** for real-time database
- **Firebase Auth** ready for authentication
- **Firebase Storage** for file uploads
- **Real-time Listeners** for live updates

### Data Flow
```
User Action → React Component → Firebase Service → Firestore Database
     ↓              ↓                 ↓              ↓
UI Update ← State Management ← Real-time Listener ← Database Change
```

## 🔒 Security Features

### Firebase Security
- **Firestore Rules** for data access control
- **Server-side Validation** with Firebase
- **Real-time Security** rules enforcement
- **Role-based Permissions** ready for implementation

### User Roles & Permissions
- **Admin**: Full system access
- **Tutor**: Manage assigned students
- **Parent**: View own children only
- **Custom Permissions** per role

## 📱 Responsive Design

### Mobile-First Approach
- 📱 **Mobile Optimized** for phones and tablets
- 💻 **Desktop Enhanced** for larger screens
- 🎯 **Touch-Friendly** interface elements
- ⚡ **Fast Loading** with Firebase caching

## 🚀 Production Deployment

### Firebase Hosting (Recommended)
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase in your project
firebase init hosting

# Build and deploy
npm run build
firebase deploy
```

### Other Static Hosting Options
```bash
npm run build
```
Then deploy the `dist` folder to:
- **Netlify**: Drag and drop deployment
- **Vercel**: Import GitHub repo
- **AWS S3**: Static website hosting

## 📈 Performance Features

### Optimization
- **Code Splitting** for faster loading
- **Firebase Caching** for instant data access
- **Optimized Rendering** with React best practices
- **Lazy Loading** components
- **Real-time Sync** with minimal bandwidth

### Monitoring
- **Firebase Analytics** for usage tracking
- **Performance Monitoring** built-in
- **Error Reporting** with Firebase Crashlytics
- **Real-time Database** monitoring

## 🛠️ Development

### Available Scripts
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run lint     # Run code linting
npm run preview  # Preview production build
```

### Project Structure
```
src/
├── components/          # React components
├── context/            # Context providers
├── services/           # Firebase services
├── lib/               # Firebase configuration
├── common/            # Shared utilities
├── App.jsx            # Main application
└── main.jsx           # Application entry point
```

## 💾 Firebase Data Structure

### Students Collection
```javascript
{
  id: "student-1",
  parentId: "parent-1",
  studentName: "Emily Doe",
  grade: "10",
  status: "Active",
  subjects: [
    {
      subject: "Math",
      tutor: "Wazid",
      feePerSession: "50.00",
      classSchedule: "Mon/Wed 4PM"
    }
  ],
  classDuration: "60",
  advanceBalance: "150.00",
  createdAt: "2024-01-01T00:00:00Z",
  updatedAt: "2024-01-01T00:00:00Z"
}
```

### Sessions Collection
```javascript
{
  id: "session_1_1",
  studentId: "student-1",
  month: "January",
  date: "2024-01-05",
  time: "16:00",
  duration: 60,
  subject: "Math",
  tutor: "Wazid",
  feePerSession: "50.00",
  isPaid: true,
  createdAt: "2024-01-01T00:00:00Z",
  updatedAt: "2024-01-01T00:00:00Z"
}
```

### Transactions Collection
```javascript
{
  id: "pi_demo_123456789",
  studentId: "student-1",
  studentName: "Emily Doe",
  parentName: "John Doe",
  amount: 95.00,
  currency: "USD",
  paymentMethod: "card",
  sessionsCount: 2,
  status: "completed",
  timestamp: "2024-01-01T00:00:00Z",
  createdAt: "2024-01-01T00:00:00Z",
  updatedAt: "2024-01-01T00:00:00Z"
}
```

## 🔧 Troubleshooting

### Firebase Connection Issues
1. **Check .env file**: Ensure all Firebase config values are correct
2. **Firestore Rules**: Make sure database rules allow read/write
3. **Project Settings**: Verify Firebase project is active
4. **Network**: Check internet connection and firewall settings

### Common Firebase Errors
- **Permission Denied**: Update Firestore security rules
- **Not Found**: Check Firebase project ID and configuration
- **Network Error**: Verify internet connection and Firebase status

### Debug Mode
Add to your `.env` for debugging:
```env
VITE_FIREBASE_DEBUG=true
```

## 📚 Learning Resources

### Firebase & Development
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firestore Getting Started](https://firebase.google.com/docs/firestore)
- [React Documentation](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com/docs)

## 🤝 Contributing

### Development Workflow
1. Fork the repository
2. Create a feature branch
3. Set up your Firebase project
4. Make your changes
5. Test with Firebase
6. Submit a pull request

### Code Style
- Use ESLint configuration provided
- Follow React best practices
- Write descriptive commit messages
- Add Firebase error handling

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎉 Success Metrics

After Firebase setup, you should have:
- ✅ **Real-time Data Sync** across all users
- ✅ **Cloud Data Persistence** with Firebase
- ✅ **Scalable Architecture** ready for growth
- ✅ **Production-Ready** deployment
- ✅ **Mobile-Responsive** design
- ✅ **Payment Integration** with transaction tracking
- ✅ **Live Demo Data** automatically synced

## 🆘 Support

For Firebase setup help:
1. **Check Firebase Console** for project status
2. **Verify .env configuration** with your Firebase project
3. **Test with demo credentials** provided above
4. **Check browser console** for specific error messages
5. **Review Firestore rules** for permission issues

---

**Perfect for tutoring centers with real-time collaboration!** 🚀

This system provides comprehensive student management with Firebase's powerful real-time database. All users see updates instantly, and data is safely stored in the cloud.

## 🔥 Firebase Setup Quick Guide

1. **Create Firebase Project**: Go to [Firebase Console](https://console.firebase.google.com/)
2. **Enable Firestore**: Database → Create database → Test mode
3. **Get Config**: Project Settings → General → Your apps → Config
4. **Update .env**: Copy config values to your .env file
5. **Start Development**: `npm run dev`

Your tutoring management system will be powered by Firebase! 🎯