ScanzoQR
ScanzoQR is a privacy-focused, offline-first web application designed to let anyone generate and scan QR codes for text or images. Share information instantly—without any internet requirement—and choose between open public or secure private (password-protected) sharing. Everything happens right in the browser!

Features
🌟 Secure QR Code Sharing
Public Mode: Instantly share text or images with anyone—no extra steps or passwords needed.

Private Mode: Enable password protection, so only those with the password can unlock your shared message or image.

🚀 Fully Offline. Complete Privacy.
All QR generation and scanning occurs in-browser.

No data ever leaves the device—ideal for confidential or air-gapped exchanges.

🖼 Share Text and Images
Drop in text or upload images (with smart limits to fit QR code capacity).

Friendly warnings if your file or message is too large.

🔒 Encryption for Private QRs
Content is encrypted in the browser with a password.

Only the right password can decrypt it after scanning.

🎨 Gorgeous, Responsive UI
Modern interface with light & dark themes (fire orange/red for dark, purple/pink for light).

Smooth transitions, animated backgrounds, and accessible design.

🔄 Interactive History
Keeps track of generated and scanned QR codes in local storage (fully private).

Filter, search, copy, download, export, or delete your QR history.

📱 Powerful QR Scanner
Fast, camera-based QR scanning with support for multiple cameras.

Image file uploads for QR decoding.

Auto detection for public/private QR codes—prompts for password if needed.

✨ AI Extras (Gemini API)
Summarize long text for QR use, or generate creative snippets via Gemini integration (configure API key for this).

How It Works
Choose sharing mode: Public or private (password-protected).

Choose content: Type/paste text, or upload an image.

Generate a QR code: Instantly see your QR—download, save, or share it!

Scan/read codes: Use your device camera or upload a QR image for decoding.

Manage history: Browse all codes created or scanned—search, filter, copy, or export as you wish.

Why ScanzoQR?
No signup, no tracking, no cloud.

Convenient: Just open and start.

Great for classrooms, labs, on-the-go sharing, or anywhere privacy or offline access matters.

Modern UX: Works great on mobile and desktop.

How To Use
Run the App: Just open index.html in the browser (supports recent Chrome, Firefox, Edge, Safari).

Switch Theme: Tap the sun/moon button in the corner.

Create QR: Navigate to 'Generate', select mode (Public/Private), pick text or image, and hit "Generate QR Code".

Scan QR: Go to 'Scan', start camera or upload QR image.

History: Check 'History' to review your previously generated or scanned codes.

Local Installation & Development
Clone this repo and open index.html in your favorite browser.

(Optional) Run a local server for additional file access—python3 -m http.server etc.

All dependencies (QR code generator, ZXing scanner) load from trusted CDNs.

Gemini/AI Features
The 'Summarize Text' and 'Generate Idea' buttons use Gemini AI, supporting text shortening and creative suggestions.

Enable AI: Insert your Gemini API key in the JS (see the apiKey variable in the code)—or comment/remove that code block if privacy is required.

Code Structure
All UI and logic are in a single file (index.html). Look for <style>, markup, and various <script> sections.

Uses modern vanilla JS classes (see ScanzoQRApp), modular methods, and localStorage for persistence.

Responsive CSS and accessibility features included.

No backend server, no dependencies to install.

Known Limitations
Large images are auto-rejected as QR codes have a physical data limit (use smaller files, or compress/crop first).

All encryption is handled client-side and is suitable for casual use—not for national secrets.

AI features require an API key from Google Gemini.

History is only as persistent as the device’s local storage.

Contribution
Pull requests, suggestions, translations, and UI themes are welcome! Please fork the project and submit improvements.

Credits
QR code generation: [qrcode-generator/qrcode.js]

QR scanning: [ZXing library]

UI icons: [Font Awesome]

Fonts: [Google Fonts - Inter]

License
Open source under the MIT License.

This project, ScanzoQR, was created as a first hackathon entry together with teammates Vasu, Shaswat, and Sahil.

