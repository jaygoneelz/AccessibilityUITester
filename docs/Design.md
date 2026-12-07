# Accessibility UI Tester: Design

This document describes the structure and runtime behaviour of the tool as implemented in
`Assets/_AccessibilityTester/Runtime` and `Assets/_AccessibilityTester/Editor`. It was derived from
the C# source only. Every class, method and field named below exists in that source; where the
code does not settle a question, the document says so instead of filling the gap.

Paths below are relative to `Assets/_AccessibilityTester/`.

---

## 1. Component diagram

Two assemblies:

- **`AccessibilityTester.Runtime`** (`Runtime/AccessibilityTester.Runtime.asmdef`). No platform
  restriction, `autoReferenced: true`.
- **`AccessibilityTester.Editor`** (`Editor/AccessibilityTester.Editor.asmdef`). `includePlatforms:
  ["Editor"]`. References the Runtime assembly (GUID `5f85f6ac…` resolves to
  `Runtime/AccessibilityTester.Runtime.asmdef.meta`).

Each module is split the same way. A **Runtime** class holds the logic, and an **Editor** `*Module`
class subscribes to a `CoreManager` event and calls that logic. `AccessibilityTesterWindow` is the
only UI and only ever talks to `CoreManager`. The one exception is the "Revert Font Scale" button,
which calls `FontScalerModule.Revert()` directly.

Dashed boxes are compiled only when `ACCESSIBILITY_TESTER_URP` is defined.

```mermaid
flowchart LR
    subgraph EDITOR["AccessibilityTester.Editor (Editor-only assembly)"]
        direction TB
        Window["AccessibilityTesterWindow<br/>(EditorWindow)"]
        Core["CoreManager<br/>(event dispatcher)"]
        Fps["FpsLogger<br/>(static, InitializeOnLoad)"]
        CMM["ContrastMeterModule"]
        RWM["ReportWriterModule"]
        FSM["FontScalerModule"]
        Stress["StressTestSceneGenerator<br/>(dev-only menu items)"]
        subgraph EURP["#if ACCESSIBILITY_TESTER_URP"]
            SCM["ShaderControllerModule"]
        end
    end

    subgraph RUNTIME["AccessibilityTester.Runtime"]
        direction TB
        subgraph COMMON["Common"]
            GHU["GraphicHierarchyUtility"]
        end
        subgraph CM["Contrast Meter"]
            CMR["ContrastMeterRuntime<br/>(MonoBehaviour)"]
            WCAG["WcagContrastUtility"]
        end
        subgraph RW["Report Writer"]
            SRS["SceneReportScanner<br/>(+ nested CompositeRenderCache)"]
            THR["AccessibilityThresholds<br/>(ScriptableObject)"]
            REP["SceneReport / ElementReport"]
        end
        subgraph FS["Font Scaler"]
            FSU["FontScalerUtility"]
        end
        subgraph SC["Shader Controller"]
            CMRef["CVDMatrixReference"]
            subgraph RURP["#if ACCESSIBILITY_TESTER_URP"]
                Feat["CVDRendererFeature<br/>(ScriptableRendererFeature)"]
                CVDP["CVDPass (internal)"]
                Blur["LowVisionBlurPass (internal)"]
            end
        end
    end

    Window --> Core
    Window --> CMM
    Window --> RWM
    Window --> FSM
    Window -.-> SCM
    Window --> THR
    Window --> Fps

    CMM --> Core
    RWM --> Core
    FSM --> Core
    SCM -.-> Core

    CMM --> CMR
    RWM --> SRS
    RWM --> THR
    RWM --> REP
    FSM --> FSU
    SCM -.-> Feat

    CMR --> GHU
    CMR --> WCAG
    SRS --> GHU
    SRS --> WCAG
    SRS --> THR
    SRS --> REP

    Feat -.-> CVDP
    Feat -.-> Blur
    Feat -.-> CMRef

    classDef gated stroke-dasharray: 5 5
    class SCM,Feat,CVDP,Blur gated
    style EURP stroke-dasharray: 5 5
    style RURP stroke-dasharray: 5 5
```

### What sits behind `#if ACCESSIBILITY_TESTER_URP`

| File | Gated scope |
|---|---|
| `Runtime/ShaderController/CVDRendererFeature.cs` | Whole file |
| `Runtime/ShaderController/CVDPass.cs` | Whole file |
| `Runtime/ShaderController/LowVisionBlurPass.cs` | Whole file |
| `Editor/ShaderController/ShaderControllerModule.cs` | Whole file |
| `Editor/Core/AccessibilityTesterWindow.cs` | Partial: `RendererDataPrefKey`, `_shaderControllerModule`, `_rendererData`, `LoadRendererDataFromPrefs()`, `SaveRendererDataToPrefs()`, the module construction and disposal in `OnEnable`/`OnDisable`, and the Renderer Data field plus the CVD and Blur buttons in `OnGUI`. The `#else` branch shows a `HelpBox` saying the Shader Controller is unavailable. |

`CVDMatrixReference` is **not** gated. It compiles in every project, but its only consumer in
Runtime/Editor is the gated `CVDRendererFeature.GetMatrixFor`. Outside those folders, the tests also use it
(`Tests/EditMode/CVDMatrixAccuracyTests.cs`, `Tests/PlayMode/CVDShaderGpuReadbackTests.cs`).

**Where the symbol comes from:** neither asmdef has `versionDefines` or `defineConstraints`. The
symbol is set in `ProjectSettings/ProjectSettings.asset` under `scriptingDefineSymbols`, for the
`Standalone` build target only (`SENTIS_ANALYTICS_ENABLED;ACCESSIBILITY_TESTER_URP`). Based on that
setting, switching the active build target away from Standalone would compile the Shader Controller
out. A package consumer would also have to add the symbol by hand. The C# alone doesn't show
whether that is intended.

