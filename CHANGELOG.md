# Anvil CSG Beta Changelog

This changelog collects user-facing changes announced during the Anvil CSG beta. Some early Discord announcements did not include an exact build number, so those changes are grouped under **Early beta updates** rather than assigned an invented version.

Experimental work that was never distributed, internal implementation details, and abandoned approaches are intentionally omitted.

## Unreleased

These changes are implemented for the next beta build but are not assigned a public version number yet.

### UV2 and light baking

- Added **Anvil BSP (Recommended)**, a fully managed UV2 generator designed for CSG brush surfaces.
- Improved UV2 generation for curved arches, hallways, cylinders, stairs, and other generated brush shapes.
- Reduced fragmented charts, unnecessary seams, and wasted lightmap pages.
- Fixed overlapping UV2 on curved and 90-degree arc geometry.
- Fixed duplicated internal faces in generated arches and curved hallways.
- Added independent UV2 source selection for brushes and prefabs.
  - No Unwrap
  - Unity Default
  - Unity Xatlas
  - Keep Existing UV2 for prefabs
- Removed the custom native Anvil xatlas DLL. Supported xatlas workflows now use Unity's implementation.
- Replaced the old Same Texel Size workflow with independent brush and prefab texel-density controls.
- Added optional separate brush and prefab lightmap page pools.
- Removed unnecessary renderer isolation that could produce many mostly empty lightmaps.
- Improved preservation and validation of authored prefab UV2.
- Fixed false overlap, degenerate-chart, padding, and texel-density warnings on valid Unity-generated UVs.
- Added final-atlas validation for genuine overlap, invalid UVs, insufficient padding, and out-of-bounds charts.
- Fixed workspace lightmap resolution values drifting away from the selected value.
- Improved lightmap packing for requested page sizes and densities.

### Check Map and repair

- Fixed Check Map reporting every editable brush as missing UV2 after scripts recompiled.
- Repair UV2 now repairs generated map assets without starting a light bake.
- Repair UV2 refreshes generated map instances and rescans the report automatically.
- Failed repairs preserve the previous generated map.
- Fixed stale UV2 warnings remaining after a successful repair.
- Fixed source signatures ignoring changes to decals, terrains, prefabs, reflection probes, and light probe volumes.
- Improved repair-state cleanup so later builds do not accidentally reuse a targeted repair profile.

### Workspace and editing

- Fixed Shift-drag vertex marquee selection deselecting the active brush and hiding its handles.
- Added multi-brush UV editing.
- UV Fit, alignment, centering, and reset are calculated independently for each selected brush face.
- Added Fit, Center, Left, Right, Top, Bottom, and Reset controls to Group UV editing.
- Fixed clicking Done after UV alignment shifting textures a second time.
- Fixed straight-stair scaling not updating Stair Options dimensions and generated step counts.
- Fixed NoDraw and transparent water brushes incorrectly removing faces from neighboring solid geometry.
- Fixed No Shadows brushes still producing hidden or NoDraw shadow blockers.
- Added **Reset All Workspace Settings** with confirmation.
- Updated clean-install workspace defaults to the recommended editing setup.

### Lighting and build UX

- Redesigned Light Settings with clearer sections and context-sensitive controls.
- Added presets for directional, point, spot, and area lights.
- Added temperature, tint, brightness, indirect multiplier, source size, cookie, and shadow controls.
- Light presets now apply immediately when selected.
- Directional lights default to a 1-degree shadow angle while remaining user editable.
- Added advanced direct, indirect, and ambient-occlusion denoiser and filter controls.
- Removed obsolete Anvil API warnings on supported Unity versions.
- Added elapsed time and ETA to Quick Build and Build Map progress.

### Reliability

- Fixed repeated `Dereferencing nullptr PPtr` errors caused by stale reflection and generated-object references.
- Improved interrupted light-bake and domain-reload recovery.
- Improved restoration of temporary skybox, reflection, renderer, and suppression state after baking.
- Improved transactional map generation so failed builds do not replace the last working generated map.
- Improved API compatibility across Unity 6.0 through Unity 6.7.

## Beta 3.2

### Unity compatibility and safeguards

