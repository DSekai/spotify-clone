```mermaid
flowchart TD

subgraph group_catalog["Playlist catalog"]
  node_catalog_data["Playlist and song data<br/>[data.ts]"]
  node_palette["Playlist colors<br/>[colors.ts]"]
  node_playlist_api["Playlist info API"]
end

subgraph group_playback["Playback experience"]
  node_play_button["Playlist play button<br/>[CardPlayButton.jsx]"]
  node_player_state["Player state<br/>[playerStore.js]"]
  node_audio_player["Audio player and controls<br/>[Player.jsx]"]
  node_slider["Playback sliders<br/>[Slider.tsx]"]
end

node_listener(("Listener"))
node_audio_files["Local music files"]

node_catalog_data -->|"uses colors"| node_palette
node_playlist_api -->|"reads catalog"| node_catalog_data
node_listener -.->|"selects playlist"| node_play_button
node_play_button -->|"fetches details"| node_playlist_api
node_play_button -->|"sets selection"| node_player_state
node_audio_player -->|"reads and updates"| node_player_state
node_audio_player -->|"renders controls"| node_slider
node_audio_player -.->|"plays tracks"| node_audio_files
```


# Astro Starter Kit: Basics

```sh
npm create astro@latest -- --template basics
```


[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/withastro/astro/tree/latest/examples/basics)
[![Open with CodeSandbox](https://assets.codesandbox.io/github/button-edit-lime.svg)](https://codesandbox.io/p/sandbox/github/withastro/astro/tree/latest/examples/basics)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/withastro/astro?devcontainer_path=.devcontainer/basics/devcontainer.json)

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

![just-the-basics](https://github.com/withastro/astro/assets/2244813/a0a5533c-a856-4198-8470-2d67b1d7c554)

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   └── Card.astro
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |


## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
