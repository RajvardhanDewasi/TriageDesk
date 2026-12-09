TriageDesk — Emergency Intake and Handover Support
TriageDesk helps bystanders organise emergency information into a clear summary for dispatchers and responders. Describe what happened, add relevant notes, and prepare a structured handover brief with practical safety guidance.

In an emergency, call 112 or your local emergency number first. TriageDesk does not contact emergency services and is not a substitute for professional medical advice or dispatcher instructions.
What TriageDesk Does
- Turns a situation description into an organised dispatch brief.
- Highlights information that may need urgent attention.
- Provides guided questions for people who prefer not to type.
- Supports optional medical notes, scene photos, and approximate location.
- Creates a responder handover summary and printable report.
- Offers local safety checks and cached guidance when offline.
- Provides privacy-conscious operation with an offline mode.
Getting Started
Requirements
- Node.js 20 or later. Node.js 22 is specified in .nvmrc.
- npm, included with Node.js.
Run Locally
1. Download and unzip the project, then open its folder in VS Code.
2. Open Terminal → New Terminal.
3. Install dependencies and build the app:
   npm install
   npm run build
4. Start the local server:
   node adapters/cloudrun/server.mjs
5. Open http://localhost:8080.
TriageDesk can run local safety checks without an API key. To enable optional Gemini-powered extraction, configure GEMINI_API_KEY on the server. Never put API keys in browser code or commit them to the repository. See .env.example for supported settings.
Deploy to Netlify
This project includes a netlify.toml configuration.
1. Push the project to a Git provider supported by Netlify.
2. In Netlify, select Add new site → Import an existing project and choose the repository.
3. Use these build settings:
   - Build command: npm run build
   - Publish directory: dist
   - Functions directory: adapters/netlify
4. Add server-side environment variables, such as GEMINI_API_KEY, in the Netlify site settings if you want Gemini features.
5. Deploy the site.
Keep secrets in Netlify’s environment variables. Do not add them to frontend files or commit them.
How It Works
TriageDesk combines local safety rules with optional structured extraction. Its verification flow checks extracted information against the original input and established rules before assembling the report. If online services are unavailable or offline mode is selected, local checks remain available.

The app can produce:
- A dispatcher script
- Follow-up questions
- Safety checklists
- An editable incident summary
- A printable responder handover
Privacy and Safety
- TriageDesk does not call emergency services.
- Optional AI processing requires sending relevant input to the configured server and Gemini service.
- The app includes an offline-only mode using local safety rules.
- Approximate location is handled by the browser and is not sent to the server or Gemini.
- Speech recognition behavior depends on the browser; some browsers may send dictation audio to their speech service.
- Guidance is intended to support communication and should be checked against dispatcher instructions and local protocols.
Avoid entering personal or sensitive medical information unless needed for a real emergency. Follow instructions from emergency dispatchers and qualified responders.
Development Commands
npm run build        # Build deployable static assets in dist/
npm run lint         # Run ESLint
npm run typecheck    # Check JavaScript types
npm test             # Run tests
npm run check         # Run the full project validation suite
Project Structure
adapters/
  netlify/       Netlify function adapters
  cloudrun/      Local and Cloud Run server
data/            Curated guidance data
src/
  app/           Request handling
  domain/        Safety rules and report logic
  infra/         External service and infrastructure integrations
web/             Frontend, styles, icons, and PWA assets
scripts/          Build and validation tools
License
This project is distributed under the license included in LICENSE.
