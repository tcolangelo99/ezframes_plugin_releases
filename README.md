# EzFrames Plugin Releases

Public release assets for installers and auto-updates.

Windows: `EzFramesPluginInstaller-vX.Y.Z.exe`. Mac (Apple silicon): `EzFrames-X.Y.Z.pkg`.

## Extreme pack

The Extreme pack is an optional add-on for NVIDIA graphics cards and, with fewer features, for AMD Radeon cards
(see "On an AMD card" below) and Apple Silicon Macs (see "On a Mac" below). It unlocks two Quality presets under Interpolation in the EzFrames panel:

- **Balanced Turbo (NVIDIA)**: the Balanced model on NVIDIA TensorRT, about 3x faster than Balanced
  on an RTX 4070 Ti.
- **Extreme (NVIDIA)**: the best-looking interpolation EzFrames offers (about 20 output frames
  per second at 1080p on an RTX 4070 Ti). It is better on fast motion and big movements (fights,
  fast camera moves): less ghosting. On slow motion it looks almost the same as Balanced Turbo,
  which is about 4x faster. When you pick it, a yellow triangle next to Quality says the same.

It also runs:

- **Depth Map**: a steady grayscale depth pass of any layer.
- **Normal Map**: a colour clip of which way every surface faces, to relight your footage.
- **Upscale Turbo (NVIDIA)**: Real-CUGAN upscaling up to 2x, about twice as fast.
- **Live in the timeline** with Balanced Turbo or Extreme: stretch or time remap a clip and the frames in between are made while
  it plays. With Performance, Balanced or Extreme Lite, Live works without the pack.

Every other preset works without it.

### What it is

A private runtime that lives in its own folder, on the drive you pick (see Install; normally
`%LOCALAPPDATA%\EzFramesPlugin\trt`): Python, PyTorch, NVIDIA TensorRT and the model files of the parts you pick. None of it is inside the plugin
installer: the pack installer downloads it onto your computer from the sources listed under Privacy.
It touches nothing system-wide (no system Python, no PATH changes, no drivers).

- You pick what to install (see Install). Download: about 3.6 GB for the base (Python, PyTorch and NVIDIA
  TensorRT), plus each part you tick: Smoother motion (Balanced Turbo and Extreme) 100 MB, Upscale Turbo
  38 MB, Depth Map 120 MB, Normal Map 420 MB, Normal Map High quality 4.5 GB. On disk afterwards: about
  6 GB, or 11 GB with Normal Map High quality.
- Install time (RTX 4070 Ti, fast connection, every part ticked): the first features work after
  about 7 minutes and Extreme after about 12; Depth Map and Upscale Turbo then prepare themselves in the background
  while you already work (about 6 more minutes). With fewer parts it is shorter; slower cards take longer. Most of the time is preparing Balanced Turbo and Extreme for your card. On a 50 Mbit/s
  connection the download alone takes about 10 minutes more.
- Nothing to configure.

### Requirements

- NVIDIA GeForce GTX 16-series, RTX 20-series or newer (Turing or later) with **4 GB of video memory**. Every part of the pack runs on
  it, with the same picture quality as on a large card. What a small card pays is time: when little memory is free, Extreme,
  Depth Map and Upscale Turbo switch by themselves to a way of working that needs less and is slower (Extreme at 1080p
  about half as fast). With 8 GB or more they run at full speed at 1080p.
- Larger clips need more: Extreme at 1440p needs 6 GB, at 4K 8 GB. If a job stops with "The GPU ran out of memory"
  (`trt_vram`), close GPU-heavy apps or use Balanced Turbo.
- NVIDIA driver **580 or newer** (update it from nvidia.com or the NVIDIA app).
- Windows 10 or 11, 64-bit.
- Microsoft Visual C++ 2015-2022 Redistributable (x64). Most PCs already have it; if not, the
  installer stops and tells you.
- Free space on the drive you install to: about 11 GB while installing (about 20 GB with Normal Map High
  quality), because the downloads and the installed files exist side by side until the end; about 6 GB after
  (11 GB). The install window shows both numbers for the drive you picked.
- A drive formatted as NTFS (built-in Windows drives are), inside the PC or plugged into it. Network drives, and USB drives
  formatted as exFAT or FAT32, don't work.