**Package references (not fully verified):** the Runtime asmdef references five package
assemblies and the Editor asmdef references two more by GUID. `Library/` is not in this checkout,
so I could not resolve those GUIDs to names. From the `using` directives, the Runtime code needs
uGUI (`UnityEngine.UI`), TextMeshPro (`TMPro`), the Input System (`UnityEngine.InputSystem`, under
`#if ENABLE_INPUT_SYSTEM`), URP (`UnityEngine.Rendering.Universal`) and Core RP
(`UnityEngine.Rendering.RenderGraphModule`). The Editor code uses `UniversalRendererData` and
`TMPro`. Which GUID maps to which package is not confirmed.

**Based on:**

- `Runtime/AccessibilityTester.Runtime.asmdef`, `Editor/AccessibilityTester.Editor.asmdef`
- `Editor/Core/AccessibilityTesterWindow.cs`: `OnEnable`, `OnDisable`, `OnGUI`, `LoadRendererDataFromPrefs`, `SaveRendererDataToPrefs`, `LoadThresholdsFromPrefs`, `SaveThresholdsToPrefs`
- `Editor/Core/CoreManager.cs`: all `Request*` methods and `On*Requested` events
- `Editor/Core/FpsLogger.cs`: `Enabled`
- `Editor/ShaderController/ShaderControllerModule.cs`: constructor, `FindFeature`
- `Editor/ContrastMeter/ContrastMeterModule.cs`: constructor, `EnsureInstanceExists`
- `Editor/ReportWriter/ReportWriterModule.cs`: constructor, `RunScanAndSave`
- `Editor/FontScaler/FontScalerModule.cs`: constructor, `HandleFontScale`, `Revert`
- `Editor/ReportWriter/StressTestSceneGenerator.cs`: `GenerateStressTestElements`, `RemoveStressTestElements`
- `Runtime/ShaderController/CVDRendererFeature.cs`: `Create`, `GetMatrixFor`
- `Runtime/ContrastMeter/ContrastMeterRuntime.cs`: `EvaluateContrastAt`
- `Runtime/ReportWriter/SceneReportScanner.cs`: `Scan`, `BuildReport`, `GetEffectiveBackground`
- `Runtime/Common/GraphicHierarchyUtility.cs`: `FindAncestorGraphic`
- `ProjectSettings/ProjectSettings.asset`: `scriptingDefineSymbols`

---

## 2. Class overview

Notation: `+` public, `-` private, `~` internal, `$` static. Private members are shown only where
they carry the module's main logic.

### 2.1 Core (Editor)

```mermaid
classDiagram
    class AccessibilityTesterWindow {
        <<EditorWindow>>
        -CoreManager _coreManager
        -ShaderControllerModule _shaderControllerModule  «URP»
        -UniversalRendererData _rendererData  «URP»
        -ContrastMeterModule _contrastMeterModule
        -ReportWriterModule _reportWriterModule
        -FontScalerModule _fontScalerModule
        -AccessibilityThresholds _thresholds
        -float _fontScaleFactor
        +ShowWindow()$
        -OnEnable()
        -OnDisable()
        -OnGUI()
        -LoadThresholdsFromPrefs()
        -SaveThresholdsToPrefs()
        -LoadRendererDataFromPrefs()  «URP»
        -SaveRendererDataToPrefs()  «URP»
    }
    class CoreManager {
        +event Action OnToggleCvdSimulationRequested
        +event Action OnToggleBlurRequested
        +event Action OnToggleContrastMeterRequested
        +event Action OnGenerateReportRequested
        +event Action~float~ OnFontScaleRequested
        +RequestToggleCvdSimulation()
        +RequestToggleBlur()
        +RequestToggleContrastMeter()
        +RequestGenerateReport()
        +RequestFontScale(float factor)
        +Dispose()
    }
    class FpsLogger {
        <<static, InitializeOnLoad>>
        +bool Enabled$
        -OnUpdate()$
        -WriteResults()$
    }
    AccessibilityTesterWindow --> CoreManager : creates, calls Request*
    AccessibilityTesterWindow ..> FpsLogger : sets Enabled
    CoreManager ..|> IDisposable
```

`CoreManager.Dispose()` nulls every event. `AccessibilityTesterWindow.OnDisable()` disposes each
module and then the `CoreManager`.

**Based on:** `Editor/Core/AccessibilityTesterWindow.cs` (`ShowWindow`, `OnEnable`, `OnDisable`,
`OnGUI`, `LoadThresholdsFromPrefs`, `SaveThresholdsToPrefs`, `LoadRendererDataFromPrefs`,
`SaveRendererDataToPrefs`), `Editor/Core/CoreManager.cs` (all members),
`Editor/Core/FpsLogger.cs` (`Enabled`, `OnUpdate`, `WriteResults`).

### 2.2 Shader Controller

```mermaid
classDiagram
    class ShaderControllerModule {
        <<Editor, URP only>>
        -CoreManager _coreManager
        -UniversalRendererData _rendererData
        -CVDRendererFeature _cvdFeature
        +ShaderControllerModule(CoreManager, UniversalRendererData)
        +SetRendererData(UniversalRendererData)
        +string CurrentStateLabel
        +bool BlurEnabled
        +Dispose()
        -FindFeature()
        -HandleToggleCvd()
        -HandleToggleBlur()
        -MarkDirtyAndRepaint()
    }
    class CVDRendererFeature {
        <<ScriptableRendererFeature, URP only>>
        -Shader _cvdShader
        -Shader _blurShader
        +CVDType simulationType
        +bool blurEnabled
        +float blurSize
        -Material _material
        -CVDPass _pass
        -Material _blurMaterial
        -LowVisionBlurPass _blurPass
        +Create()
        +AddRenderPasses(ScriptableRenderer, ref RenderingData)
        -GetMatrixFor(CVDType)$ Matrix4x4
        #Dispose(bool)
    }
    class CVDType {
        <<enumeration>>
        None
        Protanopia
        Deuteranopia
        Tritanopia
    }
    class CVDPass {
        <<internal, ScriptableRenderPass, URP only>>
        -Material _material
        +SetMatrix(Matrix4x4)
        +RecordRenderGraph(RenderGraph, ContextContainer)
    }
    class LowVisionBlurPass {
        <<internal, ScriptableRenderPass, URP only>>
        -Material _material
        +SetBlurSize(float)
        +RecordRenderGraph(RenderGraph, ContextContainer)
    }
    class CVDMatrixReference {
        <<static>>
        +Matrix4x4 ProtanopiaMatrix$
        +Matrix4x4 DeuteranopiaMatrix$
        +Matrix4x4 TritanopiaMatrix$
        +ApplyMatrix(Matrix4x4, Vector3)$ Vector3
        +ClampVector(Vector3)$ Vector3
        +SrgbToLinear(float)$ float
        +SrgbToLinear(Vector3)$ Vector3
        +LinearToXyz(Vector3)$ Vector3
        +XyzToLab(Vector3)$ Vector3
        +ComputeDeltaE76(Vector3, Vector3)$ double
    }
    ShaderControllerModule --> CVDRendererFeature : mutates simulationType / blurEnabled
    CVDRendererFeature *-- CVDPass
    CVDRendererFeature *-- LowVisionBlurPass
    CVDRendererFeature ..> CVDMatrixReference : GetMatrixFor
    CVDRendererFeature *-- CVDType : nested
```

