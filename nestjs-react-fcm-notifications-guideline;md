# Push Notifications with NestJS, React and Firebase Cloud Messaging (FCM)

A step-by-step guide to implementing browser push notifications using **NestJS**, **React**, and **Firebase Cloud Messaging (FCM)**.

## 1. Architecture

The system consists of three main components:

- **React:** Requests notification permission, retrieves FCM tokens and receives notifications.
- **NestJS:** Stores device tokens and sends notifications through Firebase.
- **Firebase Cloud Messaging:** Delivers notifications to registered browsers.

### Notification flow

```text
                  USER
                   |
                   v
             React Application
                   |
          Requests notification permission
                   |
                   v
             Firebase FCM
                   |
              Generates token
                   |
                   v
             NestJS Backend
                   |
             Stores FCM token
                   |
                   v
            PostgreSQL Database


          WHEN A NOTIFICATION IS SENT

             NestJS Backend
                   |
             Firebase Admin SDK
                   |
                   v
             Firebase FCM
                   |
             Registered devices
                   |
             React / Service Worker
                   |
                   v
              Notification
```

## 2. Create a Firebase project

1. Visit <https://console.firebase.google.com/>.
2. Create a Firebase project.
3. Register a Web application.
4. Copy the Firebase configuration.
5. Navigate to **Project Settings → Cloud Messaging**.
6. Generate a Web Push certificate (VAPID key).
7. Navigate to **Project Settings → Service Accounts**.
8. Generate a new private key.

You should now have:

**Frontend credentials:**

- API Key
- Auth Domain
- Project ID
- Messaging Sender ID
- App ID
- VAPID public key

**Backend credentials:**

- Project ID
- Client Email
- Private Key

IMPORTANT: Never expose the service account private key in your frontend application or commit it to Git.

## 3. Configure NestJS

### 3.1. Install dependencies

```bash
pnpm add firebase-admin
```

### 3.2. Configure environment variables

Add the following to your backend `.env`:

```env
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxx@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

The private key must preserve its newlines. The implementation below converts escaped newlines into actual newline characters.

### 3.3. Create FirebaseService

Create `firebase/firebase.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import {
  initializeApp,
  cert,
  getApps,
} from 'firebase-admin/app';
import { getMessaging } from 'firebase-admin/messaging';

@Injectable()
export class FirebaseService {
  constructor() {
    if (!getApps().length) {
      initializeApp({
        credential: cert({
          projectId: process.env.FIREBASE_PROJECT_ID,
          clientEmail: process.env.FIREBASE_CLIENT_EMAIL,
          privateKey: process.env.FIREBASE_PRIVATE_KEY
            ?.replace(/\\n/g, '\n'),
        }),
      });
    }
  }

  async sendNotification(
    token: string,
    title: string,
    body: string,
  ) {
    return getMessaging().send({
      token,
      notification: {
        title,
        body,
      },
    });
  }
}
```

### 3.4. Create FirebaseModule

Create `firebase/firebase.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { FirebaseService } from './firebase.service';

@Module({
  providers: [FirebaseService],
  exports: [FirebaseService],
})
export class FirebaseModule {}
```

Register the module in your application module:

```typescript
@Module({
  imports: [
    FirebaseModule,
  ],
})
export class AppModule {}
```

## 4. Create the device token entity

A user can have several browsers and devices. Each device has its own FCM token.

Consequently, we need a separate table to associate users with their device tokens.

Example using TypeORM:

`device-token.entity.ts`

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
} from 'typeorm';

@Entity('device_tokens')
export class DeviceToken {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  userId: string;

  @Column({ unique: true })
  token: string;
}
```

The relationship looks like this:

```text
User
 |
 +-- Device 1 -> FCM Token 1
 |
 +-- Device 2 -> FCM Token 2
 |
 +-- Device 3 -> FCM Token 3
```

The token must be unique because the same browser token should not be registered multiple times.

