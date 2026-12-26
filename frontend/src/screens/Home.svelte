<script lang="ts">
  import AppDialog from '../components/AppDialog.svelte';
  import AppGrid from '../components/AppGrid.svelte';
  import CatalogPicker from '../components/CatalogPicker.svelte';
  import CategoryTabs from '../components/CategoryTabs.svelte';
  import SearchBox from '../components/SearchBox.svelte';
  import Topbar from '../components/Topbar.svelte';
  import type { AppInput, AppItem, CatalogEntry } from '../lib/api';
  import { apps, groupByCategory } from '../lib/apps.svelte';
  import { play, snapshot } from '../lib/flip';
  import { statuses } from '../lib/status.svelte';
  import { greeting } from '../lib/tile';
  import { ui } from '../lib/ui.svelte';
  import { view, type View } from '../lib/view.svelte';
  import { tick } from 'svelte';

  // What is open, if anything. Adding is two steps: pick a preset (or a custom app), then
  // check the details. Editing goes straight to the details.
  type Dialog =
    | { step: 'pick' }
    | { step: 'details'; app: AppItem | null; preset: CatalogEntry | null };
  let dialog = $state<Dialog | null>(null);

  const adding = () => {
    remember();
    dialog = { step: 'pick' };
  };
  const editing = (app: AppItem) => {
    remember();
    dialog = { step: 'details', app, preset: null };
  };
  // Narrowed once here, so the template and the handlers below stay simple.
  const details = $derived(dialog?.step === 'details' ? dialog : null);

  // Where focus was when the first dialog opened. Closing a dialog normally gives focus back, but
  // not when the control is gone (the app was deleted) or the dialog replaced another one (a new
  // app: picker, then details), and a keyboard user must not be left with nothing focused.
  let opener: { el: HTMLElement; index: number } | null = null;

  function remember() {
    if (dialog || !(document.activeElement instanceof HTMLElement)) return;
    const el = document.activeElement;
    opener = { el, index: [...(main?.querySelectorAll('a.open') ?? [])].indexOf(el as HTMLAnchorElement) };
  }

  async function closed() {
    dialog = null;
    await tick();
    const was = opener;
    opener = null;
    if (document.activeElement && document.activeElement !== document.body) return;
    const tiles = [...(main?.querySelectorAll<HTMLElement>('a.open') ?? [])];
    const near = was && was.index >= 0 ? tiles[Math.min(was.index, tiles.length - 1)] : undefined;
    const target = was?.el.isConnected ? was.el : (near ?? document.querySelector<HTMLElement>('main .add-tile, main .empty button, .bar .add'));
    target?.focus();
  }

  // Touch screens have no hover, so the edit and star buttons wait behind this switch.
  let editMode = $state(false);

  let query = $state('');
  let searchInput = $state<HTMLInputElement>();
  let tab = $state('All');

  $effect(() => {
    apps.load();
    statuses.start();
    return () => {
      apps.clear();
      statuses.stop();
    };
  });

  // Apps whose status check says they are offline, and the filter that shows only them.
  const offline = $derived(apps.items.filter((a) => a.checkEnabled && statuses.of(a.id)?.state === 'down'));
  let offlineOnly = $state(false);
  const showOffline = $derived(offlineOnly && offline.length > 0);

  // The bottom bar on a phone asks for search or add. Do it, and clear the request.
  $effect(() => {
    const request = ui.request;
    if (!request) return;
    ui.request = null;
    if (request === 'add') {
      adding();
    } else {
      searchInput?.scrollIntoView({ block: 'nearest' });
      searchInput?.focus();
    }
  });

  const save = (input: AppInput) =>
    details?.app ? apps.update(details.app.id, input) : apps.create(input);

  const count = $derived(apps.items.length);

  // --- search ---
  const q = $derived(query.trim().toLowerCase());
  const searching = $derived(q !== '');
  const matches = $derived(
    searching ? apps.items.filter((a) => [a.name, a.category, a.url].some((f) => f.toLowerCase().includes(q))) : [],
  );

  /** Enter opens the best match. With no match it searches the web instead. */
  function enter() {
    if (!searching) return;
    const first = matches[0];
    if (!first) {
      window.open(`https://duckduckgo.com/?q=${encodeURIComponent(query.trim())}`, '_blank', 'noopener,noreferrer');
    } else if (first.newTab) {
      window.open(first.url, '_blank', 'noopener,noreferrer');
    } else {
      location.assign(first.url);
    }
  }

  // The "/" key jumps to the search box, unless you are typing somewhere or a dialog is open.
  function keydown(e: KeyboardEvent) {
    if (e.key !== '/' || e.ctrlKey || e.metaKey || e.altKey || dialog) return;
    const el = e.target as HTMLElement | null;
    if (el && (el.isContentEditable || ['INPUT', 'TEXTAREA', 'SELECT'].includes(el.tagName))) return;
    e.preventDefault();
    searchInput?.focus();
  }

  // --- layout: split by category, or one list in the saved order ---
  let main = $state<HTMLElement>();
  const flat = $derived(view.current === 'flat');

  /** Switches layout, with the tiles gliding from their old places to the new ones. */
  async function choose(next: View) {
    if (next === view.current) return;
    const before = main ? snapshot(main) : null;
    view.set(next);
    await tick();
    if (main && before) play(main, before);
  }

  // --- category tabs ---
  // If the chosen category no longer exists (its last app was moved or deleted), show everything.
  const activeTab = $derived(tab !== 'All' && apps.categories.includes(tab) ? tab : 'All');
  const groups = $derived(
    searching
      ? groupByCategory(matches)
      : activeTab === 'All'
        ? apps.groups
        : apps.groups.filter((g) => g.name === activeTab),
  );

  // Dragging changes the order of a whole category, so it is off while a search hides some of its apps.
  const reorderable = $derived(!searching);