`CVDType` is the nested type `CVDRendererFeature.CVDType`. `Create()` resolves the shaders with
`Shader.Find("Hidden/AccessibilityTester/CVDSimulation")` and
`Shader.Find("Hidden/AccessibilityTester/GaussianBlur")` when the serialized fields are empty. Both
names match the `Shader` declarations in `Runtime/Shaders/`. Both passes run at
`RenderPassEvent.AfterRenderingPostProcessing`. In `ComputeDeltaE76`, the CIE76 helpers expect
**linear** RGB input: the method calls `LinearToXyz` directly and does not call `SrgbToLinear`
first.

**Based on:** `Editor/ShaderController/ShaderControllerModule.cs` (constructor, `SetRendererData`,
`FindFeature`, `HandleToggleCvd`, `HandleToggleBlur`, `MarkDirtyAndRepaint`, `CurrentStateLabel`,
`BlurEnabled`, `Dispose`), `Runtime/ShaderController/CVDRendererFeature.cs` (`CVDType`, `Create`,
`AddRenderPasses`, `GetMatrixFor`, `Dispose`), `Runtime/ShaderController/CVDPass.cs` (`SetMatrix`,
`RecordRenderGraph`), `Runtime/ShaderController/LowVisionBlurPass.cs` (`SetBlurSize`,
`RecordRenderGraph`), `Runtime/ShaderController/CVDMatrixReference.cs` (all members).

### 2.3 Contrast Meter

```mermaid
classDiagram
    class ContrastMeterModule {
        <<Editor>>
        -string RuntimeObjectName = "_ContrastMeterRuntime"
        -CoreManager _coreManager
        -ContrastMeterRuntime _runtimeInstance
        +ContrastMeterModule(CoreManager)
        +bool IsActive
        +Dispose()
        -HandleToggle()
        -EnsureInstanceExists()
        -HandlePlayModeStateChanged(PlayModeStateChange)
    }
    class ContrastMeterRuntime {
        <<MonoBehaviour>>
        -bool _hasResult
        -float _lastRatio
        -bool _lastPass
        -Vector2 _lastScreenPosition
        -string _foregroundName
        -string _backgroundLabel
        -Update()
        -WasLeftClickThisFrame(out Vector2)$ bool
        -EvaluateContrastAt(Vector2)
        -OnGUI()
        -EnsureStylesCreated()
    }
    class WcagContrastUtility {
        <<static>>
        +float NormalTextMinRatio = 4.5$
        +float LargeTextMinRatio = 3.0$
        +float EnhancedNormalTextMinRatio = 7.0$
        +float EnhancedLargeTextMinRatio = 4.5$
        +float NonTextMinRatio = 3.0$
        +SrgbChannelToLinear(float)$ float
        +RelativeLuminance(Color)$ float
        +ContrastRatio(Color, Color)$ float
        +PassesNormalText(float)$ bool
        +PassesLargeText(float)$ bool
        +PassesEnhancedNormalText(float)$ bool
        +PassesEnhancedLargeText(float)$ bool
        +PassesNonText(float)$ bool
    }
    class GraphicHierarchyUtility {
        <<static, Common>>
        +FindAncestorGraphic(Transform)$ Graphic
    }
    ContrastMeterModule --> ContrastMeterRuntime : AddComponent, enable/disable
    ContrastMeterRuntime ..> WcagContrastUtility
    ContrastMeterRuntime ..> GraphicHierarchyUtility
```

`ContrastMeterRuntime` has no public API. It is driven entirely by Unity's `Update`/`OnGUI` and by
the module toggling `enabled`.

**Based on:** `Editor/ContrastMeter/ContrastMeterModule.cs` (constructor, `IsActive`,
`HandleToggle`, `EnsureInstanceExists`, `HandlePlayModeStateChanged`, `Dispose`),
`Runtime/ContrastMeter/ContrastMeterRuntime.cs` (`Update`, `WasLeftClickThisFrame`,
`EvaluateContrastAt`, `OnGUI`, `EnsureStylesCreated`), `Runtime/ContrastMeter/WcagContrastUtility.cs`
(all members), `Runtime/Common/GraphicHierarchyUtility.cs` (`FindAncestorGraphic`).

### 2.4 Report Writer

