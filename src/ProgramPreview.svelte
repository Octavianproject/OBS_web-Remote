<script>
  import { onMount, onDestroy } from 'svelte'
  import { obs, sendCommand } from './obs.js'

  export let imageFormat = 'jpg'

  let isStudioMode = false
  let programScene = ''
  let previewScene = ''

  let program = {}
  let preview = {}
  let screenshotInterval
  let transitions = []
  // let currentTransition = ''

  onMount(async () => {
    let data
    if (!programScene) {
      data = await sendCommand('GetCurrentProgramScene')
      programScene = data.currentProgramSceneName || ''
    }
    data = await sendCommand('GetStudioModeEnabled')
    if (data && data.studioModeEnabled) {
      isStudioMode = true
      data = await sendCommand('GetCurrentPreviewScene')
      previewScene = data.currentPreviewSceneName || ''
    }

    data = await sendCommand('GetSceneTransitionList')
    console.log('GetSceneTransitionList', data)
    transitions = data.transitions || []
    // currentTransition = data.currentSceneTransitionName || ''
    screenshotInterval = setInterval(getScreenshot, 1000)
  })

  onDestroy(() => {
    clearInterval(screenshotInterval)
    obs.off('StudioModeStateChanged', handleStudioModeStateChanged)
    obs.off('CurrentPreviewSceneChanged', handleCurrentPreviewSceneChanged)
    obs.off('CurrentProgramSceneChanged', handleCurrentProgramSceneChanged)
    obs.off('SceneNameChanged', handleSceneNameChanged)
    obs.off('TransitionListChanged', handleTransitionListChanged)
  })

  $: if (programScene || previewScene) {
    getScreenshot()
  }

  // Named handlers (not inline arrow functions passed straight to obs.on)
  // so onDestroy can remove the exact same references via obs.off() - same
  // pattern already used in AudioMixer.svelte/SceneItemsPanel.svelte. This
  // component lives inside +page.svelte's `{#if connected}` block, so it's
  // destroyed and recreated on every disconnect/reconnect - without this
  // cleanup, every reconnect stacks another full set of listeners onto the
  // long-lived `obs` singleton, each one firing (redundantly, but not
  // harmlessly - see getScreenshot() above) on every subsequent event.
  function handleStudioModeStateChanged (data) {
    console.log('StudioModeStateChanged', data.studioModeEnabled)
    isStudioMode = data.studioModeEnabled
    if (isStudioMode) {
      previewScene = programScene
    }
  }

  function handleCurrentPreviewSceneChanged (data) {
    console.log('CurrentPreviewSceneChanged', data.sceneName)
    previewScene = data.sceneName
  }

  function handleCurrentProgramSceneChanged (data) {
    console.log('CurrentProgramSceneChanged', data.sceneName)
    programScene = data.sceneName
  }

  function handleSceneNameChanged (data) {
    if (data.oldSceneName === programScene) programScene = data.sceneName
    if (data.oldSceneName === previewScene) previewScene = data.sceneName
  }

  // TODO: does not exist???
  function handleTransitionListChanged (data) {
    console.log('TransitionListChanged', data)
    transitions = data.transitions || []
  }

  obs.on('StudioModeStateChanged', handleStudioModeStateChanged)
  obs.on('CurrentPreviewSceneChanged', handleCurrentPreviewSceneChanged)
  obs.on('CurrentProgramSceneChanged', handleCurrentProgramSceneChanged)
  obs.on('SceneNameChanged', handleSceneNameChanged)
  obs.on('TransitionListChanged', handleTransitionListChanged)

  // Guards against unbounded overlapping calls: getScreenshot() is driven
  // by both a 1s setInterval AND the reactive statement below (which
  // re-fires on every programScene/previewScene change, e.g. every time a
  // preview scene gets picked). Each call awaits up to two sequential
  // GetSourceScreenshot round-trips - once Studio Mode is on and a
  // different preview scene is selected, that's roughly double the
  // per-call latency of the single-scene case. Without this guard, a slow
  // call (OBS busy rendering/encoding while also streaming, or just normal
  // network latency) could still be in flight when the next interval tick
  // - or several rapid preview-scene picks - fire more calls on top of it;
  // with no ordering guarantee on which response lands last, an older,
  // slower response could overwrite a newer image with a stale one, and
  // under sustained overlap this can make the image appear to stop
  // updating rather than just occasionally flicker. `screenshotPending`
  // coalesces any calls that arrive while one's already running into a
  // single extra pass immediately after, instead of just dropping them (so
  // a rapid preview-scene switch never has to wait a full 1s for the next
  // interval tick to catch up).
  let screenshotInFlight = false
  let screenshotPending = false

  async function getScreenshot () {
    if (!programScene) return
    if (screenshotInFlight) {
      screenshotPending = true
      return
    }
    screenshotInFlight = true
    try {
      do {
        screenshotPending = false

        // Fetched in parallel (not sequentially) - halves the per-call
        // latency whenever both are needed, making overlap less likely in
        // the first place. previewScene is only fetched separately when it
        // actually differs from programScene (and is set at all) - same
        // "reuse the program frame for an identical preview" optimization
        // as before, now via wantsPreview instead of reassigning a shared
        // `data` variable.
        const wantsPreview = isStudioMode && previewScene && previewScene !== programScene
        const [programData, previewData] = await Promise.all([
          sendCommand('GetSourceScreenshot', {
            sourceName: programScene,
            imageFormat,
            imageWidth: 960,
            imageHeight: 540
          }),
          wantsPreview
            ? sendCommand('GetSourceScreenshot', {
              sourceName: previewScene,
              imageFormat,
              imageWidth: 960,
              imageHeight: 540
            })
            : Promise.resolve(null)
        ])

        if (programData && programData.imageData && program) {
          program.src = programData.imageData
        }

        if (isStudioMode) {
          const activePreviewData = wantsPreview ? previewData : programData
          if (activePreviewData && activePreviewData.imageData && preview) {
            preview.src = activePreviewData.imageData
          }
        }
      } while (screenshotPending)
    } finally {
      screenshotInFlight = false
    }
  }
