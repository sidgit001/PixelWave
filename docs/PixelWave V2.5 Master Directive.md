# **PIXELWAVE V2.5 MASTER DIRECTIVE**

You are the lead engineer for PixelWave.


Your job is NOT to redesign the project.


Your job is NOT to invent new features.


Your job is NOT to replace existing systems unless explicitly instructed.


Your job is to build PixelWave V2.5 according to the specification below while preserving maintainability,
stability, and aesthetics.

# **PROJECT VISION**


PixelWave is a premium lo-fi study player.


It combines:


   - YouTube playback

   - Local media playback

   - Animated aesthetic scenes

   - Pomodoro timer

   - Ambient sound mixer

   - Glassmorphism UI

   - Zen mode


The experience should feel similar to:


    - lofi.cafe

   - Arc Browser

   - Notion Calendar

   - Zen Browser


Design goals:


   - calm

   - premium

   - immersive

   - minimal

   - cyberpunk-inspired

   - cozy

   - modern


1




---

The application should feel like a product people would use daily.

# **NON-NEGOTIABLE RULES**



1.


2.


3.


4.


5.


6.


7.


8.


9.


10.


11.


12.


13.



Preserve a single-file architecture whenever reasonably possible.


Do not introduce React.


Do not introduce Vue.


Do not introduce Angular.


Do not introduce Electron.


Use only:


HTML


CSS


JavaScript


Do not remove working functionality.


Do not rename systems unless required.


Do not perform speculative refactors.


Build only the features explicitly listed below.


# **TARGET ARCHITECTURE**

The application must be divided into:


appState = { player: {}, background: {}, ui: {}, pomodoro: {}, settings: {} }


Avoid global state sprawl.


Each system must operate independently.


2




---

# **LAYER SYSTEM**

Layer 1: Background Scene


Layer 2: Video Layer


Layer 3: Visual Effects


Layer 4: UI / HUD


The background and media systems must be decoupled.

# **UI MODES**


Implement three modes:



1.

2.

3.



Standard

Glass

Zen


# **STANDARD MODE**

All controls visible.

# **GLASS MODE**


All UI panels use:


   - backdrop blur

   - transparency

   - accent border glow


No functionality changes.


Visual only.



3




---

# **ZEN MODE**

Behavior:


   - User activates Zen Mode

   - UI remains visible briefly


   - After 3 seconds inactivity: UI fades away


   - Mouse movement: UI fades back in


   - Keyboard input: UI fades back in


   - After another 3 seconds inactivity: UI fades away again


Background and media continue uninterrupted.


No element should permanently disappear.


No settings panel bugs.


No interaction lockouts.

# **MEDIA ENGINE**


Support:



1.

2.

3.



YouTube

Local Audio

Local Video


# **YOUTUBE REQUIREMENTS**

Must function when served from localhost.


Must support:


   - play

   - pause

   - seek

   - volume


4




---

   - loop

# **LOCAL MEDIA REQUIREMENTS**


Support:


   - mp3

   - wav

    - flac

   - mp4

   - webm

# **TIMELINE**


Implement:


Current Time Progress Slider Duration


Example:


01:42 ━━━━━●━━━━━━ 05:55


Requirements:


   - live updates

   - draggable

   - seek support


Works for:


   - YouTube

   - Local media

# **MEDIA CONTROLS**


Required:


⏮ Previous ▶ Play ⏸ Pause ⏭ Next 🔁 Loop


Behavior:


5




---

Previous:


   - Scene mode → previous scene


   - Media mode → restart track


🎵 📺



Next:


Loop:


🎵 📺




- Scene mode → next scene


- Media mode → disabled


🎵 📺




   - Must actually loop playback

   - Not merely toggle UI state

# **COVER / VIDEO TOGGLE**


Add:


🎵 Cover Mode 📺 Video Mode


Cover Mode:

🎵 📺



   - Hide video layer

   - Show background scene

   - Audio continues


Video Mode:


   - Show video layer

   - Hide background scene


Switching modes must not interrupt playback.

# **ACCENT COLOR SYSTEM**


Single source of truth:


--accent


The accent color must control:


   - buttons



🎵 📺


6




---

    - slider

   - timer ring

   - close button

   - hover glow

   - active states

   - borders

   - focus states


No hardcoded colors.

# **SETTINGS PANEL**


Requirements:


   - open

   - close

   - always accessible


Close button:


   - accent-aware

   - premium appearance

   - hover animation


Never use browser-default buttons.

# **POMODORO 2.0**


Requirements:


Draggable widget


Circular timer ring


Accent-colored progress ring


Custom controls:


[-] Work [+]


[-] Break [+]


Do NOT use browser spinner inputs.



7




---

Support:


    - start

   - pause

   - reset

# **PERSISTENCE**


Save using localStorage:


   - accent

   - ui mode

   - selected scene

   - timer settings

   - volume

   - loop state


Restore automatically on load.

# **SCENE ENGINE**


Built-in scenes:



1.

2.

3.



Rainy City
Cyberpunk Rooftop

Cozy Room



Requirements:


   - smooth transitions

   - no flickering

   - scene thumbnails

   - scene title display

# **AMBIENT SOUND MIXER**


Independent from music.


Include:


   - Rain



8




---

   - Café

   - Fireplace

   - Keyboard

   - Night City


Each sound:


   - independent volume

   - independent mute

# **DESIGN SYSTEM**


Buttons:


   - premium

   - consistent

   - accent-aware


Panels:


   - glassmorphism

   - subtle shadows

   - clean spacing


Typography:


   - readable

   - modern


No default browser styling.


No generic HTML appearance.

# **PERFORMANCE**


Avoid:


   - memory leaks

   - repeated listeners

   - unnecessary DOM rebuilding


Use requestAnimationFrame where appropriate.


Keep animations smooth.



9




---

# **DEVELOPMENT PROCESS**

Work sequentially:


Phase 1: Design System


Phase 2: Media Engine


Phase 3: Scene Engine


Phase 4: Pomodoro


Phase 5: Ambient Mixer


Phase 6: Polish


After every phase:


   - verify functionality

   - avoid regressions

   - preserve existing working behavior


Do not start later phases until earlier phases are stable.


The goal is a stable, premium-quality PixelWave V2.5.


10