```mermaid
classDiagram
    class ReportWriterModule {
        <<Editor>>
        -string OutputFolder = "AccessibilityReports"
        -float PlayModeSettleSeconds = 10
        -string PendingScanSessionKey
        -string PendingScanRequestedAtSessionKey
        -double PendingScanAbandonAfterSeconds = 120
        -CoreManager _coreManager
        -AccessibilityThresholds _thresholds
        -string _lastReportPath
        -double _settleStartTime
        -bool _waitingForSettle
        +ReportWriterModule(CoreManager, AccessibilityThresholds)
        +SetThresholds(AccessibilityThresholds)
        +string LastReportPath
        +bool ScanInPlayMode
        +Dispose()
        -HandleGenerateReport()
        -OnPlayModeStateChanged(PlayModeStateChange)
        -OnEditorUpdate()
        -RunScanAndSave()
    }
    class SceneReportScanner {
        <<static>>
        -float WhiteTintThreshold = 0.95
        +Scan(AccessibilityThresholds)$ SceneReport
        -ScanCanvas(Canvas, AccessibilityThresholds, List~ElementReport~, CompositeRenderCache)$
        -BuildReport(GameObject, Color, float, AccessibilityThresholds, Canvas, CompositeRenderCache)$ ElementReport
        -GetEffectiveBackground(GameObject, Canvas, CompositeRenderCache)$
        -ResolveCompositeCameras()$ List~Camera~
        -EnsureCompositeRendered(CompositeRenderCache)$
        -TrySampleComposite(CompositeRenderCache, RectTransform, Canvas, out Color)$ bool
        -TryGetAverageSpriteColor(Sprite, out Color)$ bool
        -GetHierarchyPath(Transform)$ string
        -ColorToHex(Color)$ string
    }
    class CompositeRenderCache {
        <<private sealed, nested>>
        +List~Camera~ Cameras
        +int Width
        +int Height
        +Texture2D Readback
        +bool RenderAttempted
        +bool RenderSucceeded
    }
    class AccessibilityThresholds {
        <<ScriptableObject>>
        +float minContrastRatio = 4.5
        +float minFontSizePoint = 12
    }
    class SceneReport {
        <<Serializable>>
        +string sceneName
        +string scanTimestampUtc
        +float minContrastRatioUsed
        +float minFontSizePointUsed
        +int totalElementsScanned
        +int totalFailures
        +ElementReport[] elements
        +bool scannedInPlayMode
        +float playModeSettleSecondsUsed
    }
    class ElementReport {
        <<Serializable>>
        +string elementName
        +string hierarchyPath
        +string sceneName
        +float contrastRatio
        +bool contrastPass
        +float fontSizePoint
        +bool fontSizePass
        +string foregroundColorHex
        +string backgroundColorHex
        +string backgroundSourceLabel
        +string backgroundConfidence
    }
    class StressTestSceneGenerator {
        <<static, Editor, dev-only>>
        +GenerateStressTestElements()$
        +RemoveStressTestElements()$
    }
    ReportWriterModule ..> SceneReportScanner : Scan
    ReportWriterModule --> AccessibilityThresholds
    SceneReportScanner *-- CompositeRenderCache
    SceneReportScanner ..> AccessibilityThresholds
    SceneReportScanner ..> SceneReport : creates
    SceneReport *-- ElementReport
```

`GetEffectiveBackground` returns the tuple `(Color color, string label, string confidence)`. It is
left out of the diagram because Mermaid cannot render that return type cleanly.
`StressTestSceneGenerator` sits in the Report Writer folder but does not reference any other tool
class. It only creates `TextMeshProUGUI` objects for load testing.

**Based on:** `Editor/ReportWriter/ReportWriterModule.cs` (all members),
`Runtime/ReportWriter/SceneReportScanner.cs` (`CompositeRenderCache`, `Scan`, `ScanCanvas`,
`BuildReport`, `GetEffectiveBackground`, `ResolveCompositeCameras`, `EnsureCompositeRendered`,
`TrySampleComposite`, `TryGetAverageSpriteColor`, `GetHierarchyPath`, `ColorToHex`),
`Runtime/ReportWriter/AccessibilityThresholds.cs`, `Runtime/ReportWriter/ElementReport.cs`
(`ElementReport`, `SceneReport`), `Editor/ReportWriter/StressTestSceneGenerator.cs`.

### 2.5 Font Scaler

```mermaid
classDiagram
    class FontScalerModule {
        <<Editor>>
        -CoreManager _coreManager
        +FontScalerModule(CoreManager)
        +bool IsScaled
        +Revert()
        +Dispose()
        -HandleFontScale(float)
    }
    class FontScalerUtility {
        <<static>>
        -Dictionary~TextMeshProUGUI, OriginalState~ _originalStates$
        +bool IsScaled$
        +ApplyScale(float factor)$ int
        +Revert()$
        -DetectAndHighlightOverlaps(TextMeshProUGUI[])$ int
        -GetScreenRect(RectTransform)$ Rect
    }
    class OriginalState {
        <<private, nested>>
        +float fontSize
        +Color color
    }
    FontScalerModule ..> FontScalerUtility
    FontScalerUtility *-- OriginalState
```

`ApplyScale` caches each element's original size and colour the first time it sees it, scales
from that cached original (so repeated applies do not compound), rebuilds layout, and returns the
number of elements highlighted magenta. Only `TextMeshProUGUI` is handled. Legacy `UnityEngine.UI.Text`
is not scaled, although the Report Writer does scan it.

**Based on:** `Editor/FontScaler/FontScalerModule.cs` (constructor, `IsScaled`, `HandleFontScale`,
`Revert`, `Dispose`), `Runtime/FontScaler/FontScalerUtility.cs` (`OriginalState`, `_originalStates`,
`IsScaled`, `ApplyScale`, `Revert`, `DetectAndHighlightOverlaps`, `GetScreenRect`).

---

## 3. Sequence diagrams

### 3(a) Toggling CVD simulation

Each press advances one step through the cycle None → Protanopia → Deuteranopia → Tritanopia →
None. It is not an on/off switch. The toggle only writes a field on the renderer feature asset;
the passes pick up the change the next time URP calls `AddRenderPasses`.