- Added the API Safeguard window for checking the active Unity version, compatibility paths, compiler warnings, and errors.
- Added compatibility handling for Unity 6.0 through Unity 6.7 API changes.
- Fixed obsolete object-ID and EntityId warnings across Unity versions.
- Improved compatibility for light probes, lightmapping, and editor lifecycle APIs.
- Improved Built-in Render Pipeline and URP compatibility.
- Fixed utility windows and API checks temporarily disabling editable brushes or exposing the generated map.

### Map checking and recovery

- Expanded Check Map into a complete Map Health report.
- Added a live green, yellow, red, or pending status indicator to Check Map.
- Map Health refreshes after editing settles without scanning during active transformations.
- Added **Fix All Safe Issues** for deterministic, non-destructive repairs.
- Added **Select Manual Issues** for problems requiring user decisions.
- Safe bulk repairs create a recovery checkpoint and one Unity Undo operation.
- Added confirmed actions for removing missing scripts and deleting orphaned decals.
- Improved detection of invalid brushes, stale meshes, broken UV2, missing materials, terrain problems, decal problems, and build-blocking scripts.
- Improved Build Map preflight messages and recovery options.

### Build, UV2, and lighting

- Fixed lightmap page-size and texel-density settings not being followed correctly.
- Lightmap packing fills the requested page and creates additional pages instead of shrinking everything into a small corner.
- Added separate prefab UV2 generation and packing instead of combining prefab UV2 with brush geometry.
- Added prefab UV2 controls for unwrap method, padding, page size, texel density, and high-quality packing.
- Added Anvil xatlas and Unity Default unwrap support for complex prefabs.
- Valid authored prefab UV2 is preserved before repair methods are attempted.
- Added safer fallback handling for degenerate or difficult prefab meshes.
- Added Same Texel Size to keep generated geometry at consistent lightmap density. This workflow was later replaced by independent brush and prefab density controls.
- Improved UV2 validation and reporting for complex meshes.
- Parallelized safe brush UV2 preparation during map builds.
- Improved lightmap packing performance while keeping Unity object operations on the main thread.

### Materials and decals

- Material Paint now clicks through NoDraw faces hidden by View Filters.
- Added direct material selection for newly created brushes without entering Paint mode.
- New brushes can inherit the selected brush or face material.
- Added drag and drop from the material palette directly onto brush faces.
- Improved decal movement and projection responsiveness.
- Decals can project across multiple nearby brushes instead of being limited to one object.
- Improved decal behavior around corners and 90-degree surfaces.
- Added visible markers for orphaned decals.
- Improved automatic recovery and retargeting of orphaned decals.

### Brush creation and editing

- Added Hammer-style provisional primitive creation.
- Newly drawn primitives remain adjustable in every viewport until Enter confirms them.
- Escape cancels provisional creation without leaving unwanted geometry.
- Perspective shows an adjustable ghost preview with working transform gizmos.
- Added an option for new primitives to match the selected brush depth and position on the hidden axis.
- Extended provisional creation to supported primitive and generator tools.
- Fixed Undo and Redo for regenerated and provisional brushes.
- Fixed hollowed cylinders producing open or capless ends.
- Added **Apply NoDraw to Matching Contact Faces** for overlapping selected brushes.
- Contact-face NoDraw works from multi-brush and component selections.
- Newly created brushes use the currently selected or inherited material.

### Visibility, selection, and transforms

- Added H to temporarily hide the selection.
- Added I to isolate the selection.
- Added U to reveal all temporarily hidden content.
- Improved grouped prefab and entity bounds so complete selections can be dragged reliably.
- Improved grabbing and moving reflection probes and light probe volumes.
- Fixed prefab transforms waiting for another mouse movement before repainting.
- Escape cancels active gizmo transformations before affecting side panels or selection.
- Prevented zero-length rulers from being created.
- Reworked Magnet Snap with more accurate targets, screen-space thresholds, and stable target retention.
- Improved corner, edge, and face-contact snapping.
- Magnet placement remains exact regardless of viewport zoom.

### Workspace and settings

- Reorganized Anvil Settings into clearer sections with descriptions for new users.
- Added separate brush-body dragging settings for Perspective and 2D views.
- Added configurable ghost-preview flags for Top, Front, Side, and Perspective.
- Views without ghost previews move the real solid brush live.
- Added optional selected-object tinting in orthographic views.
- Added Lines and Hammer-style Dots grid modes.
- Added Hammer, Unity, and Custom orthographic background presets.
- Added optional colored X, Y, and Z world-origin lines.
- Improved dot-grid visibility and rendering performance.
- Fixed popups and floating editor windows incorrectly switching Anvil to generated-map output.
- Improved workspace repainting while moving prefabs and other Unity entities.