## 5. Create the NotificationsModule

Create `notifications/notifications.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';

import { DeviceToken } from './device-token.entity';
import { NotificationsService } from './notifications.service';
import { NotificationsController } from './notifications.controller';
import { FirebaseModule } from '../firebase/firebase.module';

@Module({
  imports: [
    TypeOrmModule.forFeature([DeviceToken]),
    FirebaseModule,
  ],
  providers: [NotificationsService],
  controllers: [NotificationsController],
  exports: [NotificationsService],
})
export class NotificationsModule {}
```

Register it in your application module.

## 6. Implement the NotificationsService

Create `notifications/notifications.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';

import { DeviceToken } from './device-token.entity';
import { FirebaseService } from '../firebase/firebase.service';

@Injectable()
export class NotificationsService {
  constructor(
    @InjectRepository(DeviceToken)
    private readonly tokens: Repository<DeviceToken>,

    private readonly firebase: FirebaseService,
  ) {}

  async registerToken(userId: string, token: string) {
    return this.tokens.upsert(
      { userId, token },
      ['token'],
    );
  }

  async notifyUser(
    userId: string,
    title: string,
    body: string,
  ) {
    const devices = await this.tokens.find({
      where: { userId },
    });

    const results = await Promise.allSettled(
      devices.map(device =>
        this.firebase.sendNotification(
          device.token,
          title,
          body,
        ),
      ),
    );

    return results;
  }
}
```

The service provides two important methods:

- `registerToken()`: Associates an FCM token with a user.
- `notifyUser()`: Sends a notification to every registered device belonging to that user.

## 7. Create the NotificationsController

Create `notifications/notifications.controller.ts`:

```typescript
import {
  Controller,
  Post,
  Body,
  UseGuards,
} from '@nestjs/common';

import { NotificationsService } from './notifications.service';

// Use your existing authentication guard,
// user decorator and User type.

@Controller('notifications')
@UseGuards(AuthGuard)
export class NotificationsController {
  constructor(
    private readonly notificationsService: NotificationsService,
  ) {}

  @Post('register')
  registerToken(
    @CurrentUser() user: User,
    @Body('token') token: string,
  ) {
    return this.notificationsService.registerToken(
      user.id,
      token,
    );
  }
}
```

The endpoint is:

```http
POST /notifications/register
```

Request body:

```json
{
  "token": "FCM_DEVICE_TOKEN"
}
```

IMPORTANT: `AuthGuard` and `CurrentUser` are placeholders for your existing authentication implementation. Always derive the user ID from the authenticated session, never trust a user ID supplied by the client.

In production, validate the token using a DTO and reject empty or malformed values.

## 8. Configure React

### 8.1. Install Firebase

```bash
pnpm add firebase
```

### 8.2. Configure environment variables

For a Vite application, add the following to `.env`:

```env
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
VITE_FIREBASE_VAPID_KEY=your-vapid-public-key
```

These values are public Firebase configuration. Do not put your service account credentials here.

### 8.3. Initialize Firebase

Create `src/firebase/firebase.ts`:

```typescript
import { initializeApp } from 'firebase/app';
import {
  getMessaging,
  isSupported,
} from 'firebase/messaging';

const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  messagingSenderId: import.meta.env.VITE_FIREBASE_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
};

export const firebaseApp = initializeApp(firebaseConfig);

export async function getFirebaseMessaging() {
  if (!(await isSupported())) {
    return null;
  }

  return getMessaging(firebaseApp);
}
```

The `isSupported()` check prevents the application from trying to initialize messaging in unsupported browsers.

## 9. Create the Firebase Service Worker

A service worker is essential for receiving push notifications when the application is in the background.

Create:

`public/firebase-messaging-sw.js`

