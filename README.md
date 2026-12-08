# grimoire

**Codex Umbrarum** is a writing editor dressed as a grimoire: a tabbed plain-text and Markdown editor with a live preview, find and replace, and an optional AI assistant ("the familiar") that runs on your own machine through [Ollama](https://ollama.com). One HTML file, no dependencies.

![The editor with a welcome document open and the assistant panel on the right](docs/screenshot.jpg)

## Features

- **Editor.** Tabs, line numbers, word and character counts, find and replace (with case, whole-word and regular-expression options), and autosave to the browser.
- **Files.** Open and save text files, and export.
- **Preview.** Rendered Markdown beside the text.
- **The familiar.** A local model with six modes: converse, scribe, analyse, transmute (rewrite), write-with-me, and agent. Quick actions cover explain, improve, fix grammar, summarise, outline and continue. Replies stream in and can be stopped.
- **Context control.** Choose what the model sees: nothing but your message, the current selection, or the whole document. With "Grant the quill" on, the assistant may write into the document itself.
- **Settings for the model.** Model choice, temperature, context window, reply length, history length, and an optional custom system prompt.
- A few hidden surprises for the curious.

Without Ollama the editor works on its own; only the assistant panel stays dormant.

## Run it

Download `index.html` and open it in a browser. To host it, turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch).

### Connecting the assistant

1. Install Ollama and pull a model, for example `ollama pull llama3.2`.
2. Open the "Summoning circle" section of the assistant panel. The default address is `http://localhost:11434`.
3. Press the connect button and choose a model.

Ollama accepts browser requests from pages served on `localhost`. If you open the file from disk or host it elsewhere, start Ollama with that origin allowed, for example:

```sh
OLLAMA_ORIGINS="https://your-site.example" ollama serve
```

## Where your writing is kept

Documents are saved in the browser's local storage on this machine. Save a file to disk for anything you want to keep safely, since clearing site data removes them. Text you send to the assistant goes only to your own Ollama server.

## The interface in plain words

| On screen | Meaning |
|---|---|
| Folio, Scribe, Edit, Seek, View | File, writing, edit, search and view menus |
| The Familiar | The assistant panel |
| Summoning circle | Connection settings |
| Conjuration settings | Model settings |

## License

[MIT](LICENSE)