```mermaid
sequenceDiagram
    actor User
    participant W as AccessibilityTesterWindow
    participant CM as CoreManager
    participant SCM as ShaderControllerModule
    participant F as CVDRendererFeature
    participant Ref as CVDMatrixReference
    participant P as CVDPass
    participant URP as URP ScriptableRenderer
    participant RG as RenderGraph

    Note over W,SCM: All of this is compiled only with ACCESSIBILITY_TESTER_URP
    User->>W: click "Toggle CVD Simulation (CurrentStateLabel)"
    W->>CM: RequestToggleCvdSimulation()
    CM->>SCM: OnToggleCvdSimulationRequested -> HandleToggleCvd()
    alt _cvdFeature == null (no renderer data, or no CVDRendererFeature on it)
        SCM-->>User: Debug.LogWarning, return
    else feature found (cached earlier by FindFeature)
        SCM->>F: simulationType = next CVDType in cycle
        SCM->>SCM: MarkDirtyAndRepaint()
        Note right of SCM: EditorUtility.SetDirty(_cvdFeature)<br/>EditorUtility.SetDirty(_rendererData)<br/>AssetDatabase.SaveAssets()<br/>SceneView.RepaintAll()
    end

    Note over URP,RG: Later, on each camera render
    URP->>F: AddRenderPasses(renderer, ref renderingData)
    opt simulationType != None and _material and _pass exist
        F->>F: GetMatrixFor(simulationType)
        F->>Ref: ProtanopiaMatrix / DeuteranopiaMatrix / TritanopiaMatrix
        F->>P: SetMatrix(matrix) sets _CVDMatrix on material
        F->>URP: EnqueuePass(_pass)
    end
    opt blurEnabled and _blurMaterial and _blurPass exist
        F->>URP: EnqueuePass(_blurPass) after SetBlurSize(blurSize)
    end
    URP->>P: RecordRenderGraph(renderGraph, frameData)
    alt resourceData.isActiveTargetBackBuffer
        P-->>URP: return (no blit)
    else
        P->>RG: CreateTexture("CVDSimulationTarget")
        P->>RG: AddBlitPass(activeColorTexture to destination, material pass 0)
        P->>URP: resourceData.cameraColor = destination
    end
```

`_cvdFeature` is resolved by `FindFeature()`, which scans `_rendererData.rendererFeatures` for the
first `CVDRendererFeature`. It runs in the module constructor and again in `SetRendererData`
(when the user changes the Renderer Data field), not on every toggle. The materials and passes are
built in `CVDRendererFeature.Create()`, which URP calls. That call is not part of the toggle path.

The code doesn't settle the following: both passes are enqueued at the same
`AfterRenderingPostProcessing` event, with CVD enqueued before blur. The code doesn't state which
runs first when both are active; that depends on how URP orders passes that share an event.

**Based on:** `Editor/Core/AccessibilityTesterWindow.cs` (`OnGUI`), `Editor/Core/CoreManager.cs`
(`RequestToggleCvdSimulation`, `OnToggleCvdSimulationRequested`),
`Editor/ShaderController/ShaderControllerModule.cs` (constructor, `SetRendererData`, `FindFeature`,
`HandleToggleCvd`, `MarkDirtyAndRepaint`, `CurrentStateLabel`),
`Runtime/ShaderController/CVDRendererFeature.cs` (`Create`, `AddRenderPasses`, `GetMatrixFor`),
`Runtime/ShaderController/CVDMatrixReference.cs` (`ProtanopiaMatrix`, `DeuteranopiaMatrix`,
`TritanopiaMatrix`), `Runtime/ShaderController/CVDPass.cs` (`SetMatrix`, `RecordRenderGraph`),
`Runtime/ShaderController/LowVisionBlurPass.cs` (`SetBlurSize`).

### 3(b) Contrast Meter click → `EvaluateContrastAt`

```mermaid
sequenceDiagram
    actor User
    participant W as AccessibilityTesterWindow
    participant CM as CoreManager
    participant CMM as ContrastMeterModule
    participant R as ContrastMeterRuntime
    participant ES as EventSystem.current
    participant GHU as GraphicHierarchyUtility
    participant WC as WcagContrastUtility

    Note over User,CMM: Enabling (once)
    User->>W: click "Toggle Contrast Meter"
    W->>CM: RequestToggleContrastMeter()
    CM->>CMM: OnToggleContrastMeterRequested -> HandleToggle()
    alt !Application.isPlaying
        CMM-->>User: Debug.LogWarning (Play Mode only), return
    else playing
        CMM->>CMM: EnsureInstanceExists()
        Note right of CMM: GameObject.Find("_ContrastMeterRuntime")<br/>or new GameObject, then GetComponent or<br/>AddComponent ContrastMeterRuntime,<br/>enabled = false
        CMM->>R: enabled = !enabled (now true)
    end

    Note over User,WC: Each frame while enabled
    R->>R: Update() calls WasLeftClickThisFrame(out pos)
    Note right of R: ENABLE_INPUT_SYSTEM: Mouse.current.leftButton<br/>otherwise: Input.GetMouseButtonDown(0)
    User->>R: left click
    R->>R: EvaluateContrastAt(screenPosition)
    alt EventSystem.current == null
        R-->>User: Debug.LogWarning, return
    end
    R->>ES: RaycastAll(PointerEventData, results)
    ES-->>R: results (front to back)
    R->>R: foreground = first result with a Graphic
    alt no Graphic hit
        R->>R: _hasResult = false, return
    end
    R->>R: behindLayers = Graphics in results after foreground
    R->>GHU: FindAncestorGraphic(foreground.transform)
    GHU-->>R: nearest ancestor Graphic or null
    R->>R: append ancestor to behindLayers if not already present
    R->>R: opaqueBase = Camera.main.backgroundColor (or Color.black)
    loop i = behindLayers.Count-1 down to 0
        R->>R: effectiveBackground = Color.Lerp(bg, layer.color, layer.color.a)
    end
    R->>R: effectiveForeground = Color.Lerp(bg, fg.color, fg.color.a)
    R->>WC: ContrastRatio(effectiveForeground, effectiveBackground)
    WC->>WC: RelativeLuminance x2 via SrgbChannelToLinear
    WC-->>R: ratio
    R->>WC: PassesNormalText(ratio)
    WC-->>R: ratio >= NormalTextMinRatio (4.5)
    R->>R: store _lastRatio, _lastPass, _lastScreenPosition, _foregroundName, _backgroundLabel, _hasResult = true

    Note over R: Same and later frames
    R->>R: OnGUI() calls EnsureStylesCreated(), draws PASS/FAIL badge near click
```