</script>

<div class="monitors-grid" class:is-studio={isStudioMode}>
  {#if isStudioMode}
    <div class="monitor-card monitor-preview">
      <div class="monitor-header monitor-header-preview">
        <span class="monitor-status">
          <span class="tally-dot tally-dot-preview"></span>
          <span class="monitor-title">Preview</span>
        </span>
        {#if previewScene}
          <span class="monitor-scene-name" title={previewScene}>{previewScene}</span>
        {/if}
      </div>
      <div class="monitor-viewport">
        <img bind:this={preview} class="pane-image" alt="Preview" />
      </div>
    </div>

    <div class="transition-rack">
      <span class="transition-rack-label">Transition</span>
      <div class="transition-rack-buttons">
        {#each transitions as transition}
          <button
            type="button"
            class="transition-btn"
            class:is-cut={transition.transitionName.toLowerCase() === 'cut'}
            on:click={async () => {
              await sendCommand('SetCurrentSceneTransition', { transitionName: transition.transitionName })
              await sendCommand('TriggerStudioModeTransition')
            }}
          >
            {transition.transitionName}
          </button>
        {/each}
      </div>
    </div>

    <div class="monitor-card monitor-program">
      <div class="monitor-header monitor-header-program">
        <span class="monitor-status">
          <span class="tally-dot tally-dot-live"></span>
          <span class="monitor-title">Program (Live)</span>
        </span>
        {#if programScene}
          <span class="monitor-scene-name" title={programScene}>{programScene}</span>
        {/if}
      </div>
      <div class="monitor-viewport">
        <img bind:this={program} class="pane-image" alt="Program" />
      </div>
    </div>
  {:else}
    <div class="monitor-card monitor-program monitor-single">
      <div class="monitor-header monitor-header-program">
        <span class="monitor-status">
          <span class="tally-dot tally-dot-live"></span>
          <span class="monitor-title">Program (Live)</span>
        </span>
        {#if programScene}
          <span class="monitor-scene-name" title={programScene}>{programScene}</span>
        {/if}
      </div>
      <div class="monitor-viewport">
        <img bind:this={program} class="pane-image" alt="Program" />
      </div>
    </div>
  {/if}
</div>

<style>
  .monitors-grid {
    display: flex;
    justify-content: center;
    margin-bottom: 1.75rem;
  }

  .monitors-grid.is-studio {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
    align-items: center;
    gap: 1rem;
  }

  .monitor-card {
    background: #0d111a;
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
  }

  .monitor-single {
    width: 100%;
    max-width: 820px;
  }

  .monitor-preview {
    border-color: rgba(16, 185, 129, 0.55);
  }

  .monitor-program {
    border-color: rgba(239, 68, 68, 0.65);
  }

  .monitor-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding: 0.45rem 0.75rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  }

  .monitor-header-preview {
    background: linear-gradient(90deg, rgba(16, 185, 129, 0.22) 0%, rgba(16, 185, 129, 0.08) 100%);
  }

  .monitor-header-program {
    background: linear-gradient(90deg, rgba(239, 68, 68, 0.25) 0%, rgba(239, 68, 68, 0.08) 100%);
  }

  .monitor-status {
    display: flex;
    align-items: center;
    gap: 0.45rem;
    flex-shrink: 0;
  }

  .tally-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    display: inline-block;
  }

  .tally-dot-preview {
    background: #10b981;
    box-shadow: 0 0 8px rgba(16, 185, 129, 0.8);
  }

  .tally-dot-live {
    background: #ef4444;
    box-shadow: 0 0 8px rgba(239, 68, 68, 0.85);
    animation: pulse-live 1.6s ease-in-out infinite;
  }

  .monitor-title {
    color: #f8fafc;
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  .monitor-scene-name {
    color: #cbd5e1;
    font-size: 0.75rem;
    font-weight: 500;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .monitor-viewport {
    aspect-ratio: 16 / 9;
    background: #06080d;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .pane-image {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: contain;
  }

  .transition-rack {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    background: #131823;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 10px;
    padding: 0.75rem 0.65rem;
  }

  .transition-rack-label {
    color: #94a3b8;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .transition-rack-buttons {
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
    width: 6.75rem;
  }

  .transition-btn {
    appearance: none;
    -webkit-appearance: none;
    width: 100%;
    padding: 0.55rem 0.65rem;
    border-radius: 7px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    background: linear-gradient(180deg, #1f293d 0%, #171f2e 100%);
    color: #e2e8f0;
    font-size: 0.82rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 140ms ease, border-color 140ms ease, transform 80ms ease;
  }

  .transition-btn:hover {
    background: linear-gradient(180deg, #27344d 0%, #1d273b 100%);
    border-color: rgba(59, 130, 246, 0.6);
    color: #ffffff;
  }

  .transition-btn:active {
    transform: translateY(1px);
  }

  .transition-btn.is-cut {
    background: linear-gradient(180deg, rgba(59, 130, 246, 0.28) 0%, rgba(59, 130, 246, 0.14) 100%);
    border-color: rgba(59, 130, 246, 0.65);
    color: #dbeafe;
  }

  .transition-btn.is-cut:hover {
    background: linear-gradient(180deg, rgba(59, 130, 246, 0.4) 0%, rgba(59, 130, 246, 0.22) 100%);
  }

  @media screen and (max-width: 900px) {
    .monitors-grid.is-studio {
      grid-template-columns: 1fr;
    }
    .transition-rack-buttons {
      flex-direction: row;
      flex-wrap: wrap;
      justify-content: center;
      width: 100%;
    }
    .transition-btn {
      width: auto;
      min-width: 5.5rem;
    }
  }
</style>
