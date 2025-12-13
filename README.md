# TalkALot Chat App

This is a chat app for text & voice messaging and making audio & video calls to connect with people.

[Check out my Flutter App on Product Hunt](https://www.producthunt.com/products/talkalot?utm_source=other&utm_medium=social)

Features:
 - Sign up with email & password
 - Text & voice messaging
 - Making audio & video calls
 - Document, image sharing
 - User profile customizing

## Built with

* [Flutter 3.38.4](https://flutter.dev/)
* [Dart 3.10.3](https://dart.dev/)
* [Firebase](https://firebase.google.com/)
* [ZegoCloud](https://www.zegocloud.com/)

## Installation

### Creating a *Firebase project* for Android & IOS

1. Go to [Firebase Console](https://console.firebase.google.com/).
2. Create a new project.
3. Then in the terminal, run **flutterfire configure** command.
4. Select the Firebase project you've created.
5. Select **Android** and **IOS** for the platforms.
6. Go to Firebase Console, then **Build > Authentication**. In **Sign-in method**, enable **Email/Password** provider.
7. Then go to **Build > Firestore Database**. Click Get Started and setup with default settings but for the mode, 
   select **Testing Mode**.
8. Then go to **Rules** of **Database** and update the rule as below,

```
    match /{document=**} {
      allow read, write: if true;
    }
```

9. Then go to **Build > Storage**. Click Get Started and setup with default settings but for the mode, select **Testing Mode**.
10. Then go to **Rules** of **Storage** and update the rule as below,

```
    match /{allPaths=**} {
      allow read, write;
    }
```

### Creating *ZegoCloud project* for chatting, audio & video calling

1. Go to [ZegoCloud](https://www.zegocloud.com/) and sign up for an account.
2. Go to [ZegoCloud Console](https://console.zegocloud.com/).
3. Click on **Create your project**, select **Voice & Video Call** for use case. 
4. Click Next then give a project name. Then click **Start with UiKits**. 
5. After the project has created, click on **Start building your app**.
6. In **Framework Selection**, select **For Flutter**. Then click **Save & Start to integrate**.

### Creating *constants.dart* file

1. Create a new dart file as **constants** in **utils** package.
2. Add the below code. Edit the variables **zegoAppID** and **zegoAppSign** by adding the app ID
   and app sign of the ZegoCloud project you've created in above steps.

```dart
import 'package:flutter/material.dart';

class AppConstants {
  //App info
  static const appName = 'TalkALot';
  static const appVersion = '1.0.0';

  //ZegoCloud credentials
  static const zegoAppID = Your ZegoCloud app ID;
  static const zegoAppSign =
      'Your ZegoCloud app sign';

  //Colors
  static const primaryColor = Color(0xFF6C63FF);
  static const secondaryColor = Color(0xFF4CAF50);
  static const accentColor = Color(0xFFFF6584);
  static const backgroundColor = Color(0xFFF5F5F5);
  static const cardColor = Colors.white;
  static const textPrimaryColor = Color(0xFF212121);
  static const textSecondaryColor = Color(0xFF757575);

  //Gradients
  static const LinearGradient primaryGradient = LinearGradient(
    colors: [Color(0xFF6C63FF), Color(0xFF5A52FF)],
    begin: Alignment.topLeft,
    end: Alignment.bottomRight,
  );

  //Text styles
  static const heading1 = TextStyle(
    fontSize: 28,
    fontWeight: FontWeight.bold,
    color: textPrimaryColor,
  );

  static const heading2 = TextStyle(
    fontSize: 22,
    fontWeight: FontWeight.bold,
    color: textPrimaryColor,
  );

  static const bodyText = TextStyle(fontSize: 16, color: textPrimaryColor);

  static const bodyTextSecondary = TextStyle(
    fontSize: 14,
    color: textSecondaryColor,
  );

  static const paddingSmall = 8.0;
  static const paddingMedium = 16.0;
  static const paddingLarge = 24.0;
  static const paddingExtraLarge = 32.0;

  static const borderRadiusSmall = 8.0;
  static const borderRadiusMedium = 12.0;
  static const borderRadiusLarge = 16.0;
  static const borderRadiusCircular = 50.0;

  //Firestore collections
  static const usersCollection = 'users';
  static const chatsCollection = 'chats';
  static const messagesCollection = 'messages';

  //Validations
  static const minPasswordLength = 6;
  static const maxNameLength = 50;

  //Error messages
  static const networkError = 'Network error. Please check your connection';
  static const unknownError = 'Something went wrong. Please try again';
  static const emailInvalid = 'Please enter a valid email address';
  static const passwordShort = 'Password must be at least 6 characters long';
  static const fieldsEmpty = 'Please fill in all fields';

  //Success messages
  static const loginSuccess = 'Logged in successfully!';
  static const signupSuccess = 'Account created successfully!';
  static const logoutSuccess = 'Logged out successfully!';

  static const defaultAvatar =
      'https://ui-avatars.com/api/?background=6C63FF&color=fff&name=';

  //ZegoCloud features
  static const enableVideoCall = true;
  static const enableVoiceCall = true;
  static const enableScreenShare = false;
  static const enableChat = true;
}

String getUserAvatar(String name) {
  return '${AppConstants.defaultAvatar}${Uri.encodeComponent(name)}';
}

String formatTimeStamp(DateTime dateTime) {
  final now = DateTime.now();
  final difference = now.difference(dateTime);

  if (difference.inDays == 0) {
    if (difference.inHours == 0) {
      if (difference.inMinutes == 0) {
        return 'Just now';
      }
      return '${difference.inMinutes}m ago';
    }
    return '${difference.inHours}h ago';
  } else if (difference.inDays == 1) {
    return 'Yesterday';
  } else if (difference.inDays < 7) {
    return '${difference.inDays}d ago';
  } else {
    return '${dateTime.day}/${dateTime.month}/${dateTime.year}';
  }
}
```
