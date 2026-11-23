<script>
  import { ALL_SPECIES } from '../lib/config.js';
  import { displaySpecies } from '../lib/format.js';

  let { names, selected, onSelect, showAll = false } = $props();

  let row = $state();
  let canLeft = $state(false);
  let canRight = $state(false);

  // Touch users drag the row; mouse users get arrow buttons and the scroll wheel.
  function measure() {
    if (!row) return;
    canLeft = row.scrollLeft > 1;
    canRight = row.scrollLeft + row.clientWidth < row.scrollWidth - 1;
  }

  function page(dir) {
    row.scrollBy({ left: dir * row.clientWidth * 0.8, behavior: 'smooth' });
  }

  // A plain vertical wheel turns into sideways scrolling while the row can still move that way.
  function onWheel(e) {
    if (Math.abs(e.deltaX) > Math.abs(e.deltaY) || e.shiftKey) return;
    const max = row.scrollWidth - row.clientWidth;
    if (max <= 0) return;
    if ((e.deltaY < 0 && row.scrollLeft <= 0) || (e.deltaY > 0 && row.scrollLeft >= max - 1)) return;
    e.preventDefault();
    row.scrollLeft += e.deltaY;
  }

  $effect(() => {
    if (!row) return;
    names; showAll; // re-measure when the chips change
    measure();
    const ro = typeof ResizeObserver === 'function' ? new ResizeObserver(measure) : null;
    ro?.observe(row);
    row.addEventListener('wheel', onWheel, { passive: false });
    return () => { ro?.disconnect(); row.removeEventListener('wheel', onWheel); };
  });
</script>

<div class="wrap">
  <div class="chips" role="radiogroup" aria-label="Species" bind:this={row} onscroll={measure}
       class:fade-l={canLeft} class:fade-r={canRight}>
    {#if showAll}
      <button role="radio" class="all" aria-checked={selected === ALL_SPECIES} class:on={selected === ALL_SPECIES} onclick={() => onSelect(ALL_SPECIES)}>
        {displaySpecies(ALL_SPECIES)}
      </button>
    {/if}
    {#each names as name (name)}
      <button role="radio" aria-checked={name === selected} class:on={name === selected} onclick={() => onSelect(name)}>
        {displaySpecies(name)}
      </button>
    {/each}
  </div>
  {#if canLeft}
    <button class="arrow left" aria-label="Scroll species left" tabindex="-1" onclick={() => page(-1)}>‹</button>
  {/if}
  {#if canRight}
    <button class="arrow right" aria-label="Scroll species right" tabindex="-1" onclick={() => page(1)}>›</button>
  {/if}
</div>

<style>
  .wrap { position: relative; }
  .chips { display: flex; gap: 6px; overflow-x: auto; padding: 4px 0; scrollbar-width: none; }
  .chips button {
    flex-shrink: 0; min-height: 36px; padding: 0 12px; border-radius: 18px; cursor: pointer;
    border: 1px solid var(--accent); background: transparent; color: var(--accent); white-space: nowrap;
  }
  .chips .on { background: var(--accent); color: #fff; }
  .chips .all { border-color: var(--all-species); color: var(--all-species); }
  .chips .all.on { background: var(--all-species); color: var(--surface); }

  /* Arrows only on mouse/trackpad devices; phones keep the plain drag. */
  .arrow { display: none; }
  @media (hover: hover) and (pointer: fine) {
    .arrow {
      display: grid; place-items: center; position: absolute; top: 50%; transform: translateY(-50%);
      width: 32px; height: 32px; padding: 0; border-radius: 50%; cursor: pointer;
      border: 1px solid var(--border); background: var(--surface); color: var(--text);
      box-shadow: var(--shadow); font-size: 20px; line-height: 1;
    }
    .arrow:hover { background: var(--hover); }
    .chips.fade-l { --l: 40px; }
    .chips.fade-r { --r: 40px; }
    .chips.fade-l, .chips.fade-r {
      mask-image: linear-gradient(to right, transparent 0, #000 var(--l, 0px), #000 calc(100% - var(--r, 0px)), transparent 100%);
    }
    .left { left: 0; }
    .right { right: 0; }
  }
</style>
