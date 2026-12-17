# VisitNow Recruitment - Spark edition
No Cloud Storage or billing upgrade required. Free quotas apply.

1. Register a Firebase web app and copy its configuration into public/config.js, retaining the export. Enable Email/Password Authentication and create the default Firestore database in production mode.
2. Install Node.js and run `npm install -g firebase-tools`, then `firebase login` and `firebase use --add` from this folder. Select visitnow-recruitment.
3. Deploy using `firebase deploy --only hosting,firestore:rules`.
4. Create your admin user in Firebase Authentication. Copy its UID. In Firestore create collection admins, document ID exactly that UID, field role (string) admin. Do not grant candidates this document.
5. Test with a separate candidate account: submit an application, check waiting status, open the CV email link, attach a test PDF manually, and send. Check the recruitment inbox using the application reference shown in the admin dashboard. Test accept, reject and waiting transitions. Verify candidates cannot list other applications or change status.

CV email delivery is manual and not verified by the app. No automatic decision emails are configured. Before launch, test live security rules, configure email verification and abuse prevention, establish POPIA privacy and retention procedures, and scan emailed attachments safely. Keep recruitment inbox access restricted. This starter has not been tested against a live Firebase project. Never place service account credentials in public files.