Points from the code worth noting:

- The appended ancestor goes to the **end** of `behindLayers`. The compositing loop runs from the
  end backwards, so the ancestor is treated as the **back-most** layer, directly on top of the
  camera clear colour.
- The pass/fail decision uses the **fixed** `WcagContrastUtility.NormalTextMinRatio` (4.5). It does
  not read `AccessibilityThresholds` (see section 4).
- `ContrastMeterModule.HandlePlayModeStateChanged` drops the cached `_runtimeInstance` on
  `ExitingPlayMode`. The GameObject itself lives in the play-mode scene and is discarded with it.

**Based on:** `Editor/Core/AccessibilityTesterWindow.cs` (`OnGUI`), `Editor/Core/CoreManager.cs`
(`RequestToggleContrastMeter`), `Editor/ContrastMeter/ContrastMeterModule.cs` (`HandleToggle`,
`EnsureInstanceExists`, `HandlePlayModeStateChanged`), `Runtime/ContrastMeter/ContrastMeterRuntime.cs`
(`Update`, `WasLeftClickThisFrame`, `EvaluateContrastAt`, `OnGUI`, `EnsureStylesCreated`),
`Runtime/Common/GraphicHierarchyUtility.cs` (`FindAncestorGraphic`),
`Runtime/ContrastMeter/WcagContrastUtility.cs` (`ContrastRatio`, `RelativeLuminance`,
`SrgbChannelToLinear`, `PassesNormalText`).

### 3(c) Report Writer scan in Edit Mode, including `CompositeRenderCache`

This path runs when `Application.isPlaying` is false and **Scan in Play Mode** is unticked. The
same `RunScanAndSave()` → `Scan()` path also runs immediately when the user is already in Play
Mode.

```mermaid
sequenceDiagram
    actor User
    participant W as AccessibilityTesterWindow
    participant CM as CoreManager
    participant RWM as ReportWriterModule
    participant S as SceneReportScanner
    participant C as CompositeRenderCache
    participant GHU as GraphicHierarchyUtility
    participant WC as WcagContrastUtility
    participant Cams as Scene Cameras

    User->>W: click "Generate Report"
    W->>CM: RequestGenerateReport()
    CM->>RWM: OnGenerateReportRequested -> HandleGenerateReport()
    alt _thresholds == null
        RWM-->>User: Debug.LogWarning, return
    end
    Note right of RWM: !isPlaying and !ScanInPlayMode
    RWM->>RWM: RunScanAndSave() starts Stopwatch
    RWM->>S: Scan(_thresholds)
    S->>S: new SceneReport (sceneName, scanTimestampUtc,<br/>minContrastRatioUsed, minFontSizePointUsed)
    S->>S: ResolveCompositeCameras()
    Note right of S: FindObjectsByType Camera, keep enabled and<br/>activeInHierarchy, OrderBy depth
    S->>C: new CompositeRenderCache(cameras)
    S->>S: FindObjectsByType Canvas (FindObjectsInactive.Include)
    loop each Canvas
        S->>S: ScanCanvas(canvas, thresholds, elements, cache)
        loop each Text, then each TextMeshProUGUI (includeInactive)
            S->>S: BuildReport(go, color, fontSize, thresholds, canvas, cache)
            S->>S: GetEffectiveBackground(go, canvas, cache)
            S->>GHU: FindAncestorGraphic(go.transform)
            alt ancestor exists and not white-tinted (any rgb channel <= 0.95)
                S->>S: ancestor.color, "High (direct Graphic.color)"
            else ancestor is white-tinted Image with a sprite
                S->>S: TryGetAverageSpriteColor(sprite)
                Note right of S: needs texture.isReadable, alpha-weighted mean
                S->>S: sampled colour "Estimated", or ancestor.color "Low"
            else white-tinted ancestor without an Image sprite
                S->>S: ancestor.color, "High (direct Graphic.color)"
            else no ancestor Graphic, cameras exist, has RectTransform
                S->>S: TrySampleComposite(cache, rect, canvas)
                S->>S: EnsureCompositeRendered(cache)
                alt first call this scan (RenderAttempted == false)
                    S->>C: RenderAttempted = true, Width/Height = max(64, Screen size)
                    S->>Cams: swap each targetTexture to one shared temporary RenderTexture
                    loop cameras in depth order
                        S->>Cams: cam.Render()
                    end
                    S->>C: Readback = ReadPixels + Apply, RenderSucceeded = true
                    S->>Cams: finally restore targetTextures, ReleaseTemporary, restore RenderTexture.active
                else already attempted
                    Note right of S: no-op, reuse cached Readback
                end
                alt RenderSucceeded
                    S->>C: Readback.GetPixels(cropped element rect)
                    Note right of S: Overlay canvas uses world corners directly,<br/>otherwise WorldToScreenPoint via the highest-depth camera
                    S->>S: average colour, "High (... composited pixel sampled)"
                else render or sample failed
                    S->>S: cameras[0].backgroundColor, "Medium" if SolidColor clear, else "Low"
                end
            else no ancestor and no cameras
                S->>S: Color.white, "Low (hardcoded white default)"
            end
            S->>WC: ContrastRatio(fgColor, bgColor)
            S->>S: contrastPass = ratio >= thresholds.minContrastRatio<br/>fontSizePass = fontSize >= thresholds.minFontSizePoint
            S->>S: new ElementReport (GetHierarchyPath, ColorToHex ...)
        end
    end
    S->>C: finally DestroyImmediate(Readback) if not null
    S->>S: totalElementsScanned, totalFailures (contrast OR font fail)
    S-->>RWM: SceneReport
    RWM->>RWM: scannedInPlayMode = false, playModeSettleSecondsUsed = 0
    RWM->>RWM: JsonUtility.ToJson(report, prettyPrint), write file to<br/>project/AccessibilityReports/scene_yyyyMMdd_HHmmss.json
    RWM->>RWM: _lastReportPath = fullPath, Debug.Log summary with elapsed ms
```