### Perspective view

- Reworked Perspective camera and rendering controls.
- Added Editor, Scene, and Unlit shading modes.
- Added independent Skybox and Preview Lighting controls.
- Added a stable editor-lighting mode for consistent brush visibility.
- Added camera direction presets, projection controls, framing, and reset actions.
- Added an optional UV checker preview.
- Improved selected-brush tint, wireframe visibility, and visual feedback.
- Improved Perspective grid rendering and shader compatibility.

## Beta 3.1

### Brushes

- Fixed Hollow on normal and rotated cylinders.
- Blocked Hollow on unsupported generated brushes such as stairs, arches, and arcs.
- Fixed cancellation for cylinder, cone, and other primitive setup windows.
- Added safer validation when vertex editing creates invalid geometry.
- Added linear arrays with direction, spacing, and vertical offsets.
- Added an option to disable dragging brushes by their body and require the gizmo.

### Selection

- Added marquee selection for vertices, edges, and faces in 2D views.
- Clicking empty space clears component selection.
- Added a setting to show components only on selected brushes or across all visible brushes.
- Fixed moving an individually selected member of a group.
- Fixed grouped prefab selection and dragging.
- Fixed selected prefabs accidentally moving brushes behind them.
- Fixed Undo and Redo using the Unity workspace instead of the Anvil workspace.

### Orthographic editing

- Added lightweight ghost previews while moving, scaling, or rotating in Top, Front, and Side views.
- Brush geometry rebuilds once when the transform is confirmed.
- Escape cancels the transform and restores the original state.
- Added optional automatic orthographic camera recentering after moving in Perspective.
- Improved grid snapping during resize operations.

### Magnet Snap and decals

- Added a responsive ghost preview for Magnet Snap.
- Magnet Snap commits only when a valid target is found.
- Decals can be moved from 2D views.
- Orphaned decals attempt to reconnect to valid nearby geometry.
- Added Decals to View Filters with visibility state and count.

### Ruler

- Each orthographic view keeps its own ruler chain.
- Added perimeter and area totals inside the active view.
- Escape clears the ruler in the hovered view without changing tools.
- Added Clear Current and Clear All ruler actions.

### Workspace and UI

- Added a selected-brush inspector.
- Improved the Terrain, Material Paint, and Build layouts.
- Fixed Terrain tool state and Escape behavior.
- Fixed several floating-window, cancellation, and popup errors.
- Improved detached and fullscreen workspace behavior.
- Added clearer tool-state and selection feedback.

### Prefabs and builds

- Grouped prefabs build as one merged render mesh.
- Restored separate prefab UV2 and lightmap packing.
- Restored prefabs when rebuilding a map through AnvilMapBuild in another scene.
- Fixed reflection and skybox restoration errors during lighting builds.
- Restored the default skybox reflection option.
- Improved build progress, cancellation, and main-thread safety.

### Performance

- Improved Perspective performance with large selections.
- Reduced unnecessary orthographic wireframe rebuilding.
- Improved large-map startup and prewarming.
- Added map-preparation progress and estimated time.
- Reduced unnecessary work while the workspace is idle.
- Improved large copy and paste operations.
- Improved stability after large Undo and Redo operations.

## Early beta updates

The following public-facing changes were recovered from Discord posts that did not contain an exact beta version.

### Tools and input

- Added Q and E vertical Perspective camera movement.
- F focuses in Perspective and orthographic views.
- Added configurable W, E, and R Move, Rotate, and Scale gizmo switching.
- Added missing configurable shortcuts, shortcut search, isolation, and view controls.
- Added Duplicate in Place.
- Escape exits brush, entity, paint, decal, and terrain tools more reliably.
- Brush and entity creation can remain active after placing an object.
- Added an option to keep creating brushes or return to Select after placement.
- Fixed conflicting brush, entity, paint, and decal tool states.
- Added an option to stop Ctrl + LMB material sampling from opening Brush Paint.

### Selection and groups

