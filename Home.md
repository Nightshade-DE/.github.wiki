# Nightshade Desktop Environment – Wiki

Welcome to the central documentation hub of the **Nightshade Desktop Environment (Nightshade-DE)**. Here you will find overall architecture designs, IPC specifications, and details on how the individual components interact.

---

## 🏗 System Architecture

Nightshade-DE follows a modular architecture. The individual components communicate with each other via Wayland protocols, IPC interfaces, and UNIX sockets.

```text
              +-----------------------------------+
              |           Wayland Compositor      |
              +-----------------------------------+
                /               |               \
               /                |                \
+------------------+    +---------------+    +------------------+
|       nsd        |    |   ld-icons    |    |   wlc-displays   |
| (Nightshade-Daemon)|  | (Layer-Shell) |    | (Display Mgmt)   |
+------------------+    +---------------+    +------------------+
         ^                      ^                     ^
         |                      |                     |
+---------------------------------------------------------------+
|                     wayctl (CLI / IPC Tool)                   |
+---------------------------------------------------------------+
```

---

## 🧩 Module Overview & Component Documentation

Below is an overview of the core projects and links to their repository-specific documentation:

| Module | Description | Tech Stack | Documentation |
| :--- | :--- | :--- | :--- |
| **`nsd`** | Central Nightshade Daemon (State, Wallpapers, Notifications) | Python / Shell | [nsd Docs](https://github.com/Nightshade-DE/nsd/tree/main/docs) |
| **`ld-icons`** | Desktop Icon Manager (Layer-Shell Integration) | Python | [ld-icons Docs](https://github.com/Nightshade-DE/ld-icons/tree/main/docs) |
| **`wayctl`** | CLI & IPC tool for controlling desktop components | Python / C | [wayctl Spec](https://github.com/Nightshade-DE/wayctl/tree/main/docs) |
| **`h-corners`** | Hot Corners Daemon for Wayland | Python | [h-corners Docs](https://github.com/Nightshade-DE/h-corners/tree/main/docs) |
| **`wlc-displays`** | Multi-Monitor Layout & Resolution Manager | Python | [wlc-displays Docs](https://github.com/Nightshade-DE/wlc-displays/tree/main/docs) |

---

## 📜 Global Specifications & Concepts

Detailed articles on system-wide concepts hosted directly in this Wiki:

* **[Concept: Activities & Session State](Activities-and-Sessions)** – Managing activity contexts, window restoring, and file tagging (`tmsu`).
* **[Specification: IPC & Notification Filtering](IPC-and-Notifications)** – Communication protocols between `wayctl`, `nsd`, and third-party applications.
* **[Design Guide & Theming](Theming-and-Colors)** – Color palettes, GTK/Qt dark themes, and icon standards.

---

🛠 Entwicklung & Community
- Entwickler-Setup: Anleitungen zur Einrichtung der Umgebung befinden sich in den jeweiligen Repositorys der Module.
- Fehler & Vorschläge: Bitte öffne Issues oder Diskussionen im spezifischen Projekt-Repository oder zentral unter [Nightshade-DE Discussions](https://www.google.com/search?q=https://github.com/orgs/Nightshade-DE/discussions).