# Rock AI

**Your personal AI desktop workspace for Windows.**

Rock AI brings AI conversations and everyday productivity tools together in one customizable desktop app. Use it to learn, write, brainstorm, work with code, explore ideas, and keep track of the things you need to do.

**Version:** 1.0.0  
**Platform:** Windows 10/11 (64-bit)

---

## Download Rock AI

Get the latest installer from the **[GitHub Releases](https://github.com/rockguy67/Rock-AI/releases/latest)** page.

1. Download **`Rock-AI-1.0.0-Setup.exe`** from the latest release.
2. Open the downloaded installer.
3. Follow the setup instructions.
4. Launch **Rock AI** from the Start menu or desktop shortcut.

## Connect your AI

Rock AI connects to an AI model through an OpenAI-compatible API. The app includes default connection settings, but **you must provide your own API key**.

1. Open Rock AI and go to **Settings → API Connection**.
2. Check the Base URL and Model name.
3. Enter your API key.
4. Save the key, then test the connection.

### Default connection

| Setting | Default |
|---|---|
| Base URL | `https://100milionseek.top/v1` |
| Model | `deepseek-v4.1-flash-free` |
| API key | Your own key |

You can change the Base URL and model in Settings to use another compatible provider. Provider availability, model capabilities, usage limits, and any charges are determined by the provider—not by Rock AI.

## What you can do with Rock AI

### AI chat
- Get help with questions, explanations, writing, brainstorming, planning, and coding.
- Watch responses arrive as they are generated.
- Continue conversations and manage your chat history.
- Work with formatted answers, including code blocks, tables, and mathematical notation.
- Edit, retry, regenerate, stop, copy, and export messages.

### Thinking modes and personas
- **Deep Think** adds extra instruction for checking assumptions, edge cases, and consistency.
- **Balanced** keeps routine responses more streamlined.
- Choose a built-in assistant style: **Coder Rock**, **Teacher Rock**, **Chill Rock**, or **Brutally Honest Rock**.
- Create your own custom personas.

*Thinking modes guide the model's response style; the quality and accuracy of answers still depend on the selected AI model.*

### Work with files and voice
- Attach supported images, PDFs, and text or code files to a conversation.
- Ask questions about images when your selected AI model supports image input.
- Extract text from PDF documents for use in a conversation.
- Use voice input and read responses aloud, subject to microphone permissions and speech support on your system.

### Your productivity space
- **Daily dashboard** for a quick overview of your workspace.
- **Task board** with priorities and due dates.
- **Prompt library** for reusable instructions.
- **Saved replies** for answers you want to keep handy.
- **Scratchpad** for notes.
- **Focus Sprint** timer for focused work sessions.
- Export conversations and back up or restore your workspace.

### Make it yours
- Choose between **Obsidian** and **Limestone** themes.
- Pick an accent color.
- Create custom assistant personas.
- Keep Rock AI in the system tray or set it to launch when you sign in to Windows.
- Open **Pebble quick-ask** for a small always-on-top chat window.

## Privacy and API key security

- Rock AI does not come with your personal API key. You enter and manage your own key in the app.
- In the Windows app, the API key is encrypted using the operating system's secure storage through Electron.
- Your conversations and productivity data are saved locally on your PC.
- When you send a message or attachment, that content is sent to the AI provider configured in Settings so it can generate a response.
- Review your provider's privacy policy and terms before sending private or sensitive information.

**Never post your API key in GitHub issues, screenshots, public chats, or repository files.**

## Help and feedback

Having trouble connecting? Check that your Base URL, model name, and API key are correct, and confirm that your provider account is active and has available usage.

To report a problem or suggest an improvement, open an issue in the [Rock AI GitHub repository](https://github.com/rockguy67/Rock-AI). Please include the steps to reproduce the issue and any relevant error message. **Do not include API keys or private conversation content.**

---

**Rock AI 1.0.0 — Your ideas, your workspace, your AI.**