- Improved selection of overlapping and enclosed brushes.
- Alt cycling keeps the chosen lower brush selected when dragging.
- Non-Anvil objects no longer steal brush-tool drags.
- Fixed generated primitives selecting one wedge instead of the complete primitive.
- Fixed nested brush-group and prefab-group selection.
- Double-click can select a member inside a normal group.
- Deleting a drilled group member deletes only that member.
- Fixed a state where entities remained selectable but brushes could not be selected.
- Improved Perspective performance with larger selections.
- Fixed prefab selection tint clipping.
- Added configurable selection colors.
- Added map-wide vertex dots and Shift-drag marquee selection across brushes.

### Brush editing

- Fixed orthographic resize skipping the original grid position.
- Added stronger grid snapping for brush, face, edge, and vertex editing.
- Invalid vertex edits recover instead of leaving broken geometry.
- Extreme scaling can no longer leave a degenerate brush behind.
- Face editing in orthographic views blocks unsafe edge-on faces.
- Hollow supports arbitrary convex and non-axis-aligned brushes.
- Added Keep Cutter to Carve.
- Carve can mark newly created inward faces as NoDraw.
- Added a lower-cost Magnet Snap ghost preview.
- Added a general Curvature modifier for walls and brush assemblies.
- Fixed the duplicated Width field in Bevel.

### Materials and UV

- Paint mode disables conflicting tools and is restricted to Perspective.
- Added a clear Paint Mode indicator in Perspective.
- Fixed hidden paint state caused by Ctrl + click.
- UV adjustment buttons repeat while held at a controlled speed and update in real time.
- Improved face and group UV editing.
- Cleaned up inconsistent UV context-menu locations.
- Fixed Texture Lock Off so unlocked textures update while a brush moves.
- Fixed destroyed UV projection when rotating long, thin brushes.
- The selected material can be applied automatically to new brushes.
- Fixed Alt + LMB texture alignment outside Face mode.
- Repaired Unity Default UV2 fallback and padding rounding.
- Confirmed standard Amplify Shader Editor materials work with Anvil UV controls.

### Prefabs

- Added prefab preview orbit and scroll zoom.
- Fixed prefab preview appearance when zoomed out.
- Added prefab instance editing for scale, materials, pivot, and overrides.
- Brushes and brush groups can be saved as reusable Unity prefabs.
- New brush prefabs are registered automatically in the Prefab tab.
- Grouped prefabs build into merged meshes.
- Prefab UV2 is kept separate from brush and decal UV2.
- Compatible prefabs share prefab-only lightmap pages.
- Fixed prefab lightmap padding and page usage.
- Fixed prefab copy and paste losing static state and modifications.
- Shadows are enabled by default for new prefabs.
- Added No Shadows to prefab context menus.
- Prefabs are included in reflection-probe baking.
- Prefab lighting and probe data are carried into generated maps.

### Decals

- Reworked decals around connected volume projection.
- Decal fragments no longer bridge disconnected surfaces.
- Fixed decal numeric input fields.
- Added fixed-size decal resizing in orthographic views.
- Improved decal refresh and recovery after brush changes.

### Builds, lighting, and UV2

- Added Quick Build and Configure and Build choices.
- Quick Build shows progress and status in the workspace.
- Improved Build window layout and readability.
- Generated Build Map geometry is hidden while editing.
- Fixed returning from a build to a docked Anvil workspace.
- Restored editable brushes correctly after viewing build output.
- Fixed prefab-only UV2 packing and page filling.
- Added direct, indirect, and environment bake sample controls with tooltips.
- Added Direct Light Influence.
- Added Perspective Lit and Unlit modes.
- Fixed the black NoDraw artifact in Perspective while keeping NoDraw excluded from generated render meshes.

### Workspace and UI

- Improved material and prefab sidebar layout.
- Added search fields with visible text carets.
- Empty material and prefab palettes keep useful rows visible.
- Fixed Local Area popup text clipping.
- Added an option to disable workspace view tips.
- Added orthographic coordinate labels.
- Added Metric, Imperial, and Hammer Unit display modes.
- Added unit-aware grid presets.
- Added an orthographic camera-icon visibility option.
- Improved Perspective grid hierarchy and distance fading.
- Rulers remain persistent and show connected totals.
- Added an option to hide generated-primitive regeneration warnings.
- Clarified that the NoDraw toolbar button assigns NoDraw to newly created brushes.

### Terrain and performance

- Escape exits Terrain editing without closing or breaking the Terrain panel.
- Improved large copy, paste, and grouped duplication.
- Improved Perspective rendering with larger mixed selections.
- Reduced Magnet Snap preview work.