```javascript
importScripts(
  'https://www.gstatic.com/firebasejs/10.13.2/firebase-app-compat.js'
);

importScripts(
  'https://www.gstatic.com/firebasejs/10.13.2/firebase-messaging-compat.js'
);

firebase.initializeApp({
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_AUTH_DOMAIN',
  projectId: 'YOUR_PROJECT_ID',
  messagingSenderId: 'YOUR_SENDER_ID',
  appId: 'YOUR_APP_ID',
});

const messaging = firebase.messaging();

messaging.onBackgroundMessage((payload) => {
  const { title, body } = payload.notification || {};

  self.registration.showNotification(
    title || 'New notification',
    {
      body: body || '',
      icon: '/icon.png',
      data: payload.data,
    },
  );
});
```

Replace the Firebase configuration placeholders with the values from your Firebase project.

The Firebase compat scripts must use the same Firebase SDK version as your intended service-worker implementation.

The file must be accessible at:

```text
https://your-domain.com/firebase-messaging-sw.js
```

Do not place this file inside `src/`. It belongs in the public directory so that the browser can register it from the root of your domain.

## 10. Request Notification Permission and Register the Device

Create `src/firebase/notifications.ts`:

```typescript
import { getToken } from 'firebase/messaging';
import { getFirebaseMessaging } from './firebase';

export async function enableNotifications() {
  if (!('Notification' in window)) {
    throw new Error('Notifications are not supported');
  }

  const permission = await Notification.requestPermission();

  if (permission !== 'granted') {
    throw new Error('Notification permission denied');
  }

  const messaging = await getFirebaseMessaging();

  if (!messaging) {
    throw new Error('FCM is not supported');
  }

  const registration =
    await navigator.serviceWorker.register(
      '/firebase-messaging-sw.js',
    );

  const token = await getToken(messaging, {
    vapidKey: import.meta.env.VITE_FIREBASE_VAPID_KEY,
    serviceWorkerRegistration: registration,
  });

  if (!token) {
    throw new Error('Unable to obtain FCM token');
  }

  const response = await fetch(
    '/api/notifications/register',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      credentials: 'include',
      body: JSON.stringify({ token }),
    },
  );

  if (!response.ok) {
    throw new Error('Unable to register device token');
  }

  return token;
}
```

The process is:

1. Request browser notification permission.
2. Register the service worker.
3. Retrieve the FCM token.
4. Send the token to NestJS.
5. NestJS associates it with the authenticated user.

The user must explicitly initiate this process, for example by clicking an Enable Notifications button.

## 11. Create a React Notification Settings Component

```tsx
import { enableNotifications } from './firebase/notifications';

export function NotificationSettings() {
  async function handleEnable() {
    try {
      await enableNotifications();

      alert('Notifications enabled!');
    } catch (error) {
      console.error(error);
      alert('Unable to enable notifications.');
    }
  }

  return (
    <button onClick={handleEnable}>
      Enable notifications
    </button>
  );
}
```

Place this component somewhere in your application settings.

## 12. Receive Foreground Notifications

When the application is open and active, Firebase delivers notifications through `onMessage()`.

Create `src/hooks/useNotifications.ts`:

```typescript
import { useEffect } from 'react';
import { onMessage } from 'firebase/messaging';

import { getFirebaseMessaging } from '../firebase/firebase';

export function useNotifications() {
  useEffect(() => {
    let unsubscribe: (() => void) | undefined;

    async function initialize() {
      const messaging = await getFirebaseMessaging();

      if (!messaging) return;

      unsubscribe = onMessage(messaging, (payload) => {
        console.log('Notification received:', payload);

        const title = payload.notification?.title;
        const body = payload.notification?.body;

        console.log(title, body);

        // Display your toast or in-app notification here.
      });
    }

    initialize();

    return () => unsubscribe?.();
  }, []);
}
```

Use the hook in your main application component:

```tsx
import { useNotifications } from './hooks/useNotifications';

function App() {
  useNotifications();

  return (
    <YourApplication />
  );
}

export default App;
```