The cache guarantees **at most one composite render and one GPU readback per `Scan()`**, however
many elements reach the camera path. Each of those elements gets a CPU-side `GetPixels` crop of
the cached texture. If no element reaches the camera path, nothing is rendered at all. The render
happens only when `TrySampleComposite` first calls `EnsureCompositeRendered`.

The code doesn't settle the following:

- **Size of `Screen` in Edit Mode.** `EnsureCompositeRendered` sizes the render target from
  `Screen.width`/`Screen.height`. In this path, `Scan` runs synchronously inside
  `AccessibilityTesterWindow.OnGUI`, through the button handler. Unity's documented behaviour is
  that `Screen` reports the size of the current editor view in that context, which would be the
  tool window and not the Game view. If so, Overlay-canvas coordinates and the crop rectangle could
  disagree with the render size. I have not confirmed this against Unity; it needs a test in the
  editor.
- **Nested Canvases.** `Scan` iterates every `Canvas`, including nested ones, and `ScanCanvas`
  calls `GetComponentsInChildren`, which also descends into nested Canvases. From the code, a text
  element under a nested Canvas would therefore be reported once for each enclosing Canvas, each
  time with a different `canvas` argument. I found no de-duplication in the source.

**Based on:** `Editor/Core/AccessibilityTesterWindow.cs` (`OnGUI`), `Editor/Core/CoreManager.cs`
(`RequestGenerateReport`), `Editor/ReportWriter/ReportWriterModule.cs` (`HandleGenerateReport`,
`RunScanAndSave`), `Runtime/ReportWriter/SceneReportScanner.cs` (`CompositeRenderCache`, `Scan`,
`ResolveCompositeCameras`, `ScanCanvas`, `BuildReport`, `GetEffectiveBackground`,
`TryGetAverageSpriteColor`, `TrySampleComposite`, `EnsureCompositeRendered`, `GetHierarchyPath`,
`ColorToHex`), `Runtime/Common/GraphicHierarchyUtility.cs` (`FindAncestorGraphic`),
`Runtime/ContrastMeter/WcagContrastUtility.cs` (`ContrastRatio`).

### 3(d) Play Mode scan across the domain reload, using `SessionState`

This path runs when **Scan in Play Mode** is ticked and the editor is **not** already playing.
`ProjectSettings/EditorSettings.asset` has `m_EnterPlayModeOptionsEnabled: 1` with
`m_EnterPlayModeOptions: 0`, so no "disable reload" flag is set and entering Play Mode reloads the
domain. Every Editor object is rebuilt, which is why the pending flag goes in `SessionState`
instead of a field.

```mermaid
sequenceDiagram
    actor User
    participant W1 as AccessibilityTesterWindow (before reload)
    participant RWM1 as ReportWriterModule (before reload)
    participant SS as SessionState
    participant EA as EditorApplication
    participant W2 as AccessibilityTesterWindow (after reload)
    participant RWM2 as ReportWriterModule (after reload)
    participant S as SceneReportScanner

    User->>W1: click "Generate Report" (Scan in Play Mode ticked)
    W1->>RWM1: via CoreManager.RequestGenerateReport -> HandleGenerateReport()
    RWM1->>User: EditorUtility.DisplayDialog("Scan in Play Mode", ...)
    alt Cancel
        User-->>RWM1: false, return (nothing stored)
    else Proceed Automatically
        RWM1->>SS: SetBool(PendingScanSessionKey, true)
        RWM1->>SS: SetFloat(PendingScanRequestedAtSessionKey, timeSinceStartup)
        RWM1->>EA: EnterPlaymode()
    end

    Note over W1,RWM2: Domain reload. W1.OnDisable disposes modules and CoreManager.<br/>Window is restored and OnEnable runs again.
    W2->>W2: OnEnable(), new CoreManager, LoadThresholdsFromPrefs()
    W2->>RWM2: new ReportWriterModule(coreManager, _thresholds)
    RWM2->>EA: subscribe playModeStateChanged and update

    EA->>RWM2: OnPlayModeStateChanged(EnteredPlayMode)
    RWM2->>SS: GetBool(PendingScanSessionKey)
    alt flag false
        RWM2-->>EA: return (normal Play Mode, no scan)
    else flag true
        RWM2->>SS: GetFloat(PendingScanRequestedAtSessionKey)
        alt age > PendingScanAbandonAfterSeconds (120 s)
            RWM2->>SS: SetBool(PendingScanSessionKey, false), stale, return
        else fresh
            RWM2->>RWM2: _settleStartTime = now, _waitingForSettle = true
        end
    end

    loop every EditorApplication.update
        EA->>RWM2: OnEditorUpdate()
        alt elapsed < PlayModeSettleSeconds (10 s)
            RWM2-->>EA: return
        else settled
            RWM2->>RWM2: _waitingForSettle = false
            RWM2->>SS: SetBool(PendingScanSessionKey, false)
            RWM2->>RWM2: RunScanAndSave()
            RWM2->>S: Scan(_thresholds), same as 3(c)
            S-->>RWM2: SceneReport
            RWM2->>RWM2: scannedInPlayMode = true, playModeSettleSecondsUsed = 10, write JSON
            RWM2->>EA: ExitPlaymode()
        end
    end

    opt user stops Play Mode before 10 s
        EA->>RWM2: OnPlayModeStateChanged(ExitingPlayMode) while _waitingForSettle
        RWM2->>RWM2: _waitingForSettle = false
        RWM2->>SS: SetBool(PendingScanSessionKey, false)
    end
```

Two layers protect against a pending scan surviving into an unrelated session:

1. The 120-second age check on `EnteredPlayMode`.
2. The flag is cleared on `ExitingPlayMode` while waiting.

`SessionState` itself is cleared when the editor quits.

The code doesn't settle the following:

