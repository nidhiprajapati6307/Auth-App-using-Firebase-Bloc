platform :ios, '12.0'
```

### 3. **Enable Email/Password Authentication:**
1. Go to Firebase Console → Authentication
2. Click "Get Started"
3. Enable "Email/Password" sign-in method

## 🎯 **Features Included:**

### **Authentication:**
- ✅ **Login** with email & password
- ✅ **Register** new users
- ✅ **Logout** functionality
- ✅ **Forgot Password** (password reset email)
- ✅ **Auto-login** (persistent authentication)
- ✅ **Form validation**
- ✅ **Error handling** with user-friendly messages

### **Bloc Pattern:**
- ✅ **AuthBloc** - Handles all authentication logic
- ✅ **Events**: CheckAuthStatus, Login, Register, Logout, ResetPassword
- ✅ **States**: AuthInitial, AuthLoading, Authenticated, Unauthenticated, AuthError, PasswordResetSent
- ✅ **Clean separation** of business logic and UI

### **UI Features:**
- 🎨 Beautiful gradient backgrounds
- 💳 Card-based forms
- 👁️ Password visibility toggle
- ⚡ Loading indicators
- 🔔 SnackBar notifications
- ✨ Smooth transitions
- 📱 Responsive design

## 🔄 **App Flow:**
```
App Start
   ↓
Check Auth Status (AuthBloc)
   ↓
User Logged In? → YES → Home Page
   ↓              
  NO
   ↓
Login Page ←→ Register Page
   ↓
Login/Register Success
   ↓
Home Page (with user info)
   ↓
Logout → Login Page
