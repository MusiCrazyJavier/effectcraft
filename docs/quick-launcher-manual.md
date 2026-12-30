# Quick Launcher — User Guide

Quick Launcher is EffectCraft's keyboard-first palette for finding and applying effects, presets and plug-ins, capturing snapshots, and working with keyframe curves and bounce motion. It opens in the middle of the workspace without a title bar.

## Open and close

- Open Quick Launcher with **Edit ▸ Quick Launcher…**, or press **Ctrl+Space** on Windows and Linux or **Cmd+Space** on macOS.
- If the desktop reserves that shortcut (for example an input-method switcher or the macOS system search), choose another activation shortcut in **Quick Launcher Settings**.
- Press **Escape** or click outside the launcher to close it.

The toolbar on the right side of the launcher contains, from left to right:

- **Capture frame to Snapshots** (camera): captures the current frame and keeps the launcher open.
- **Snapshots** (gallery): opens the snapshot gallery.
- **Save Frame As…** (down arrow): saves the current frame to a file of your choice.
- **Quick Launcher Settings** (gear): opens the launcher settings.

When no layer is selected, the launcher hides the search field and shows **No layer is selected.** The capture, gallery, save and settings tools are still available.

## Quick Launcher and existing tools

Quick Launcher is a keyboard-first entry point, not a replacement editor. Where EffectCraft already has a tool or command, the launcher calls it instead of adding a separate implementation:

- Search reads the existing effect, plug-in, built-in animation preset, text preset and user preset registries. Applying a result calls the same engine commands the rest of EffectCraft uses: `effect.apply` for effects and plug-ins, `anim.applyBuiltinPreset` for built-in animation presets, `layer.applyTextPreset` for text animation presets and `anim.applyPreset` for user `.ecpreset` files.
- **Save Frame As…** uses the existing frame-save command (`comp.saveFrameAs`).
- Keyframe curve mode uses the same keyframe Bezier ease model and batch easing update as the Graph Editor and Ease Presets. Changes are applied through the engine command `keys.applyCurvePreset`, so they behave like other keyframe edits and form one Undo step.
- The bounce keyframe generator, Squash & stretch, the saved custom-curve library and the snapshot capture/gallery are new features added for Quick Launcher, backed by their own engine commands (`keys.applyCurvePreset`, `quickLauncher.capture`, `quickLauncher.gallery`, `quickLauncher.exportCapture`, `quickLauncher.copyCapture`, `quickLauncher.deleteCaptures`). They are not wrappers around older tools.
- The launcher panel changes project and settings state through registered engine commands rather than editing them directly, so the actions that edit the project or launcher settings are also available to the CLI and automation interface. Window-only actions such as opening the gallery or settings, and the clipboard copy that the desktop performs, are frontend events; headless automation uses the engine commands directly for applying, capturing and managing the gallery.

## Search for effects and presets

Select one or more layers, open Quick Launcher and start typing part of a name. Results appear below the search field, grouped under **Effects** (blue dot, including plug-ins) and **Presets** (red dot). Favorites appear first inside each group, and the search also accepts legacy names and initials: for example, `gb` finds **Gaussian Blur**.

- **Effects** and **Plug-ins** are offered for layers that have an effects stack.
- **Text animation presets** are offered only when every selected layer is a text layer.
- **Presets** include built-in presets and your own `.ecpreset` files.
- **Results shown per search** is configurable in Quick Launcher Settings (5–50, default 14).

Press **↑** / **↓** to choose a result and **Enter** to apply it; applying closes the launcher. You can also click a result to apply it. Click the **star** beside a result to add or remove it from Favorites.

When the search field is empty, Quick Launcher lists your Favorites grouped by kind.

![Quick Launcher search with Gaussian Blur selected](images/quick-launcher/quick-launcher-search.png)

## Capture and manage snapshots

The camera icon captures the active composition's current frame at its **full composition resolution** (for example 1920×1080 in a Full HD composition, regardless of the viewer zoom or playback resolution) as a PNG over the composition background. The capture is stored in the Snapshots folder next to the launcher settings, together with its project, composition, frame time, dimensions and frame rate. Capture also works when no layer is selected.

The gallery icon opens **Snapshots**:

- The list on the left shows thumbnails; the panel on the right previews the selected capture and its details.
- **Export** saves the PNG to a location you choose.
- **Delete** removes the capture and its file. You can also press **Delete** with a capture selected.
- **Copy** puts the capture on the system clipboard. **Ctrl+C** (Cmd+C on macOS) also copies the selected capture.
- **Close** closes the gallery.

![Snapshots gallery with one capture selected](images/quick-launcher/quick-launcher-snapshots.png)

## Configure settings, favorites and shortcuts

Open **Quick Launcher Settings** with the gear icon:

- **Results shown per search** sets how many results a search lists (5–50, default 14).
- **Activation shortcut** opens the shortcut builder for the key that opens Quick Launcher.
- **Favorites and shortcuts** lists your favorites. **Set shortcut** gives a favorite a direct shortcut that applies it to the selected layers without opening Quick Launcher. **Remove** removes a favorite.