- **Reliance on the window being open.** After the reload, only `AccessibilityTesterWindow.OnEnable`
  creates a `ReportWriterModule`. If the window were not restored, no module would subscribe and the
  flag would sit until the 120-second check discards it. The scan is triggered from that window, so
  in practice it is open. The C# does not show the relative order of the window's `OnEnable` and the
  `EnteredPlayMode` callback after a reload. This design assumes `OnEnable` runs first, which is
  Unity's usual ordering.
- **`ScanInPlayMode` is not persisted.** It is a plain auto-property on the module, so after the
  reload it resets to `false`, and the checkbox in the window will show unticked after an automatic
  Play Mode scan. The scan itself is unaffected, because `OnEditorUpdate` calls `RunScanAndSave`
  without checking `ScanInPlayMode`.
- **Thresholds after the reload.** These come from `EditorPrefs` (`ThresholdsPrefKey`) through
  `LoadThresholdsFromPrefs`, not from the pre-reload field.

**Based on:** `Editor/ReportWriter/ReportWriterModule.cs` (`PendingScanSessionKey`,
`PendingScanRequestedAtSessionKey`, `PendingScanAbandonAfterSeconds`, `PlayModeSettleSeconds`,
constructor, `HandleGenerateReport`, `OnPlayModeStateChanged`, `OnEditorUpdate`, `RunScanAndSave`,
`ScanInPlayMode`, `Dispose`), `Editor/Core/AccessibilityTesterWindow.cs` (`OnEnable`, `OnDisable`,
`LoadThresholdsFromPrefs`), `Editor/Core/CoreManager.cs` (`RequestGenerateReport`),
`Runtime/ReportWriter/SceneReportScanner.cs` (`Scan`), `ProjectSettings/EditorSettings.asset`
(`m_EnterPlayModeOptionsEnabled`, `m_EnterPlayModeOptions`).

---

## 4. Data flow: thresholds → report

```mermaid
flowchart LR
    Asset["AccessibilityThresholds asset<br/>minContrastRatio = 4.5<br/>minFontSizePoint = 12"]
    Prefs["EditorPrefs<br/>AccessibilityTester.ThresholdsPath"]
    Win["AccessibilityTesterWindow._thresholds"]
    Mod["ReportWriterModule._thresholds"]
    Scan["SceneReportScanner.Scan / BuildReport"]
    Rep["SceneReport JSON<br/>AccessibilityReports/"]

    Asset -- "ObjectField in OnGUI" --> Win
    Win -- "SaveThresholdsToPrefs (asset path)" --> Prefs
    Prefs -- "LoadThresholdsFromPrefs in OnEnable" --> Win
    Win -- "constructor / SetThresholds" --> Mod
    Mod -- "Scan(_thresholds)" --> Scan
    Scan -- "minContrastRatioUsed, minFontSizePointUsed,<br/>contrastPass, fontSizePass, totalFailures" --> Rep
```

1. **Source.** An `AccessibilityThresholds` ScriptableObject with two fields: `minContrastRatio`
   (default 4.5) and `minFontSizePoint` (default 12). The shipped
   `Runtime/ScriptableObjects/DefaultAccessibilityThresholds.asset` holds the same values.
2. **Selection and persistence.** The user assigns the asset in the window's "Thresholds"
   `ObjectField`. On change, `OnGUI` calls `_reportWriterModule.SetThresholds(_thresholds)` and
   `SaveThresholdsToPrefs()`, which stores the **asset path** in `EditorPrefs` under
   `AccessibilityTester.ThresholdsPath`. `OnEnable` reloads it with `LoadThresholdsFromPrefs()` and
   passes it to the `ReportWriterModule` constructor. This is how the thresholds survive the Play
   Mode domain reload in 3(d).
3. **Guard.** `HandleGenerateReport` refuses to scan, with a warning, if no asset is assigned.
4. **Use in the scan.** `Scan` copies both values into `SceneReport.minContrastRatioUsed` and
   `minFontSizePointUsed`, so each report records the thresholds it was judged against. For each
   element, `BuildReport` sets `contrastPass = ratio >= minContrastRatio` and
   `fontSizePass = fontSize >= minFontSizePoint`.
5. **Aggregation.** `totalFailures` counts elements where `!contrastPass || !fontSizePass`.
   `RunScanAndSave` serialises the report with `JsonUtility.ToJson` and adds `scannedInPlayMode`
   and `playModeSettleSecondsUsed`.

What the thresholds do **not** feed:

- **Contrast Meter.** `ContrastMeterRuntime` uses the constant
  `WcagContrastUtility.PassesNormalText` (4.5). Changing the asset changes report results but not
  the in-game badge.
- **Large-text and non-text ratios.** The scanner applies the single `minContrastRatio` to every
  text element regardless of size. `WcagContrastUtility.LargeTextMinRatio` and the other
  `Passes*` helpers exist but are not called by `SceneReportScanner`.
- **Font Scaler.** It does not read the thresholds.

**Based on:** `Runtime/ReportWriter/AccessibilityThresholds.cs` (`minContrastRatio`,
`minFontSizePoint`), `Runtime/ScriptableObjects/DefaultAccessibilityThresholds.asset`,
`Editor/Core/AccessibilityTesterWindow.cs` (`ThresholdsPrefKey`, `OnEnable`, `OnGUI`,
`LoadThresholdsFromPrefs`, `SaveThresholdsToPrefs`), `Editor/ReportWriter/ReportWriterModule.cs`
(constructor, `SetThresholds`, `HandleGenerateReport`, `RunScanAndSave`),
`Runtime/ReportWriter/SceneReportScanner.cs` (`Scan`, `BuildReport`),
`Runtime/ReportWriter/ElementReport.cs` (`SceneReport`, `ElementReport`),
`Runtime/ContrastMeter/ContrastMeterRuntime.cs` (`EvaluateContrastAt`),
`Runtime/ContrastMeter/WcagContrastUtility.cs` (`PassesNormalText`, `LargeTextMinRatio`).