#### On an AMD card

The AMD pack is a smaller download (Python and AMD's own PyTorch, no NVIDIA TensorRT) that runs **Extreme**, **Depth Map**
and **Normal Map** on your Radeon card. Balanced Turbo and Upscale Turbo need an NVIDIA card. EzFrames sees which card you
have and offers the right pack by itself.

- **Cards**: Radeon RX 6600 and up, RX 7000 series, RX 9000 series, and the Radeon PRO cards of the same generations.
  Older cards and graphics built into the processor do not work.
- **Video memory**: **4 GB**, and **6 GB** for Normal Map High quality.
- **Driver**: a current AMD graphics driver, from amd.com or the AMD Software app.
- **Download**: 1.3 to 2 GB for the base, depending on your card, plus the parts you tick (same sizes as below).
- **Speed**: slower than on an NVIDIA card. One second of a 24 fps clip at 1080p on a Radeon PRO V710 (about an RX 7700 XT), with the
  start: Extreme 17 seconds, Depth Map 14, Normal Map 10, Normal Map High quality 60. RX 6000 cards take longer for Depth Map and
  Normal Map. The results look the same.
- **Larger clips**: as on NVIDIA cards, Extreme at 1440p needs 6 GB, at 4K 8 GB.
- There are no engines to build. What this guide says about TensorRT, engines and NVIDIA drivers does not apply. Each
  job takes 5 to 20 seconds to start, while AMD's software prepares itself for the clip's size.

#### On a Mac

The Mac pack is a smaller download (Python and PyTorch, no NVIDIA TensorRT) that runs **Extreme**, **Depth Map**
and **Normal Map** on the Mac's own graphics. Balanced Turbo and Upscale Turbo need an NVIDIA card and are for Windows
only.

- **Needs**: an Apple Silicon Mac with **16 GB of memory**; Normal Map High quality needs **32 GB**.
- **Download**: about 200 MB, plus the parts you tick: Extreme 75 MB, Depth Map 120 MB, Normal Map 420 MB, Normal Map
  High quality 4.5 GB. On disk about 1.3 GB, or 5.5 GB with High quality, normally in
  `~/Library/Application Support/EzFramesPlugin/trt`. You can pick another drive (see Install); it has to be formatted as
  APFS or Mac OS Extended.
- **Speed** at 1080p on an M2: Depth Map about 2.6 frames a second, Extreme and Normal Map Standard about 2 seconds a
  frame, Normal Map High quality about 20 seconds a frame.
- You install, add and remove parts the same way (see Install). Nothing has to be prepared for the graphics chip: every
  part is ready as soon as the install ends. What this guide says about TensorRT, NVIDIA drivers, video memory and
  preparing engines is for Windows.

### Install

1. In the EzFrames panel open **Utilities**, then **System Check**, and find the **Extreme pack** row. You also land
   there when you pick something that needs the pack (Balanced Turbo, Extreme, the Depth & Normal Map button, Normal
   map, Normal quality High) before it is installed: the Install button flashes.
2. Click **Install Extreme pack**. The button is greyed out, with the reason shown in the row, when
   your GPU does not qualify (see Troubleshooting).
3. Tick the parts you want: **Smoother motion** (Balanced Turbo and Extreme), **Upscale Turbo**, **Depth Map**,
   **Normal Map**, **Normal Map High quality**. Each shows its download size, and the total updates as you tick. The part you came for is already ticked (else
   Smoother motion). At least one part is needed.
4. **Install to** shows where the pack goes. To put it on another drive, click **Browse** and pick a folder: EzFrames makes a
   folder `EzFramesPack` in it. The line below says how much room the install needs and how much that drive has.
   A fast drive is worth it: jobs load the models from there.
5. Click **Install**. By continuing you accept NVIDIA's TensorRT and CUDA licenses.

**Moving a pack to another drive**: click **Remove Extreme pack**, then install it again and pick the new folder. It downloads
again.

**A pack on a drive that isn't connected**: the row says which folder is missing. Connect the drive and everything works again. If
the drive now has another letter, click **Install Extreme pack** and pick the same folder again: EzFrames finds the pack in it and
downloads only what is missing.

**Adding a part later**: the row shows **Add to Extreme pack: ...** with the parts you do not have; click it and tick
what to add. Or simply pick the feature in the panel (for example Normal quality High): a popup says how much it needs
to download ("Normal Map High quality needs a one-time download of about 4.5 GB. Download it now?"). **Download**
fetches only that part in the background, with the progress under the job progress bar; run your job again when it has
finished. **Not now** puts your previous choice back. For Upscale Turbo, the Upscale section shows **Add Upscale Turbo
(38 MB download)** under its greyed-out checkbox. Adding a part never removes another, and Extreme pack features wait
while it downloads.

### While it installs

- A progress bar under the job progress bar (Timeline Actions) shows the install while it runs and disappears when
  it ends; the row shows the same progress as text with the parts being installed, for example "Installing
  Balanced Turbo, Extreme 34%: Installing PyTorch and TensorRT". During downloads both show the downloaded amount, the
  speed and about how long the download still takes. The download is the first half of the bar, so 25% means that half of
  it is there. "Waiting for the connection" means that nothing is arriving at the moment.
- The steps: downloads, unpacking Python, installing PyTorch and TensorRT, unpacking the model files, recording file
  hashes, then building GPU engines (the Balanced Turbo engine first, which also serves as the pack's self-check, then
  the five Extreme engines for 1920x1080, about 4 to 5 minutes, shown one by one with the elapsed time; without Smoother
  motion a short "Checking PyTorch and TensorRT on your graphics card" instead). It ends with "Installed".
- Balanced Turbo is ready as soon as its engine is built, a few minutes into the install: the row then says
  "Installed; building Extreme engines 3/5 (flow)..." and Balanced Turbo jobs run. Extreme, Depth Map and Normal Map
  wait for the install to finish.
- If you ticked Upscale Turbo or Depth Map, the row then says "Installed. Preparing Upscale Turbo and Depth Map in
  the background." for a few minutes: everything already works, and a job that needs one of them just waits until
  it is ready.
- Once installed, a **Pack features** line under the row lists the installed parts that are ready and those that
  prepare themselves on first use, for example "Ready: Balanced Turbo, Extreme · Prepares on first use: Upscale
  Turbo, Depth Map, Depth Map High detail".
- You can keep working, close the panel or close After Effects: the install runs on its own and
  keeps going. Reopen the panel to see where it is.
- There is no Cancel button. If the PC restarts or the install is stopped, the row says "Install
  did not finish." Click Install again: it resumes and skips what is already done, also in the middle of a download.

### Use it

Pick **Balanced Turbo (NVIDIA)** or **Extreme (NVIDIA)** under Quality (Interpolation) and run as
usual. The first job at a resolution the pack has not seen yet builds GPU engines once; the job
message then says "Building TensorRT engine 3/5 (flow) for this resolution (one-time)..." with the elapsed time.

- Extreme: 1080p is built during the install; every other size takes about 4 minutes once.
- Balanced Turbo: 720p to 4K is built during the install (portrait clips are turned on their side for it and
  back afterwards, so 1080x1920 uses it too); other sizes take a few minutes once.
- After some plugin updates the first job rebuilds its engines once, the same way.

**Depth Map** (Timeline Actions, **Depth & Normal Map**: Output **Depth**, then **Depth Map on Selected Layer**)
prepares itself for your graphics card once per detail level; Standard is prepared right after the install. The first
time you use a detail level that is not prepared yet, a popup says so first (**Continue** or **Cancel**), then that
first job takes about 1 to 2 minutes longer (RTX 4070 Ti; slower cards take longer), with the job message "Building
Depth Map engine for this detail level (one-time)..." and the elapsed time. Cancelling it leaves nothing half-built:
the next Depth Map job asks again. After that, every clip size and orientation runs right away. **Depth Map detail**:
Standard or High (crisper edges and small near objects, about twice as long). The depth layer
comes with **Shift Edges** (Minimax) and **Feather** (Fast Box Blur) at 0: adjust them in Effect Controls.

With upscaling on, Extreme upscales the clip internally, but the output stays at your original
resolution at every multiplier (a red **!** next to the Upscale multiplier says so when Extreme and
Upscale are both on). This is because the Extreme model uses a lot of video memory. The output looks
just as good. Balanced Turbo interpolates first, then upscales, when the upscaled size is above 4K.

Limits: Extreme is slow on 4K clips and needs a card with 8 GB there (see Requirements). Extreme output is not bit-for-bit repeatable: two runs of the same
clip give tiny, invisible differences in the in-between frames. Kept frames are always identical.

### Live in the timeline

Tick **Live in the timeline** under Interpolation, pick a Quality, select a clip or a precomp and press Apply. EzFrames puts the
effect **EzFrames Live** on it instead of writing a file with more frames. Then stretch it or time remap it as you like: the
frames in between are made while you play or render. With Dead Frame Removal or Upscale ticked too, that job runs first and the
effect goes on its result.

- **Model**, on the effect, switches between Performance, Balanced, Balanced Turbo, Extreme and Extreme Lite at any time. Performance,
  Balanced and Extreme Lite run on any graphics card with Vulkan. Balanced Turbo and Extreme need an NVIDIA card and the Extreme pack.
  Extreme looks best and is the slowest. For clips larger than 1920 x 1080, and for upright ones, it needs a few minutes to get ready,
  once for each size.
- **Extreme Lite** is close to Extreme on fast motion and needs no pack. It starts faster and takes less graphics memory, but in some
  shots Extreme is cleaner. It only exists with Live. Its very first picture can take up to 20 seconds.
- **Freeze**, on the effect: tick it when the timing is right. EzFrames makes all frames of the clip once and keeps them, so the clip
  previews fast and is not calculated again, also after you close After Effects. Untick it to change the timing or the
  model. Frozen frames are in your workspace folder (about 80 MB for every second at 1080p) and count in its size; Purge Workspace
  lists them. If you delete them, a frozen clip makes them again the next time it plays.

- **First use**: Live is an effect inside After Effects, so its file goes into After Effects' plug-ins folder. Click
  **Install**, answer Yes to the Windows prompt, save your project and restart After Effects. Balanced Turbo and Extreme also need
  the Smoother motion part of the Extreme pack. A plugin update sometimes brings a newer effect: then the panel asks once more.
- **Repeated frames have to be gone first**, as with any interpolation: use Dead Frame Removal, or cut them yourself.
- **Scene cuts**: Live blends across a cut inside the clip. Split the clip at the cut.
- **Size**: clips up to 3840 x 2160. Extreme needs a card with 6 GB at 1440p and 12 GB at 4K.
- **A red strip across the top of a frame** means this frame could not be made and is not interpolated. The strip says why.
  - "Getting ready": wait. The strips go away by themselves when the model is ready. Undo then shows one more step, "EzFrames Live is
    ready"; it changes nothing in your project.
  - Anything else, most often a graphics card that is out of memory or an Extreme pack that was being installed: close other programs
    that use the graphics card, or pick another Model. If the strip stays, choose **Edit > Purge > All Memory & Disk Cache**: After
    Effects then asks for every frame again.
  - Never export with the strip in view.
- **Sharing a project**: whoever opens it needs EzFrames with Live installed, or After Effects reports a missing effect.
- **Graphics memory**: Live uses about 2 GB while you work with it, with Extreme about 4.5 GB. **Loaded models**, on the effect, shows
  which models are on the graphics card now. A model unloads by itself 5 minutes after its last frame, or earlier when another model
  needs the room. **Unload** next to a model does it at once; it loads again when a frame needs it.

### Upscale Turbo

**Upscale Turbo (NVIDIA)** runs the Real-CUGAN upscaler on your NVIDIA card's TensorRT, so upscaling
takes about half the time. On an RTX 4070 Ti a 2-second 1080p clip upscaled to 4K went from 22 to 12
seconds, and with Extreme x4 from 51 to 24 seconds. The result looks the same as the standard upscaler
(the pixels differ very slightly, too little to see).

- **Who gets it**: NVIDIA cards that have the Extreme pack with its Upscale Turbo part. The checkbox appears in the
  Upscale section only on those cards (greyed out, with an **Add Upscale Turbo** button, when the pack does not have the
  part).
- **What it covers**: Real-CUGAN **Standard** and **Quality** at **1.5x** and **2x**, on clips up to 1080p
  (1920x1088, and portrait up to 1088x1920: it is turned on its side for Turbo and back afterwards). Every
  other setting uses the standard upscaler as before.
- **On by default.** To turn it off, untick **Upscale Turbo (NVIDIA)** in the Upscale section; your
  choice is remembered.
- **One-time preparation**: the install prepares the default setting (Standard, 2x, denoise 1) right after it
  finishes, so that one starts at once. If none is prepared yet, a popup explains that Upscale Turbo has to prepare
  itself for your graphics card. Choose **Use Upscale Turbo** or **Keep standard upscaler**. Preparing
  happens once, during your next upscaling job, and adds about 4 to 5 minutes to it; the job message
  then says "Building Upscale Turbo engine for this setting (one-time)..." with the elapsed time. A
  different denoise level or Quality instead of Standard later prepares in a few seconds. After a
  new graphics card or an Extreme pack update it prepares once more, the same way.
- **When it falls back**: Upscale Turbo switches to the standard upscaler on its own, and the job
  still finishes, for clips larger than 1080p, 3x and 4x, Real-ESRGAN, the Light
  model, or any problem before its first frame. The job's completion line tells you which upscaler
  ran: "Completed (Upscale: Turbo)", "Completed (Upscale: Standard)", or "Upscale Turbo unavailable
  for this clip, used the standard upscaler".
- **Space and memory**: its model files add about 38 MB to the pack, and each prepared setting about
  4 MB. While it runs it uses about 4.3 GB of video memory at 1080p; with less free it works through the frame
  in strips, down to 1.6 GB, with exactly the same picture. It never runs at the same time as Extreme or Balanced Turbo.

### Normal Map

A **normal map** is a colour clip that tells, for every pixel, which way the surface faces. You use it to
relight footage: right in After Effects with **Relight Selected Layer** (below), in Blender, or with an After
Effects relight plugin. Lights then wrap around the characters as if they were 3D.

- **Where**: the **Depth & Normal Map** section of Timeline Actions. Pick **Output**: **Depth**, **Normal map** or
  **Both**, then click the button (its text follows your choice). The new layer goes right above your layer, like a
  Depth Map layer; **Revert** on it removes it. With **Both** you get two layers, the normal map above the depth.
- **Transparency is kept**: if your layer is cut out (rotoscoped), the normal map has the same transparency.
- **Speed**: about 7 frames a second at 1080p on an RTX 4070 Ti. No one-time preparation is needed for the normal
  map itself (Depth Map's one-time preparation still applies when you pick Both).
- **Who gets it**: every card and Mac that runs the Extreme pack (see Requirements), with
  its Normal Map part (420 MB; see Adding a part later). **Both** also needs the Depth Map part.
- **Normal quality**: **Standard**, or **High** (the Normal Map High quality part, 4.5 GB; an AMD card needs 6 GB of
  video memory, a Mac 32 GB of memory). High makes people and objects read as real 3D shapes, but is slow: about 1.2
  frames a second at 1080p on an RTX 4070 Ti, so a 5-second shot takes under 2 minutes.
- **What footage**: anime, live action and game footage (cutscenes, trailers, gameplay) all work. On real faces
  and people High is the clear pick: it shapes eyes, noses and lips and ignores coloured lighting. Standard keeps
  more fine texture (cloth folds, crisp shapes in blurred backgrounds) and is about 8 times faster. A game's small
  on-screen display (subtitles, compass, markers) is mostly ignored by both; big title text burned into the
  footage shows as raised lettering in Standard, while High mostly ignores it.
- **The colours**: camera space, X right, Y up, Z toward you (the usual "OpenGL" convention). A surface facing you
  is light purple (128, 128, 255).

**Relight in After Effects** (free: it uses After Effects' own effects, no job runs):
1. Select the Normal Map layer, or the clip you made it from, and click **Relight Selected Layer** in the
   **Depth & Normal Map** section. Three layers appear above the normal map: **EzFrames Light 1**, **EzFrames
   Relight 1** and **EzFrames Relight 1 Glow**. The normal map's own video is switched off, and so is the depth
   map's if you made **Both**, so you see your clip, relit. **Relight look**, under the button, picks how the light starts:
   **One light**, **From above**, **Edge light** (from behind, a bright rim) or **Warm and cool** (two lights).
2. **Move the light**: drag **EzFrames Light 1** in the viewer (it is selected). The light comes from where it is.
3. **The knobs** are in the light's own **Effect Controls** (select **EzFrames Light 1** and press **F3**):
   - **Light Height**: how high the light sits above the picture. Lower gives a grazing light and stronger relief;
     higher gives a flatter, front-on light.
   - **Falloff**: how fast the light fades with distance from the light. Higher fades sooner.
   - **Intensity**: how bright the lit side glows.
   - **Contrast**: how hard the step from lit to unlit is.
   - **Light Color**: the colour of the lit side.

   Two more are shared by all lights, in the Effect Controls of **EzFrames Relight 1**: **Ambient**, the colour of the side
   in shadow, and **Aim**, the point the lights shine at (drag its crosshair in the viewer). A light's direction runs from Aim
   to the light.
4. **More lights**: the button now reads **Add a Light**, up to three per clip. Below it is the list of the clip's lights:
   the eye switches a light on or off, a click on its name selects it (then **F3** for its knobs), the cross removes it, and
   **Shadow color and aim** selects **EzFrames Relight 1**. A light you add starts softer than the first: raise its Intensity
   if you want more.
5. **Smooth shadows need a 16 bpc project.** In an 8 bpc project the shadows show steps, and the panel's status line
   says so. Set it in **File > Project Settings**, **Color**.
6. One **Ctrl+Z** removes it. Later, select any of its layers and click **Revert**: the relight goes and the
   normal map's (and depth map's) video comes back on. Reverting the normal map layer removes its relights too.
7. Make the normal map again (same clip) and the relight follows the new one, keeping your lights and knobs. A new
   depth map of that clip comes in switched off while the relight is there.

Good to know: a light shines in one direction across the whole picture and fades around the light, so it is not
a lamp hanging in the scene. A relight you made with 0.1.143 or older keeps its one light, with all knobs on **EzFrames
Relight 1**: to use several lights, revert it and relight again.

**Blender recipe** (one plane facing the camera):
1. Add your original clip as an image sequence or movie on a plane that fills the camera view (an "Images as
   Planes" import does this), with its alpha connected if it is cut out.
2. Add the normal map clip as a second **Image Texture**, set its **Color Space** to **Non-Color**, and connect it
   to a **Normal Map** node (**Tangent Space**), then into the shader's **Normal** input.
3. Add lights. A strong light from behind and to the side (rim light) shows the effect best.

### Update and remove

- **Update**: when a plugin update ships a newer PyTorch or TensorRT, the row says "update
  available" and shows **Update Extreme pack** (about 4 GB, then the engines rebuild: about 13 minutes). It
  updates exactly the parts you have; your installed parts keep working until you update. New parts are never
  an update: add them when you want them (see Install). When a plugin update needs the newer PyTorch or TensorRT,
  the row says "update required" and the Extreme pack features wait until you update; picking one of them offers
  the update.
- **A change that failed**: your installed parts keep working and **Retry** runs it again, unless it stopped
  while replacing Python, PyTorch or TensorRT: then the features wait until you click **Repair Extreme pack**.
- **Remove**: **Remove Extreme pack** in the same row deletes the whole pack folder, on whichever drive it is (about 6 GB, or
  11 GB with Normal Map High quality). Balanced Turbo, Extreme, Upscale Turbo, Depth Map and Normal Map are unavailable until you
  install it again.
- **EzFrames Live** goes when you uninstall EzFrames: Windows asks for your permission once more, because the file is in After
  Effects' folder. If you say No it stays there and does nothing; delete `Plug-ins\EzFrames` in After Effects'
  `Support Files` folder by hand.
- **Uninstalling EzFrames** (Windows Settings > Apps) removes the pack too, on whichever drive it is, unless it is installing
  at that moment; then delete `%LOCALAPPDATA%\EzFramesPlugin\trt` by hand once the install ends. If the pack's drive isn't
  connected, its `EzFramesPack` folder stays there; delete it by hand.

### Troubleshooting

The full install log is `install.log` in the pack's folder: `%LOCALAPPDATA%\EzFramesPlugin\trt` on Windows,
`~/Library/Application Support/EzFramesPlugin/trt` on a Mac (these also open a pack you put on another drive). To report a problem, use **Send a Report to Developer**
(Utilities > System Check): it lists your recent jobs, failed ones too, even after After Effects restarted, and sends
the one you pick together with the install log's last lines and the pack status, or only the report when no job is
involved. EzFrames Live has its own **Send Bug Report** button in the effect's controls. The codes in parentheses are what the
log and job results show.

| You see | What to do |
|---|---|
| "...no NVIDIA GPU was detected" or "...none was found" (`no_nvidia_gpu`) | The pack needs an NVIDIA card or a supported AMD card (see "On an AMD card"). Use Balanced. |
| "...needs a GTX 16-series, RTX 20-series or newer NVIDIA GPU (found compute capability X)" (`gpu_too_old`) | The card is too old for the CUDA version the pack uses. Use Balanced. |
| "NVIDIA driver X is too old; needs 580 or newer." (`driver_too_old`) | Update the NVIDIA driver, restart After Effects, then install. |
| "The Extreme pack needs an NVIDIA GPU with 4 GB VRAM (found N GB)" (or "a graphics card with 4 GB VRAM") | Cards under 4 GB are not supported. Use Balanced. |
| "The Extreme pack needs a Mac with 16 GB of memory (found N GB)." | Macs with less memory cannot run the pack. |
| "Normal Map High quality needs an AMD card with 6 GB VRAM..." or "...a Mac with 32 GB of memory..." | Use Normal quality: Standard. |
| "Depth Map is not installed. Add it from System Check (Utilities)." (or Normal Map, Normal Map High quality, Balanced Turbo, Extreme) | That part of the pack is not installed. Click "Add to Extreme pack: ..." in System Check and tick it, or pick the feature again and click Download. |
| "N GB free, M GB needed" (`disk_space`) | Make room on the drive the pack goes to, or pick another one under **Install to**, then click Install again. |
| "The Extreme pack is in ..., and that folder isn't there right now." | The drive with the pack isn't connected. Connect it, or install the pack again on another drive. |
| "This drive is formatted as exFAT..." or "The Extreme pack can't go on a network drive." | Pick a folder on an NTFS drive of this computer. |
| "Install the Microsoft Visual C++ 2015-2022 Redistributable (x64) first..." (`vcredist_missing`) | Install it from Microsoft, then click Install again. |
| `no_metal` (Mac) | PyTorch could not use the Mac's graphics. Restart the Mac and click Install again; if it repeats, report it (see above). |
| `download_failed` | A download server did not answer. Check the connection (and any proxy or firewall rule for the hosts below), then click Install again; it resumes. |
| `hash_mismatch` | A downloaded file was damaged or changed in transit. Click Install again; if it repeats, report it (see above). |
| `pip_failed`, `split_failed`, `bad_lock`, `bad_input`, `internal` | An installer step failed. Click Install again; if it repeats, report it (see above). |
| `no_cuda` during install, or a job failing `trt_no_cuda` | PyTorch could not reach the graphics card. Update its driver and restart Windows. |
| `vram` during install, or a job failing `trt_vram` | The card ran out of video memory. Close other GPU-heavy apps (games, browsers with video, other renders) and retry. Extreme above 1080p may not fit on a small card (see Requirements): use Balanced Turbo. |
| `engine_build_failed`, or a job failing `trt_engine_build_failed` | Building a GPU engine failed (a job stops one after 60 minutes). Retry with fewer apps open; if it repeats, report it (see above). |
| A job failing `trt_driver_failed` | Something unexpected in the pack. Retry; if it repeats, report it (see above). |
| A job failing `trt_pack_missing` | The pack or a plugin file is missing. Install the pack again; if it still fails, run Repair from the Start menu. |
| "Install did not finish." / `interrupted` | The install stopped (restart, crash, sleep). Click Install again; it resumes. |
| "Extreme pack install did not start" (`schtasks_failed`) | Windows Task Scheduler refused the install task. Restart Windows and try again; if it repeats, report it (see above). |
| "Extreme pack is still installing..." | Wait for the row to say "Installed". |
| "Extreme engines are still building (3/5). Use Balanced Turbo meanwhile." | The install is finishing; use Balanced Turbo or wait for the row to say "Installed". |
| "Extreme pack engines are still building... Depth Map is ready when System Check says Installed." | The same: Depth Map waits until the install has finished. |
| "EzFrames Live was not installed: Windows did not get your permission." | Tick Live again, click Install and answer Yes in the Windows prompt. It closes by itself after about 2 minutes. |
| "EzFrames Live takes clips up to 3840 x 2160..." | Use a smaller clip, or a lower Upscale factor. |
| A red strip across the top of a stretched clip | See "Live in the timeline". |
| No **Upscale Turbo (NVIDIA)** checkbox in the Upscale section | It needs the Extreme pack on an NVIDIA card. |
| The Upscale Turbo checkbox is greyed out with **Add Upscale Turbo (38 MB download)** under it | The pack does not have that part yet: click the button (or tick it under "Add to Extreme pack" in System Check). |
| The Upscale Turbo checkbox is greyed out ("Turbo covers Real-CUGAN Standard and Quality up to 2x.") | Your upscale settings use the standard upscaler. Pick Real-CUGAN, Standard or Quality, at 2x or less. |
| "Upscale Turbo unavailable for this clip, used the standard upscaler" | Nothing to do: the clip was outside what Turbo covers (above 1080p) or Turbo hit a problem, so the standard upscaler did the job. If it happens on every 1080p clip, untick Upscale Turbo and report it (see above). |
| "Extreme pack is not installed. Install it from System Check." | Install it (tick the part you need), or pick another preset. |
| `remove_failed` | A pack file was in use. Close After Effects and anything else that may use it, then Remove again. |
| `verify_failed`, `not_installed` (only from a manual pack check) | Pack files are missing or changed. Remove the pack and install it again. |

### Privacy: what is downloaded from where

The installer only downloads. It sends nothing to EzFrames and needs no account. Every file is
checked against a SHA-256 fingerprint fixed in the plugin, so a changed file is refused. Processing
never uploads your footage: frames stay on your PC.

| Host | What |
|---|---|
| `www.python.org` | Python 3.12 (Windows) |
| `download.pytorch.org`, `download-r2.pytorch.org` | PyTorch and Torch-TensorRT (Windows) |
| `pypi.nvidia.com` | NVIDIA TensorRT (Windows, NVIDIA cards) |
| `repo.amd.com` | AMD's PyTorch and its libraries (AMD cards, instead of the two rows above) |
| `files.pythonhosted.org` (PyPI) | Python libraries (numpy, Pillow and others); on a Mac PyTorch too |
| `github.com` (EzFrames releases page, `trt-assets-v2`, `trt-assets-v3` and `trt-assets-v4`) | The model code and weights, unmodified (v3: Upscale Turbo; v4: Normal Map) |
| `github.com` (python-build-standalone) | Python 3.12 (Mac) |

Only if a model file cannot be fetched from the EzFrames releases page, the installer falls back to
the original sources: `github.com` (TNTwise's model release, and AmusementClub's vs-mlrt release for
Upscale Turbo's model files), `raw.githubusercontent.com` (the
authors' code at fixed versions), `huggingface.co` (the depth and normal models' authors) and
`drive.usercontent.google.com` (the authors' Google Drive copies). GitHub delivers release files through its own
download servers.

### Third-party licenses

Python (PSF license), PyTorch (BSD), NVIDIA TensorRT and CUDA (Windows with an NVIDIA card; NVIDIA license terms,
accepted when you install), AMD's ROCm libraries (AMD cards; open-source licenses, mostly MIT), and the model code and weights (MIT and Apache-2.0; Normal Map High quality below), which are listed with
their sources and full license texts in
[THIRD_PARTY_NOTICES.txt](https://github.com/tcolangelo99/ezframes_plugin_releases/releases/download/trt-assets-v2/THIRD_PARTY_NOTICES.txt)
on the [`trt-assets-v2` release](https://github.com/tcolangelo99/ezframes_plugin_releases/releases/tag/trt-assets-v2)
(Upscale Turbo's model files: the [`trt-assets-v3`
release](https://github.com/tcolangelo99/ezframes_plugin_releases/releases/tag/trt-assets-v3); Normal Map's: the
[`trt-assets-v4` release](https://github.com/tcolangelo99/ezframes_plugin_releases/releases/tag/trt-assets-v4)).

Normal Map High quality: Powered by Stability AI. Its model files are licensed under the Stability AI Community
License; a copy of the license and its notice install next to them.