The shortcut builder has **Ctrl**, **Win** (shown as **Cmd** on macOS), **Alt** and **Shift** modifier buttons and a box for one letter or digit. A shortcut combines one or two modifiers with that key, so it has two or three keys in total (for example `Ctrl+K` or `Ctrl+Shift+K`). **Save** refuses an incomplete combination, a shortcut already used by another command, the activation shortcut, or another favorite, and shows an “already in use” notice. **Cancel** closes the builder without saving, and **Clear shortcut** removes a favorite's direct shortcut.

Favorites are saved in the launcher settings and rank above other matches in every search.

![Quick Launcher Settings showing activation, result count and favorites](images/quick-launcher/quick-launcher-settings.png)

![Shortcut builder editing a favorite's direct shortcut](images/quick-launcher/quick-launcher-shortcut-builder.png)

## Shape keyframes: easing, bounce and custom curves

Select two or more keyframes and open Quick Launcher. The search field now reads **N keyframes selected — search curve presets**, and the launcher switches to keyframe mode:

- A horizontal row of curve **cards** replaces the result list. Use **←** / **→** (or **↑** / **↓**) to move between cards, and **Home** / **End** to jump to the first or last card. Clicking a card also selects it.
- Type in the search field to filter the cards, for example `bounce` or `custom`.
- The **Preview** panel shows a small animated object using the selected curve.
- **Enter**, **Space** or the blue **Apply Easing** / **Apply Bounce** button applies the selected card and closes the launcher.

![Keyframe mode with an easing card selected](images/quick-launcher/quick-launcher-keyframe-easing.png)

### Easing cards

Easing cards ease the sides of the selected keyframes. The right panel describes the selected curve and its **Easing** badge. Drag the handles in the custom editor or choose a preset card to set the motion, then apply.

### Bounce cards

Bounce cards add intermediate keyframes between the selected end keys instead of only changing the end handles. They carry a **Keys** badge and the panel says how many keys each span adds.

- **Squash & stretch** (bounce cards only) also animates the layer's Scale in sync with the bounce contacts and rebounds.
- **Amount** scales both X and Y together from 0% to 300% (default 100%). At 0% the squash and stretch deformation is neutral and no Scale keys are generated.
- After applying a bounce, all original and generated keys on the affected properties are selected, so you can adjust their timing right away. The whole change is one Undo step.
- Applying **Linear**, an easing card or another curve after a bounce removes the generated bounce keys first and eases the surviving original endpoints. Applying another bounce replaces the previous bounce's generated keys.

![Bounce card with Squash & stretch and Amount options](images/quick-launcher/quick-launcher-keyframe-bounce.png)

### Custom curve editor

Select the **Custom Curve** card at the end of the row (or press **End**) to edit your own curve in the left plot:

1. Drag the two base handles at the start and end of the plot, or focus a handle and use the arrow keys. Hold **Shift** while using the arrow keys for larger steps. The readout below the plot shows the outgoing and incoming handle influence and speed.
2. Click **Add key**, then click inside the plot to place a point on the curve. The tool ends after placing the point. Clicking **Add key** again, pressing **Escape**, or clicking outside cancels the tool; clicking outside also closes the launcher.
3. Click an added point to select it. Drag it (or focus it and use the arrow keys) to move it, and press **Delete** or **Backspace** to remove it.
4. A selected added point shows its own **incoming** and **outgoing** handles. Drag them or use the arrow keys to shape the curve on each side of the point.
5. Choose how the selected point's handles move together, just below the plot:
   - **Symmetric** mirrors the two handles around the point, like a smooth tangent.
   - **Individual** lets you move the incoming and outgoing handles separately.
   The choice is stored per added point.
6. Click **Add** to save the current curve to your curve list. The new card appears in the row with an inline name field: type a name and press **Enter** to commit it, or **Escape** to keep the default name. Saved curves are kept in the launcher settings.

Saved user curves appear in the card row after the built-in presets. Only user curves show the small corner buttons: the **pencil** edits that saved curve's shape in place, and the **X** deletes it. Built-in preset cards do not have these buttons.

![Custom curve saved as My Curve with an added point and its handles](images/quick-launcher/quick-launcher-custom-curve.png)

## Keyboard quick reference

| Action | Keys |
|---|---|
| Open Quick Launcher | **Ctrl+Space** (Windows/Linux) or **Cmd+Space** (macOS), or **Edit ▸ Quick Launcher…** |
| Close the launcher | **Escape** or click outside |
| Choose a search result | **↑** / **↓**, then **Enter** |
| Move between curve cards | **←** / **→** / **↑** / **↓**, **Home**, **End** |
| Apply the selected curve card | **Enter**, **Space** or **Apply Easing** / **Apply Bounce** |
| Cancel the Add key tool | **Add key** again, **Escape**, or click outside (which closes the launcher) |
| Adjust a focused handle or added point | Arrow keys; hold **Shift** for larger steps |
| Remove a selected added point | **Delete** or **Backspace** |
| Copy a selected snapshot in the gallery | **Ctrl+C** (Cmd+C on macOS) or **Copy** |
| Delete a selected snapshot in the gallery | **Delete** key or **Delete** button |

All controls can receive keyboard focus and show a focus outline. The status line below the editor announces the selected curve, the Add key hint and any error message.

