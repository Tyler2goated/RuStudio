# RuStudio
A native mobile & Web Roblox Studio, written in Rust. Open, edit and save Roblox places, press Play and run them with real Luau, physics, characters and GUIs, without Wine.
# features
Editor: Explorer, Properties, Output, script tabs, move/scale/rotate tools, terrain brushes, pop-out panels, undo/redo, and Studio's menus and shortcuts.
Files: .rbxl / .rbxlx places, .rbxm / .rbxmx models, and Rojo/Argon-style project folders (File > Save as Project Folder…).
File Sync: attach a Rojo or Argon project to any open place, live Team Create sessions included.
Play / Run: separate server and client, remotes, physics that follows Studio's solver, R15/R6 characters, sounds, tweens, 2D and 3D GUIs, and teleports between places of the same experience.
Luau: the real Luau VM with most of the engine API real games use (what's missing).
Rendering: wgpu, with lighting, shadows, sky, atmosphere, materials, meshes and terrain tuned against Studio, plus FBX import.
Plugins and Toolbox: Studio plugins run in the editor (local or from the Creator Store), and the Toolbox searches the Creator Store and your inventory.
Roblox account: open, save and publish your places, load assets and avatars, use DataStores, and join Team Create.
MCP server: AI agents can read and edit an open place, run Luau, press Play and send input (rustudio mcp).
Profiler: a MicroProfiler window (Ctrl+F6) and command-line captures
# install 
Download the latest build from the releases page:

Linux (x86_64): extract the archive and run ./install.sh. It installs into ~/.local and adds rustudio to your app launcher. Run it again from a newer archive to upgrade; ./install.sh --uninstall removes it.
Windows (x64): extract the ZIP and double-click install.cmd (no admin rights needed), or run rustudio.exe directly as a portable copy. uninstall.cmd in the install folder removes it.
macOS 11+ (Apple Silicon and Intel): unzip, move rustudio.app to Applications, and the first time right-click it > Open (it isn't notarized).
Web (desktop & mobile browsers): try it at web.rustudio.org, or download rustudio-web.tar.gz and run ./start.sh to self-host (docs/WEB.md).
Android: see the recommended Android fork, GoyDevv/Rustudio-Android.
Uninstalling keeps your projects, settings, sign-in and downloaded content. Downloaded copies check for updates on start (verified against the release's SHA256SUMS); set RUSTUDIO_NO_UPDATE_CHECK=1 to turn that off.
