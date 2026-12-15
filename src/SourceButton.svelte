<script>
  export let name
  export let buttonStyle = 'text'
  export let icon = '#ffffff'
  export let isProgram = false
  export let isPreview = false
  export let img = ''

  import { createEventDispatcher } from 'svelte'
  const dispatch = createEventDispatcher()

  $: style = icon.startsWith('#')
    ? `background-color: ${icon};`
    : `background-image: url(${icon});`
</script>

<button
  type="button"
  class="scene-btn"
  class:is-text={buttonStyle === 'text'}
  class:program={isProgram}
  class:preview={isPreview}
  class:with-icon={buttonStyle === 'icon'}
  class:is-screenshot={buttonStyle !== 'text' && buttonStyle !== 'icon'}
  on:click={() => dispatch('click')}
  style={buttonStyle === 'icon' ? style : ''}
  title={name}
>
  {#if buttonStyle === 'text'}
    <span class="scene-btn-tally">
      {#if isProgram && isPreview}
        <span class="tally-badge tally-both">LIVE · PVW</span>
      {:else if isProgram}
        <span class="tally-badge tally-live">LIVE</span>
      {:else if isPreview}
        <span class="tally-badge tally-pvw">PVW</span>
      {/if}
    </span>
    <span class="scene-btn-label">{name}</span>
  {:else if buttonStyle === 'icon'}
    <!-- icon mode renders background only -->
  {:else}
    {#if img}<img src={img} alt={name} class="thumbnail" />{/if}
    <span class="scene-btn-caption">{name}</span>
  {/if}
</button>

<style>
  .scene-btn {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 3.85rem;
    padding: 0.5rem 0.75rem;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 9px;
    background: linear-gradient(180deg, #1d2536 0%, #161c2a 100%);
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.06), 0 2px 6px rgba(0, 0, 0, 0.28);
    color: #e2e8f0;
    cursor: pointer;
    text-align: center;
    transition: background 140ms ease, border-color 140ms ease, box-shadow 140ms ease, transform 80ms ease;
    overflow: hidden;
  }

  .scene-btn:hover {
    background: linear-gradient(180deg, #252f44 0%, #1b2333 100%);
    border-color: rgba(255, 255, 255, 0.18);
    color: #ffffff;
  }

  .scene-btn:active {
    transform: translateY(1px);
  }

  .scene-btn-label {
    font-size: 0.9rem;
    font-weight: 600;
    line-height: 1.25;
    letter-spacing: -0.01em;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
    word-break: break-word;
  }

  .scene-btn-tally {
    position: absolute;
    top: 5px;
    right: 6px;
    pointer-events: none;
  }

  .tally-badge {
    display: inline-block;
    font-size: 0.58rem;
    font-weight: 800;
    letter-spacing: 0.06em;
    line-height: 1;
    padding: 2px 5px;
    border-radius: 4px;
    text-transform: uppercase;
  }

  .tally-live {
    background: #ef4444;
    color: #ffffff;
  }

  .tally-pvw {
    background: #10b981;
    color: #052e16;
  }

  .tally-both {
    background: linear-gradient(90deg, #ef4444 0%, #ef4444 50%, #10b981 50%, #10b981 100%);
    color: #ffffff;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.65);
  }

  .scene-btn.preview {
    background: linear-gradient(180deg, rgba(16, 185, 129, 0.22) 0%, rgba(16, 185, 129, 0.1) 100%);
    border-color: rgba(16, 185, 129, 0.75);
    box-shadow: inset 0 1px 0 rgba(16, 185, 129, 0.25), 0 0 14px rgba(16, 185, 129, 0.16);
    color: #ecfdf5;
  }

  .scene-btn.program {
    background: linear-gradient(180deg, rgba(239, 68, 68, 0.26) 0%, rgba(239, 68, 68, 0.12) 100%);
    border-color: rgba(239, 68, 68, 0.85);
    box-shadow: inset 0 1px 0 rgba(239, 68, 68, 0.3), 0 0 16px rgba(239, 68, 68, 0.22);
    color: #fef2f2;
  }

  .scene-btn.program.preview {
    background: linear-gradient(180deg, rgba(239, 68, 68, 0.2) 0%, rgba(16, 185, 129, 0.16) 100%);
    border-top: 2px solid #ef4444;
    border-bottom: 2px solid #10b981;
    border-left: 1px solid rgba(239, 68, 68, 0.55);
    border-right: 1px solid rgba(16, 185, 129, 0.55);
    box-shadow: 0 0 14px rgba(239, 68, 68, 0.16), 0 0 14px rgba(16, 185, 129, 0.14);
    color: #ffffff;
  }

  .scene-btn.is-screenshot {
    padding: 0;
    width: 192px;
    height: 126px;
    justify-content: flex-start;
  }

  .scene-btn-caption {
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.2rem 0.4rem;
    width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .scene-btn.with-icon {
    height: 64px;
    width: 64px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
    margin: 0.35rem;
    border-radius: 10px;
    cursor: pointer;
    background: #1e293b no-repeat center center / cover;
    position: relative;
    overflow: visible;
  }

  .scene-btn.with-icon.program::before {
    content: " ";
    position: absolute;
    top: -4px;
    right: -4px;
    background: #ef4444;
    border: 2px solid #0b0e14;
    width: 14px;
    height: 14px;
    border-radius: 50%;
    box-shadow: 0 0 8px rgba(239, 68, 68, 0.7);
  }

  .thumbnail {
    display: block;
    width: 100%;
    height: calc(100% - 1.5rem);
    object-fit: cover;
    margin: 0 auto;
  }
</style>
