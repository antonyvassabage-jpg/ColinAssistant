<script lang="ts">
  import Home from './lib/pages/Home.svelte';
  import Commands from './lib/pages/Commands.svelte';
  import Extensions from './lib/pages/Extensions.svelte';
  import Settings from './lib/pages/Settings.svelte';
  
  type Tab = 'home' | 'commands' | 'extensions' | 'settings';
  
  let activeTab: Tab = 'home';
  
  const tabs = [
    { id: 'home' as Tab, label: 'Главная', icon: 'home' },
    { id: 'commands' as Tab, label: 'Команды', icon: 'commands' },
    { id: 'extensions' as Tab, label: 'Расширения', icon: 'extensions' },
    { id: 'settings' as Tab, label: 'Настройки', icon: 'settings' }
  ];
</script>

<main class="app">
  <nav class="sidebar">
    <div class="logo">
      <h1>ColinAssistant</h1>
    </div>
    <ul class="nav-tabs">
      {#each tabs as tab}
        <li 
          class:active={activeTab === tab.id}
          on:click={() => activeTab = tab.id}
        >
          <span class="tab-icon">{tab.icon}</span>
          <span class="tab-label">{tab.label}</span>
        </li>
      {/each}
    </ul>
  </nav>
  
  <section class="content">
    {#if activeTab === 'home'}
      <Home />
    {:else if activeTab === 'commands'}
      <Commands />
    {:else if activeTab === 'extensions'}
      <Extensions />
    {:else if activeTab === 'settings'}
      <Settings />
    {/if}
  </section>
</main>

<style>
  :global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }
  
  :global(body) {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    background: var(--bg-primary);
    color: var(--text-primary);
  }
  
  .app {
    display: flex;
    height: 100vh;
    width: 100vw;
  }
  
  .sidebar {
    width: 250px;
    background: var(--bg-secondary);
    border-right: 1px solid var(--border-color);
    display: flex;
    flex-direction: column;
    padding: 1rem;
  }
  
  .logo {
    padding: 1rem 0;
    margin-bottom: 2rem;
  }
  
  .logo h1 {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--accent-color);
  }
  
  .nav-tabs {
    list-style: none;
  }
  
  .nav-tabs li {
    padding: 0.75rem 1rem;
    margin-bottom: 0.5rem;
    border-radius: 8px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    transition: all 0.2s ease;
  }
  
  .nav-tabs li:hover {
    background: var(--bg-hover);
  }
  
  .nav-tabs li.active {
    background: var(--accent-color);
    color: white;
  }
  
  .tab-icon {
    font-size: 1.2rem;
  }
  
  .tab-label {
    font-size: 0.95rem;
  }
  
  .content {
    flex: 1;
    padding: 2rem;
    overflow-y: auto;
    background: var(--bg-primary);
  }
</style>
