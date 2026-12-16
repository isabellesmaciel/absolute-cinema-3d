# ABSOLUTE CINEMA — Interactive 3D Cinema-Museum (Unity 6 & Blender)

*Original Academic Title: **Cinema Interativo em 3D — Teatro-Cinema-Museu** (Projeto A3, UNIFACS, 2026)*

> A first-person interactive 3D cinema-theatre-museum built in Unity 6 (URP) and Blender, where visitors explore a virtual theater, inspect 3D props and characters from cinema history, interact with 24 landmark film posters (1896–2024) to open in-world exhibition cards, and control video playback on the cinema screen.

![ABSOLUTE CINEMA — Night Overview of the 3D Theater, Plaza, Marquee, and Exhibition Props in Unity](docs/images/theater_overview_unity.jpg)

---

## My Role & Contributions

This was a 3-person academic team project (*Projeto A3*, UNIFACS, 2026) spanning research/curation, Blender 3D asset preparation, Unity 6 scene assembly, C# scripting, and technical documentation.

**My individual contributions focused on:**
- **3D Asset Preparation in Blender:** Preparing 3D models and assets for Unity (`OBJ`/`STL`/`GLB`/`.blend` → `FBX` conversion), adjusting scale, character poses, and mesh geometry.
- **Experience Design & Project Documentation:** Collaborating on museum experience design and project documentation ([`docs/Documento_Absolute_Cinema.pdf`](docs/Documento_Absolute_Cinema.pdf)).
- **Unity Integration & QA Review:** Supporting the integration and review of Blender assets inside Unity 6 (URP), checking placement, lighting, materials, and visual behavior in-editor.

**Team Contributions (Credited Transparently):**
- **Daniel Costa Santos** and **João Guilherme Perrone Hohlenwerger** led Unity C# programming (22 runtime and Editor scripts), custom URP shaders, and technical script reports.

---

## Visual Showcase — Blender Pipeline & Unity 6 Integration

| Blender 3D Asset Preparation | Unity 6 (URP) Integration |
| :---: | :---: |
| ![ABSOLUTE CINEMA Marquee in Blender](docs/images/marquee_blender.jpg) | ![Illuminated Marquee Integrated in Unity](docs/images/marquee_unity.jpg) |
| *Custom 3D marquee sign modeled in Blender* | *Illuminated facade, film posters, and exhibition props in Unity* |

| Character Rigging & Posing (Blender) | Museum Display Case Transparency & Lighting Study (Blender) |
| :---: | :---: |
| ![Iron Man Mesh & Skeleton in Blender](docs/images/ironman_rig_blender.jpg) ![Iron Man Posed with Test Material](docs/images/ironman_pose_blender.jpg) | ![Vitrine Transparency Study](docs/images/vitrine_transparency_blender.jpg) ![Vitrine Lighting Test](docs/images/vitrine_lighting_blender.jpg) |
| *Skeleton overlay and exhibition pose preparation* | *4-part modular display case (`base`, `stand`, `topo`, `vidro`)* |

---

## Overview of Implemented Features (Team Scope)

### 3D Modeling & Blender-to-Unity Asset Pipeline
- **Multi-Format Ingestion & FBX Export:** Converted diverse source models (`OBJ`, `STL`, `GLB`, `.blend`) into Unity-ready `.fbx` assets while preserving editable `.blend` working files.
- **Custom 3D Props:**
  - **Museum Display Case (Vitrine):** 4-part modular mesh (`base`, `stand`, `topo`, `vidro`) enabling independent transparency and interior lighting adjustments.
  - **`ABSOLUTE CINEMA` Facade Marquee:** Custom 3D signage with lettering, sculpted hand motifs, movie title panels, trim, and bulb rows.
- **Character Adaptation & Geometry Debugging:**
  - Simplified humanoid rig + dedicated cape bones/weights (Batman), silhouette posing (Nosferatu, Iron Man), detached movable whip (Indiana Jones), and Adobe Mixamo idle animation normalized to `1.70 m` height (C-3PO).
  - Diagnosed and corrected inverted mesh face normals during Blender → Unity export (DeLorean rear fins/body and marquee trim faces).

### Interactive Experience in Unity 6 (URP 17.6.0) *(Team C# & Shader Systems)*
- **First-Person Exploration & Controls:** `CharacterController` movement (`WASD`/arrows, `Shift` sprint, `Space` jump, ±85° vertical look clamp) supporting both Legacy Input and Unity Input System.
- **Interactive 24-Film Catalog (1896–2024):** 3 m camera raycast (`PosterInteractor.cs`) opening Canvas/TextMesh Pro film cards (poster, year, director, synopsis, cultural significance) with movement lock and same-frame input debouncing. Poster artwork collected via the **TMDB API** with verification logs.
- **Main Menu, Persistent Settings & Video Playback:** Async scene loading with progress bar (`MenuPrincipal.cs`), `PlayerPrefs`-persisted audio/mouse/display/quality settings (`ConfiguracoesJogo.cs`), and in-theater `VideoPlayer` controls (`P` play/pause, `R` restart within 20 m).
- **Atmosphere & Editor Automation:** Procedural animated skybox shader (`LumenSkybox`), world-space tiled plaza floor (`PisoMundo`), 3 lighting presets (*Noite de estreia*, *Noir*, *Era de ouro*) with zone triggers, Perlin-noise orbital flight (`KikiVoo.cs`), and 9 custom Unity Editor tools (automated poster/menu builders, `LetreiroPostprocessor.cs` FBX submesh splitter, JSON-based `RemoverFacesWindow.cs`, and 80-light interior placement).

---

## Repository Contents

- [`docs/Documento_Absolute_Cinema.pdf`](docs/Documento_Absolute_Cinema.pdf) — Complete 10-page development report documenting the 24-film catalog, Blender asset workflow, and Unity 6 implementation.
- [`docs/images/`](docs/images/) — High-resolution Blender and Unity screenshots from development.

> [!NOTE]
> To respect third-party licenses and intellectual property, commercial Unity Asset Store packages (`Gwangju Theater`), third-party fan-art 3D models, and copyrighted TMDB movie posters are **not** redistributed in this public portfolio repository.
>
> Third-party attribution preserved from project records: Adapted Indiana Jones model credited to `ThisIsntAPerson` under **CC BY 4.0**. As documented in the project report, the team used **Claude** to assist in creating part of the textures.

---

## Technologies & Tools Used

- **3D & Animation:** Blender, Adobe Mixamo
- **Engine & Graphics:** Unity 6 (`6000.6.8f1`), Universal Render Pipeline (`URP 17.6.0`), C# (team-authored scripts), Custom Shaders
- **Data & Content:** The Movie Database (TMDB) API, Unity Asset Store (`Gwangju Theater`), Sketchfab

---

## Team & Credits

Developed for **Projeto A3** (UNIFACS, 2026):
- **Isabelle Maciel dos Santos** — Blender 3D Asset Preparation, Experience Design, Project Documentation & Unity Integration/Review
- **Daniel Costa Santos** — Unity & C# Development / Team Implementation
- **João Guilherme Perrone Hohlenwerger** — Unity & C# Development, Technical & Script Documentation
