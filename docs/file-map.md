# File map

Update this when you add, move or remove a source file.

```
macshot/
├── main.swift                          # App entry point
├── AppDelegate.swift                   # App lifecycle, status bar, hotkey, capture orchestration
│
├── Model/
│   ├── Annotation.swift                # Data model + drawing for all annotation types
│   └── LenientDecoding.swift           # Backward/forward-compatible Codable helpers
│
├── Capture/
│   ├── ScreenCaptureManager.swift      # Multi-screen capture via ScreenCaptureKit (async/await)
│   ├── RecordingEngine.swift           # Screen recording to durable MP4 originals
│   ├── ScrollCaptureController.swift   # Scroll capture with SAD-based stitching
│   ├── ScrollFrameAnalyzer.swift       # Pure pixel comparison: frozen header + scrollbar detection
│   ├── GIFExporter.swift              # Edited timeline → timestamped GIF frames
│   ├── GIFEncoder.swift               # Bounded-memory streaming GIF writer
│   ├── CursorTelemetry.swift          # Pointer/click/key data file format + media-clock view (CursorRecording)
│   ├── CursorTelemetryRecorder.swift  # Samples the pointer during a take (no permissions needed)
│   ├── CursorMotion.swift             # Spring smoothing, idle/typing hiding, click timing
│   ├── VideoSceneGeometry.swift       # Canvas/frame layout, camera path (zooms), auto-zoom planner
│   ├── VideoSceneRenderer.swift       # Per-frame Core Image scene: frame, camera, cursor, overlays, webcam
│   ├── VideoSceneBuilder.swift        # Main-actor snapshot builder: background art, sprites
│   ├── KeystrokeTimeline.swift        # Keystroke labels + caption segmentation/SRT
│   ├── VideoCameraRecorder.swift      # Separate webcam file aligned to the screen clock
│   └── VideoCaptionTranscriber.swift  # On-device speech → caption words
│
├── Services/
│   ├── ImageEncoder.swift              # PNG/JPEG/HEIC/WebP encoding, clipboard copy, resolution scaling
│   ├── BeautifyRenderer.swift          # Gradient frame / background beautification (linear + mesh gradients)
│   ├── AutoRedactor.swift              # PII regex detection + Vision OCR → redaction annotations
│   ├── TranslationOverlay.swift        # OCR → translate → overlay annotations
│   ├── TranslationService.swift        # Google Translate API wrapper
│   ├── VisionOCR.swift                 # Vision text recognition request factory
│   ├── HotkeyManager.swift            # Global keyboard shortcut (Carbon RegisterEventHotKey)
│   ├── KeyboardShortcutMatcher.swift   # Layout-aware character matching for shortcuts
│   ├── ToolShortcutManager.swift       # Single-key overlay tool shortcuts
│   ├── EditorCommandShortcutManager.swift  # Configurable undo/redo chords
│   ├── FilenameFormatter.swift         # Filename templates ({date}, {window}, {random}, …)
│   ├── SettingsPortability.swift       # Settings export/import + the secret filter
│   ├── LanguageManager.swift           # Locale resolution + L("…") lookup, English fallback for untranslated keys
│   ├── EditorExportCommand.swift       # Fixed video-editor export chords (⌘S, ⇧⌘S, ⌘E, ⇧⌘E)
│   ├── ExportPresetShortcutStore.swift # Per-preset editor shortcuts + the reserved-chord list
│   ├── Export/                         # ExportRun/ExportQueue/ExportStages (preset export engine), ExportRecords, ExportRemoteSync, ExportLocalDestination, FreeDestinationPicker, ExportCloudflareSupport
│   ├── ScreenshotHistory.swift         # Local history in ~/Library/Application Support/
│   └── SaveDirectoryAccess.swift       # Security-scoped bookmark for save directory
│
├── Upload/
│   ├── UploadPayload.swift             # Streamed upload bodies (chunking, incremental SHA256, multipart on disk)
│   ├── PreparedUploadBody.swift        # On-disk owned upload body, UploadJob quit-drain, UploadTransport (provider-neutral)
│   └── Cloudflare*.swift               # Cloudflare account (Keychain), Stream/Images clients, tus, export service (`#if !OFFLINE`)
│
├── UI/
│   ├── Overlay/
│   │   ├── OverlayView.swift           # Base canvas: selection, drawing, annotation rendering, input routing
│   │   ├── OverlayView+Popovers.swift  # Popover factories + auto-redact/translate action helpers
│   │   ├── OverlayView+Recording.swift # Recording HUD, mouse highlight monitor
│   │   ├── OverlayView+ScrollCaptureHUD.swift  # Scroll capture progress bar + stop button
│   │   ├── OverlayView+WindowSnapping.swift    # Window detection + snap highlight drawing
│   │   ├── OverlayWindowController.swift       # One per screen: fullscreen borderless overlay window
│   │   └── ColorWheelRenderer.swift    # Radial color wheel for right-click quick color pick
│   │
│   ├── Editor/
│   │   ├── EditorView.swift            # OverlayView subclass: NSScrollView mode, no selection chrome
│   │   ├── DetachedEditorWindowController.swift  # Standalone editor window (resizable, titled)
│   │   ├── EditorTopBarView.swift      # NSView with crop, flip, zoom buttons
│   │   ├── CenteringClipView.swift     # NSClipView subclass that centers document when smaller than clip
│   │   ├── VideoEditorWindowController(+Export).swift  # Studio video editor window, actions, exports
│   │   └── Video/                      # Editor document, playback, planner, exporter, inspector, stage, timeline; Export* = preset model/store, popover (model + view), split button, completion toasts
│   │
│   ├── Toolbar/
│   │   ├── ToolbarDefinitions.swift    # ToolbarButtonAction enum, ToolbarButton struct, ToolbarLayout constants
│   │   ├── ToolbarButtonView.swift     # NSView for a single toolbar button (hover, press, selection states)
│   │   ├── ToolbarStripView.swift      # NSView container for horizontal/vertical button rows
│   │   └── ToolOptionsRowView.swift    # NSView-based tool options bar (sliders, segments, text formatting)
│   │
│   ├── Tools/
│   │   ├── AnnotationToolHandler.swift # AnnotationToolHandler + AnnotationCanvas protocols, shared helpers
│   │   ├── PencilToolHandler.swift     # Freeform draw with Chaikin smoothing
│   │   ├── MarkerToolHandler.swift     # Highlighter (semi-transparent wide stroke)
│   │   ├── LineToolHandler.swift       # Straight line with 45° snap
│   │   ├── ArrowToolHandler.swift      # Arrow with styles (single, thick, double, open, tail)
│   │   ├── RectangleToolHandler.swift  # Rectangle with corner radius, fill style, line style
│   │   ├── FilledRectangleToolHandler.swift  # Opaque filled rectangle (redact)
│   │   ├── EllipseToolHandler.swift    # Ellipse with fill style
│   │   ├── PixelateToolHandler.swift   # Pixelate region
│   │   ├── BlurToolHandler.swift       # Gaussian blur region
│   │   ├── LoupeToolHandler.swift      # Click-to-place 2x magnifier
│   │   ├── MeasureToolHandler.swift    # Pixel ruler with 45° snap
│   │   ├── NumberToolHandler.swift     # Auto-incrementing numbered circle
│   │   ├── StampToolHandler.swift      # Emoji/image stamp + StampEmojis data
│   │   ├── ScopedUndoTextView.swift    # NSTextView with view-owned undo history
│   │   └── TextEditingController.swift # Text tool: NSTextView lifecycle, formatting, commit, cancel
│   │
│   ├── Popover/
│   │   ├── PopoverHelper.swift         # Static helper for showing/dismissing NSPopovers
│   │   ├── ColorPickerView.swift       # Custom color picker: swatches, HSB gradient, opacity, custom slots
│   │   ├── ListPickerView.swift        # Reusable list picker with checkmark selection
│   │   ├── EmojiPickerView.swift       # Emoji grid with category tabs
│   │   └── GradientPickerView.swift    # Beautify gradient style swatch grid
│   │
│   └── Windows/
│       ├── PinWindowController.swift          # Floating always-on-top pinned screenshot
│       ├── FloatingThumbnailController.swift  # Auto-dismiss thumbnail after capture
│       ├── PreferencesWindowController.swift  # Settings: General, Tools, Recording tabs
│       ├── OCRResultController.swift          # Text recognition results window with translation
│       ├── HistoryOverlayController.swift     # Recent captures visual overlay panel
│       ├── UploadToastController.swift        # Progress/success/error toast (also used for export and failure toasts)
│       ├── RecordingControlView.swift         # Click-through recording control overlay
│       ├── RecordingToastView.swift           # Toast notification after recording completes
│       ├── CountdownView.swift                # Delay capture countdown display
│       ├── ExportSettingsTabView.swift        # Settings ▸ Export: presets, folders, shortcut recorder (model: ExportSettingsModel)
│       ├── CloudflareSettingsView.swift       # Settings ▸ Cloudflare account (`#if !OFFLINE`)
│       └── PermissionOnboardingController.swift  # First-run permission guide
│
├── Info.plist
├── Assets.xcassets/
└── Base.lproj/Main.storyboard
```
