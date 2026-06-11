# vibesnap
📸 VibeSnap: Serverless Multi-Device Event Photobooth

VibeSnap is a modern, responsive, and completely serverless event photobooth and video kiosk system. It allows event hosts to set up a central fullscreen display screen (kiosk) with a QR code, which guests scan with their smartphones to instantly launch a custom watermarked camera.

Both unfiltered high-res RAW files, custom-styled branded photo compositions, and recorded video clips are synced instantly from guest browsers straight to your designated Google Drive folder structure—without requiring a backend database, user accounts, or expensive specialized hardware.

✨ Features

🌅 Chromatic Golden Hour Kiosk (display/index.html): A beautiful administrative panel designed with photography-inspired gradient backdrops. Connects to Google Drive, maps/creates your event directory workspace, generates dynamic event QR codes, and enters a fullscreen, sleep-proof presentation view.

🤳 High-Performance Mobile Guest Cam (photobooth_guest.html): Fast loading time, interactive tap-to-start, custom live filters (Normal, B&W, Vintage, Pop), camera switching (front/rear), and responsive canvas compositing.

🎥 Immersive Video Snapshots: Supports recording of quick video snapshots with custom limits (up to 15 seconds) that stream directly into your Drive's video directory with dynamic cross-device MP4/WebM fallbacks.

⚡ Dual-Compositing Pipeline: Automatically handles capturing a high-resolution, unwatermarked raw image alongside a watermarked framed copy utilizing your custom overlays.

🔋 Pure Serverless Security: Runs directly on client WebRTC, Google Identity Services (GIS), and Google Drive REST APIs. Perfect for hosting 100% free on GitHub Pages.

📂 Project Directory Structure

To deploy this smoothly on GitHub Pages, organize your repository exactly like this:

vibesnap/
│
├── display/
│   └── index.html             # The Setup Admin Panel & TV Display Kiosk
│
├── camera/
│   └── photobooth_guest.html  # The Guest Mobile Capture Web App
│
└── README.md                  # This documentation file


🛠️ Google Cloud Platform (GCP) Configuration

To run VibeSnap, you must create a project inside the Google Cloud Console to authorize client-side uploading.

Step 1: Create a Project & Enable APIs

Go to the Google Cloud Console.

Create a new project called VibeSnap.

In the left navigation menu, search for Google Drive API and click Enable.

Step 2: Configure the OAuth Consent Screen

Navigate to APIs & Services > OAuth Consent Screen.

Set the User Type to External and fill in your basic app credentials (e.g., app name, support email).

Under Scopes, click Add or Remove Scopes and add:

https://www.googleapis.com/auth/drive (or https://www.googleapis.com/auth/drive.file to only allow the app to access files it creates).

Add your personal Google account (or your client's) as a Test User since your app is in "Testing" mode.

Step 3: Create Credentials

Go to APIs & Services > Credentials.

Click + Create Credentials and select API Key. Copy this key (it is your Step 1 API Key).

Click + Create Credentials again and select OAuth Client ID.

Set the Application Type to Web Application.

Under Authorized JavaScript origins, add your GitHub Pages deployment URL:

https://your-github-username.github.io

(For local testing, also add http://localhost:8080 or your local development IP/Port).

Click Create and copy your Client ID.

Step 4: Map Your Workspace

Open your Google Drive.

Create a master folder for your event (e.g., "Summer Wedding 2026").

Copy the ID of this folder from the URL bar (the string of characters following /folders/). This is your Parent Folder ID.

When you authenticate in the VibeSnap Admin Hub, the system will automatically search for or create three organized sub-directories:

raw/ - Unaltered archives.

edited photo/ - Beautiful framed memories.

video/ - Video clips.

🚀 Deployment to GitHub Pages

Push your organized files to a public GitHub repository named vibesnap.

Go to your repository settings on GitHub and select Pages from the left-hand column.

Under Build and deployment, set the source to Deploy from a branch.

Set the branch to main (or master), select the / (root) folder, and click Save.

Within 1–2 minutes, your deployment links will go live:

Kiosk Hub Display: https://your-github-username.github.io/vibesnap/display/

Mobile Camera: https://your-github-username.github.io/vibesnap/camera/photobooth_guest.html

Note: Ensure you update the guestAppUrl variable in your /display/index.html script to point to your live hosted guest app path so the generated QR code directs users to the correct address.

📲 Local Sandbox Testing

You can test the frontend experience instantly without authenticating Google APIs:

Open display/index.html in your web browser.

Scroll to the bottom of the page and click "Preview Mode: Bypass Auth & Launch".

Double-tap anywhere on the resulting screen to exit kiosk mode when finished.

🔒 Security & Privacy

VibeSnap is built with direct client-to-cloud security. Guest images are captured using WebRTC, processed on a local HTML5 <canvas>, and streamed securely via SSL to Google Cloud API endpoints. No photos are processed, cached, or stored on intermediate web servers, guaranteeing complete privacy for your guests and event clients.
