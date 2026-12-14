DIGITAL DOST - SHOP MANAGER PRO (FIREBASE LOGIN + CLOUD SYNC BUILD)

DEPLOYMENT:
1. Upload the contents of this folder to the root of your GitHub Pages repository.
2. Firebase Authentication must have Email/Password enabled.
3. Create each user's email/password in Firebase Authentication.
4. Firestore Rules must allow each signed-in user to read/write only:
   users/{theirUid}/shopData/main
5. Open the deployed site and sign in with the account created in Firebase.

CLOUD DATA:
Products, sales, customers and shop settings are stored in Firestore under the signed-in user's own UID.
The app loads that account's cloud record after login and syncs changes.

IMPORTANT LIMITATIONS:
- This build is a first integration for testing, not a finished commercial SaaS.
- Create customer accounts manually in Firebase Authentication for now.
- No subscription billing, admin/staff roles, multi-branch support or account self-registration.
- Test with sample data before using real business records.
- Never share passwords. Use strong passwords and log out on shared devices.
