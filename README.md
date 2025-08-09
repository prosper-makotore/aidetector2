    QuickCheck — Ready-to-upload GitHub repo

This contains server/ and extension/ ready to push to GitHub.

1) Unzip and push the entire folder to a new GitHub repository.
2) On Render, create a new Web Service and connect your GitHub repo.
   - Build Command: npm install
   - Start Command: node server.js
   - Set Environment Variables on Render:
       OPENAI_API_KEY = <your OpenAI key>
       GOOGLE_KEY = <your Google API key>
       GOOGLE_CX  = <your Custom Search Engine ID>
3) Deploy. After it finishes, Render gives you a URL like https://your-app.onrender.com
4) Load the extension in Chrome (Extensions -> Load unpacked) and the extension will auto-detect the server URL or you can save it in extension storage.

Security: Protect endpoints with auth if exposing publicly.