</script>

<svelte:window onkeydown={keydown} />

<Topbar current="dashboard">
  {#snippet center()}
    <SearchBox bind:value={query} bind:input={searchInput} onenter={enter} />
  {/snippet}
  <button class="button add" aria-label="Add app" title="Add app" onclick={() => adding()}>
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" aria-hidden="true"><path d="M12 5v14M5 12h14" /></svg>
  </button>
</Topbar>

<main bind:this={main}>
  <div class="hello">
    <div>
      <h1>{greeting()}</h1>
      {#if apps.loaded}
        <p>{count === 1 ? '1 app' : `${count} apps`}</p>
      {/if}
    </div>
    <div class="controls">
      {#if offline.length > 0}
        <button class="button secondary offline-toggle" type="button" aria-pressed={showOffline} onclick={() => (offlineOnly = !offlineOnly)}>
          <span class="red" aria-hidden="true"></span>Offline · {offline.length}
        </button>
      {/if}
      {#if apps.loaded && count > 1}
        <div class="views" role="group" aria-label="Layout">
          <button type="button" aria-pressed={!flat} onclick={() => choose('grouped')}>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M4 6h7M4 12h7M4 18h7M15 6h5M15 12h5M15 18h5" /></svg>
            By category
          </button>
          <button type="button" aria-pressed={flat} onclick={() => choose('flat')}>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><rect x="4" y="4" width="6" height="6" rx="1" /><rect x="14" y="4" width="6" height="6" rx="1" /><rect x="4" y="14" width="6" height="6" rx="1" /><rect x="14" y="14" width="6" height="6" rx="1" /></svg>
            All apps
          </button>
        </div>
      {/if}
      {#if apps.loaded && count > 0}
        <button class="button secondary edit-toggle" type="button" aria-pressed={editMode} onclick={() => (editMode = !editMode)}>
          {editMode ? 'Done' : 'Edit'}
        </button>
      {/if}
    </div>
    <!-- A row of their own: they come and go with the layout, and must not move the buttons above. -->
    {#if apps.loaded && apps.categories.length > 1 && !searching && !flat && !showOffline}
      <CategoryTabs categories={apps.categories} selected={activeTab} onselect={(name) => (tab = name)} />
    {/if}
  </div>

  {#if apps.error}
    <div class="alert" role="alert">
      {apps.error}
      {#if apps.loaded}
        <button class="button secondary" onclick={() => apps.dismissError()}>Dismiss</button>
      {:else}
        <button class="button secondary" onclick={() => apps.load()}>Try again</button>
      {/if}
    </div>
  {/if}

  {#if !apps.loaded}
    {#if !apps.error}<p class="muted" role="status">Loading your apps…</p>{/if}
  {:else if count === 0}
    <section class="empty">
      <h2>No apps yet</h2>
      <p>Add the first app to build your dashboard.</p>
      <button class="button" onclick={() => adding()}>Add your first app</button>
    </section>
  {:else if searching && matches.length === 0}
    <section class="empty" role="status">
      <h2>No app matches “{query.trim()}”</h2>
      <p>Press Enter to search the web instead.</p>
      <button class="button" onclick={enter}>Search the web</button>
    </section>
  {:else}
    {#if flat || showOffline}
      <section aria-label={searching ? 'Matching apps' : showOffline ? 'Offline apps' : 'All apps'} data-nav-start>
        <AppGrid
          apps={searching ? matches : showOffline ? offline : apps.items}
          reorderable={!searching && !showOffline}
          editing={editMode}
          onedit={editing}
          onfavourite={(app) => apps.toggleFavourite(app)}
          onmove={(from, to) => apps.moveAll(from, to)}
          onadd={!searching && !showOffline ? () => adding() : undefined}
        />
      </section>
    {:else}
    {#if !searching && activeTab === 'All' && apps.favourites.length > 0}
      <section aria-labelledby="favourites" data-flip-skip data-flip-fade data-nav-start>
        <h2 id="favourites">Favourites</h2>
        <AppGrid
          apps={apps.favourites}
          editing={editMode}
          onedit={editing}
          onfavourite={(app) => apps.toggleFavourite(app)}
        />
      </section>
    {/if}

    {#each groups as group, i (group.name)}
      <section aria-labelledby="group-{i}" data-nav-start>
        <h2 id="group-{i}" data-flip-fade>{searching ? `${group.name} (${group.apps.length})` : group.name}</h2>
        <AppGrid
          apps={group.apps}
          {reorderable}
          editing={editMode}
          onedit={editing}
          onfavourite={(app) => apps.toggleFavourite(app)}
          onmove={(from, to) => apps.move(group.name, from, to)}
          group="categories"
          list={group.name}
          onmoveout={(fromList, toList, from, to) => apps.moveToCategory(fromList, toList, from, to)}
          onmoveedge={(index, direction) => {
            const next = groups[i + (direction === 'up' ? -1 : 1)];
            if (!next) return;
            apps.moveToCategory(group.name, next.name, index, direction === 'up' ? next.apps.length : 0);
            ui.announcement = `${group.apps[index]?.name ?? 'App'} moved to ${next.name}`;
          }}
          onadd={!searching && i === groups.length - 1 ? () => adding() : undefined}
        />
      </section>
    {/each}
    {/if}
  {/if}
</main>

{#if dialog?.step === 'pick'}
  <CatalogPicker
    onpick={(preset) => (dialog = { step: 'details', app: null, preset })}
    oncustom={() => (dialog = { step: 'details', app: null, preset: null })}
    onclose={closed}
  />
{:else if details}
  {#key `${details.app?.id ?? 'new'}-${details.preset?.id ?? ''}`}
    <AppDialog
      app={details.app}
      preset={details.preset}
      onback={details.app ? undefined : adding}
      categories={apps.categories}
      onsave={save}
      ondelete={(id) => apps.remove(id)}
      onclose={closed}
    />
  {/key}
{/if}

<style>
  main {
    max-width: 1120px;
    margin: 0 auto;
    padding: 24px max(16px, var(--safe-right)) 64px max(16px, var(--safe-left));
    display: flex;
    flex-direction: column;
    gap: 28px;
  }
  @media (min-width: 640px) {
    main {
      padding: 32px max(32px, var(--safe-right)) 64px max(32px, var(--safe-left));
    }
  }
  .hello {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-end;
    justify-content: space-between;
    gap: 16px;
  }
  .hello h1 {
    margin: 0;
    font-size: 26px;
  }
  .hello p,
  .muted {
    margin: 4px 0 0;
    font-size: 14px;
    color: var(--muted);
  }
  .controls {
    display: flex;
    align-items: center;
    gap: 8px;
    max-width: 100%;
  }
  /* The tabs scroll sideways instead of wrapping. */
  .hello :global(.tabs) {
    flex: 1 1 100%;
    min-width: 0;
  }
  .edit-toggle {
    flex-shrink: 0;
    height: 44px;
    padding: 0 18px;
    font-size: 14px;
  }
  .edit-toggle[aria-pressed='true'] {
    background: var(--accent);
    border-color: var(--accent);
    color: var(--on-accent);
  }
  /* Only touch screens need it. With a mouse, the buttons show on hover. */
  @media (hover: hover) {
    .edit-toggle {
      display: none;
    }
  }

  .offline-toggle {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 8px;
    height: 44px;
    padding: 0 14px;
    font-size: 14px;
  }
  .offline-toggle .red {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--bad);
  }
  .offline-toggle[aria-pressed='true'] {
    border-color: var(--bad);
    outline: 1px solid var(--bad);
  }
  .views {
    display: flex;
    flex-shrink: 0;
    padding: 3px;
    gap: 2px;
    border: 1px solid var(--border);
    border-radius: 12px;
    background: var(--surface);
  }
  .views button {
    display: flex;
    align-items: center;
    gap: 6px;
    height: 38px;
    padding: 0 12px;
    border: 0;
    border-radius: 9px;
    background: transparent;
    color: var(--muted);
    font: inherit;
    font-size: 13px;
    /* The same weight either way: bolding the chosen one would change the width. */
    font-weight: 600;
    cursor: pointer;
  }
  .views button:hover {
    color: var(--text);
  }
  .views button[aria-pressed='true'] {
    background: var(--accent);
    color: var(--on-accent);
  }
  .views button:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }
  /* On a phone the icons say enough, and the tabs need the room. */
  @media (max-width: 599px) {
    .controls {
      flex: 1 1 100%;
      flex-wrap: wrap;
    }
    .hello :global(.tabs) {
      /* Fade the right edge so a cut-off tab reads as "scroll for more". The padding lets the last tab scroll clear of it. */
      padding-right: 32px;
      mask-image: linear-gradient(to right, #000 calc(100% - 32px), transparent);
    }
    .edit-toggle {
      margin-left: auto;
    }
    .views button {
      width: 44px;
      height: 44px;
      padding: 0;
      justify-content: center;
      font-size: 0;
      gap: 0;
    }
    .views {
      padding: 0;
      border-radius: 12px;
    }
  }

  section h2 {
    margin: 0 0 12px;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--muted);
  }

  .empty {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    padding: 48px 16px;
    text-align: center;
    background: var(--surface);
    border: 1px dashed var(--border);
    border-radius: 14px;
  }
  .empty h2 {
    margin: 0;
    font-size: 18px;
    text-transform: none;
    letter-spacing: 0;
    color: var(--text);
  }
  .empty p {
    margin: 0 0 12px;
    color: var(--muted);
  }
  .alert {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 12px 14px;
    border: 1px solid var(--bad);
    border-radius: 10px;
    font-size: 14px;
  }
  .alert .button {
    height: 44px;
    font-size: 14px;
  }
</style>
