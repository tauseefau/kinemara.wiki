# AI features (optional)

Recording and editing work without AI. Set AI up on the **AI** page (`/ai`).

## Chat model

- **Free and local:** install [Ollama](https://ollama.com), download a chat model, choose Ollama on the AI page, save, then **List models** and **Test connection**.
- **Cloud:** OpenAI, OpenRouter or a custom OpenAI-compatible provider, with your API key and model.

Saved keys stay on your computer in a user-only file in the data folder (or set `KINEMARA_AI_KEY`). **Ask AI** sends your instruction, the clip duration, the current edit and any transcript to the chat provider.

## What AI adds

- **Ask AI** in the editor: describe an edit in plain words ("cut the first 5 seconds and add a title"); Kinemara fills in the editor for you to check before rendering.
- **Auto captions:** from your speech service or [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (fully local).
- **Voiceover:** reads a script aloud through a speech API. Ollama can't make speech.
- **Create video** (`/create`): a short title-card video from a description. Needs a chat model, Node.js, and internet access while it renders.

## Speech services

- **Same as chat:** reuse your chat provider.
- **VoiceStudio:** a free speech service you run yourself with Docker; see **Help → Captions and voiceover with VoiceStudio** in the app.
- **whisper.cpp:** local captions only; set the paths to `whisper-cli` and the model file.

Use **Test speech** on the AI page to check the connection.