Replace the console logs with your preferred notification UI.

## 13. Send Notifications from NestJS

Once a device token is registered, you can send notifications whenever an event occurs.

For example, when a user receives a new message:

```typescript
await this.notificationsService.notifyUser(
  recipientId,
  'New message',
  'You have received a new message.',
);
```

This can be called from your messaging service after successfully saving a message.

You can also create a notification endpoint for testing, but it should be restricted to authenticated administrators or development environments.

## 14. Understand Foreground and Background Notifications

There are two different situations:

**Foreground:**

When the React application is open:

```text
NestJS
  |
  v
Firebase FCM
  |
  v
React onMessage()
  |
  v
Toast / Notification UI
```

**Background:**

When the application is in the background:

```text
NestJS
  |
  v
Firebase FCM
  |
  v
Service Worker
  |
  v
Browser Notification
```

IMPORTANT: The example uses FCM notification messages. In the background, the browser displays the notification automatically, so you should not display it a second time manually.

## 15. Test the Implementation

Follow this checklist:

- [ ] Create a Firebase project.
- [ ] Register a Web application.
- [ ] Generate the VAPID public key.
- [ ] Generate service account credentials.
- [ ] Configure NestJS environment variables.
- [ ] Install Firebase Admin SDK.
- [ ] Create FirebaseService and FirebaseModule.
- [ ] Create the DeviceToken entity.
- [ ] Create NotificationsService and NotificationsController.
- [ ] Install Firebase in React.
- [ ] Configure Firebase environment variables.
- [ ] Create the Firebase service worker.
- [ ] Request browser notification permission.
- [ ] Retrieve the FCM token.
- [ ] Register the token with NestJS.
- [ ] Confirm that the token is stored in PostgreSQL.
- [ ] Send a test notification from NestJS.
- [ ] Test foreground delivery.
- [ ] Test background delivery.

## 16. Production Considerations

Before deploying, consider the following:

**1. Token refresh**

FCM tokens can change. Call `getToken()` when initializing your notification functionality and synchronize the resulting token with your backend. Also handle token invalidation.

**2. Multiple devices**

Never assume that one user has only one device. Maintain a separate database record for each token.

**3. Invalid tokens**

FCM can return errors indicating that a token is no longer registered. Remove those tokens from your database.

**4. Security**

Never expose Firebase Admin credentials to the frontend. Protect token registration endpoints with authentication and validation.

**5. HTTPS**

FCM Web requires a secure context. Your production application must use HTTPS. Localhost is an exception.

**6. Notification history**

Do not rely on FCM as your notification database. Store notifications in PostgreSQL if you need a notification center, unread counts or notification history.

**7. Notification delivery**

FCM is a delivery mechanism, not a guarantee that a user has read or even seen a notification. If delivery status matters, implement your own tracking.

**8. Logout**

When a user logs out, consider removing the device-token association from that user's account so that future notifications are not delivered to the wrong account on a shared device.

---

## 17. Official Documentation

- Firebase Console: <https://console.firebase.google.com/>
- Firebase Web Setup: <https://firebase.google.com/docs/web/setup>
- FCM Web Client: <https://firebase.google.com/docs/cloud-messaging/js/client>
- Receiving Messages: <https://firebase.google.com/docs/cloud-messaging/js/receive>
- Firebase Admin SDK: <https://firebase.google.com/docs/cloud-messaging/send/admin-sdk>
- FCM Error Codes: <https://firebase.google.com/docs/cloud-messaging/error-codes>

## Conclusion

The implementation separates responsibilities:

- React handles browser permissions and notification reception.
- NestJS handles authentication, device registration and notification dispatch.
- PostgreSQL stores device tokens and, optionally, notification history.
- Firebase Cloud Messaging handles notification delivery.

This architecture can support multiple devices per user and can be extended to handle chat messages, mentions, account alerts and other application events.
