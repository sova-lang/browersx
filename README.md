# browserx

The typed JS browser API for Sova. Web platform interfaces (DOM, HTML elements,
events, fetch, URL, CSS, geometry, files, SVG) auto-generated from W3C WebIDL
and wrapped in idiomatic Sova types, plus a hand-written Strix-aligned facade
for the API surface Sova frontend code actually touches.

```sova
import "browserx"

func boot() {
    browserx.log("hello")
    let btn = browserx.byId("submit")
    if btn != none {
        let input = browserx.asInput(btn!)
        if input != none {
            input!.setValue("ready")
        }
    }
}
```

## What's in the box

### Generated typed surface (~190 interfaces)

Auto-emitted from [`@webref/idl`](https://github.com/w3c/webref) via the sister
[`browserx-generator`](https://github.com/sova-lang/browserx-generator) repo. The included subset covers:

- **Core DOM**: `Node`, `Element`, `Document`, `DocumentFragment`,
  `EventTarget`, `Attr`, `Range`, `AbortController`, `URL`, `URLSearchParams`,
  `DOMTokenList`, `NodeList`, `HTMLCollection`, ...
- **HTML elements**: `HTMLElement` plus 40+ subclasses (`HTMLInputElement`,
  `HTMLButtonElement`, `HTMLFormElement`, `HTMLCanvasElement`,
  `HTMLDialogElement`, `HTMLVideoElement`, ...)
- **Events**: `Event`, `MouseEvent`, `KeyboardEvent`, `InputEvent`,
  `FocusEvent`, `WheelEvent`, `PointerEvent`, `TouchEvent`, `DragEvent`,
  `SubmitEvent`, `BeforeUnloadEvent`, `ErrorEvent`, `PopStateEvent`,
  `MessageEvent`, `StorageEvent`, ...
- **Window**: `Window`, `Location`, `History`, `Navigator`, `Storage`
- **Fetch**: `Request`, `Response`, `Headers` (with `iterable<K, V>` pair
  iteration)
- **SVG**: `SVGElement`, `SVGSVGElement`, `SVGGElement`, `SVGPathElement`,
  plus common shape elements (rect, circle, ellipse, line, polygon, text)
- **CSS**: `CSSStyleDeclaration`, `CSSStyleSheet`, `CSSRule`
- **Geometry**: `DOMRect`, `DOMPoint` and their `ReadOnly` variants
- **Files**: `File`, `Blob`, `FileList`, `FileReader`
- **WebGL 1 + 2**: `WebGLRenderingContext`, `WebGL2RenderingContext`,
  plus `WebGLBuffer`, `WebGLProgram`, `WebGLShader`, `WebGLTexture`,
  `WebGLFramebuffer`, `WebGLRenderbuffer`, `WebGLUniformLocation`,
  `WebGLQuery`, `WebGLSampler`, `WebGLSync`, `WebGLTransformFeedback`,
  `WebGLVertexArrayObject`
- **WebRTC**: `RTCPeerConnection`, `RTCDataChannel`, `RTCSessionDescription`,
  `RTCIceCandidate`, `RTCRtpSender` / `Receiver` / `Transceiver`,
  `RTCDtlsTransport`, `RTCIceTransport`, `RTCSctpTransport`, `RTCCertificate`,
  `RTCStatsReport`, `RTCError`, plus the corresponding events
- **IndexedDB**: `IDBFactory`, `IDBDatabase`, `IDBObjectStore`, `IDBIndex`,
  `IDBCursor`, `IDBCursorWithValue`, `IDBTransaction`, `IDBKeyRange`,
  `IDBRequest`, `IDBOpenDBRequest`, `IDBVersionChangeEvent`
- **MediaSession**: `MediaSession`, `MediaMetadata`, `ChapterInformation`
- **WebAuthn**: `PublicKeyCredential`, `AuthenticatorResponse`,
  `AuthenticatorAttestationResponse`, `AuthenticatorAssertionResponse`

Every interface ships:

- **Typed attribute getters / setters** - including event-handler precision so
  `onclick` types as `func(event: MouseEvent): any` not `func(event: Event)`
- **Constructors** as top-level factory functions: `newAbortController()`,
  `newFormData()`, `newHeaders()`, ...
- **Static methods** as top-level functions: `URLCanParse(url, base)`,
  `AbortSignalTimeout(ms)`, `ResponseJson(data, init)`, ...
- **Constants** prefixed with their declaring interface: `Node_ELEMENT_NODE`,
  `Event_AT_TARGET`, `KeyboardEvent_DOM_KEY_LOCATION_LEFT`, ...
- **Indexed / named accessors** as `at(index)` / `get(key)` methods
- **Iteration protocol** - `for x in nodeList { ... }` walks contents;
  `for entry in headers { let k, v = entry; ... }` for pair iterables
- **Inheritance flattened** - every typed wrapper carries the full method set
  of its parents inline, so you never need `with` mixins to walk a chain
- **Promise-returning ops marked `async`** - Sova's auto-async lift propagates
  through your callers so `let txt = response.text()` works synchronously at
  the source level while the underlying JS awaits a Promise

### Hand-written facade

Sits next to the generated tree, importable via the same `browserx` namespace:

- **`browserx`** - `document()`, `window()`, `log()`, `warn()`, `err()`,
  `alert()`
- **`query`** - `query(sel)`, `queryAll(sel)` returning `streams.Stream`,
  `byId(id)`, `create(tag)`
- **`events`** - `onClick(el, cb)`, `onInput`, `onSubmit`, `listen(el, name, cb)`,
  each returning a teardown closure
- **`storage`** - `localGet/Set/Remove/Clear`, `sessionGet/Set/Remove/Clear`
- **`mutation`** - `append(parent, children)`, `prepend`, `removeFrom`,
  `replace`, `clone`, `empty`
- **`forms`** - `formValues(form)`, `setFormValue`, `formValue` - handles
  inputs, textareas, selects, checkboxes uniformly
- **`observers`** - `observeMutations(target, opts, cb)`,
  `observeIntersection(targets, opts, cb)` with teardown closures
- **`cookies`** - `cookieGet`, `cookieSet`, `cookieRemove` with URL-encoded
  round-trip
- **`media`** - `mediaMatches(query)`, `mediaListen(query, cb)`
- **`narrow`** - `asHTMLElement`, `asInput`, `asButton`, `asForm`, `asSelect`,
  `asTextarea`, `asAnchor`, `asImage`, `asCanvas`, `asDialog`, `asTemplate`,
  `asIframe`, `asVideo`, `asAudio`, `asMedia`, plus the SVG family `asSvg`,
  `asSvgRoot`, `asSvgGroup`, `asSvgPath`, `asSvgRect`, `asSvgCircle`,
  `asSvgEllipse`, `asSvgLine`, `asSvgPolygon`, `asSvgPolyline`, `asSvgText`,
  `asSvgImage`, `asSvgUse`, plus `tagName(el)`
- **`http`** - `fetchText(url)`, `fetchJson(url)`, `postJson(url, data)`,
  `putJson`, `httpDelete`
- **`clipboard`** - `clipboardRead`, `clipboardWrite`
- **`routing`** - `currentPath()`, `currentHash()`, `navigate(url, replace)`,
  `historyBack`, `historyForward`, `onPopState(cb)`
- **`geolocation`** - `geolocate()` returning `option<(float, float) >`,
  `watchPosition(cb)` with teardown
- **`channels`** - `openChannel(name)`, `sendChannel`, `subscribeChannel`,
  `closeChannel` for `BroadcastChannel` pub/sub

## Quick patterns

**Querying + typed narrowing via facade helpers:**

```sova
let input = browserx.byId("email")
if input != none {
    let typed = browserx.asInput(input!)
    if typed != none {
        typed!.setValue("alice@example.com")
        typed!.setRequired(true)
    }
}
```

**Or directly via `as?` / `instanceof`:**

Every generated browserx wrapper carries a `handle: any` field, which
plugs into Sova's wrapper-cast contract (see [Casts](https://sova-lang.dev/language/casts)):

```sova
let h = browserx.byId("submit")!
if h instanceof HTMLButtonElement {
    let btn = h as HTMLButtonElement
    btn.setDisabled(true)
}

let maybeInput = browserx.byId("email")! as? HTMLInputElement
let value = maybeInput?.value() ?? ""
```

`as?` runs an `instanceof` check against the JS-side constructor;
`as` rewraps without checking. Both never panic — calling a method
that doesn't exist on the underlying handle returns `undefined`
rather than throwing. The `narrow.sova` facade (`asInput`,
`asButton`, ...) is just a wrapper over `as?` with a named function
per common subclass, useful when you want to chain or pipe through a
helper rather than inline the cast.

**Async fetch + JSON:**

```sova
func loadUser(id: string): any {
    return browserx.fetchJson("/api/users/" + id)
}
```

The user-side function looks synchronous; Sova's auto-async lift turns the
chain into a real `async function` at JS emit time.

**Pair iteration over Headers:**

```sova
for entry in responseHeaders {
    let name, value = entry
    browserx.log(name + ": " + value)
}
```

**Event handler with typed event:**

```sova
let btn = browserx.byId("submit")!
let html = browserx.asButton(btn)!
html.setOnclick(func(ev: browserx.MouseEvent): any {
    browserx.log("clicked at " + intToStr(ev.clientX()))
    return none
})
```

**SPA routing:**

```sova
let teardown = browserx.onPopState(func(path: string) {
    browserx.log("now at " + path)
})
browserx.navigate("/dashboard", false)
// later: teardown()
```

## Known limitations

- **Bundle size.** Sova's compile-time DCE pass prunes types, functions,
  and externs you never reference. A `boot()`-only project that just calls
  `browserx.log()` is **~55 KB** raw JS. A project using byId + casts +
  geolocate + URL + fetch is **~1.5 MB**. The bundle scales with what you
  actually touch, not with what `browserx` exports. After minify + gzip
  you're looking at single-digit percent of that.
- **Pair iteration via `for k, v in obj` doesn't work.** Sova's for-loop
  syntax treats the second binder as an index. Use
  `for entry in headers { let k, v = entry; ... }` instead.
- **Service worker / push subscriptions, MediaStream / WebCodecs / Web
  Animations** are still out of subset — add them to
  [`browserx-generator/src/subset.ts`](https://github.com/sova-lang/browserx-generator/blob/main/src/subset.ts)
  if you need them. WebGL, WebGL2, WebRTC, IndexedDB, MediaSession, and
  WebAuthn are now in (~189 typed wrappers; DCE keeps the bundle honest).

## Regenerating

Don't run the generator on production builds - the output is committed and
treated as source. To pick up a newer `@webref/idl` snapshot or change the
subset:

```bash
cd browserx-generator
bun install              # if first time
bun run generate:browserx
```

This rewrites every file under `browserx/src/generated/` and the facade `.sova`
files at the top level of `browserx/src/`. Commit the result.

See [`browserx-generator/README.md`](https://github.com/sova-lang/browserx-generator/blob/main/README.md) for the
generator architecture.
