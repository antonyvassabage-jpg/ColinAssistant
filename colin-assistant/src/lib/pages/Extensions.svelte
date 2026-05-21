<script lang="ts">
  interface Extension {
    id: number;
    name: string;
    description: string;
    steps: string[];
    enabled: boolean;
  }
  
  let extensions = $state<Extension[]>([
    {
      id: 1,
      name: 'Утренний ритуал',
      description: 'Автоматическое включение музыки, погоды и новостей утром',
      steps: ['Включить любимую музыку', 'Сообщить погоду', 'Зачитать новости'],
      enabled: false
    },
    {
      id: 2,
      name: 'Режим работы',
      description: 'Настройка рабочей среды одним голосом',
      steps: ['Открыть рабочий браузер', 'Запустить календарь', 'Включить уведомления'],
      enabled: false
    }
  ]);
  
  function toggleExtension(id: number) {
    const ext = extensions.find(e => e.id === id);
    if (ext) {
      ext.enabled = !ext.enabled;
    }
  }
</script>

<div class="extensions-container">
  <div class="header">
    <h1>Расширения</h1>
    <p class="subtitle">
      Создавайте пошаговые алгоритмы для автоматизации действий ассистента
    </p>
  </div>
  
  <div class="extensions-grid">
    {#each extensions as extension (extension.id)}
      <div class:extension-card={true} class:enabled={extension.enabled}>
        <div class="card-header">
          <div class="card-title">
            <h3>{extension.name}</h3>
            <span class:status-badge={true} class:active={extension.enabled}>
              {extension.enabled ? 'Активно' : 'Неактивно'}
            </span>
          </div>
          <label class="toggle-switch">
            <input 
              type="checkbox" 
              checked={extension.enabled}
              on:change={() => toggleExtension(extension.id)}
            />
            <span class="slider"></span>
          </label>
        </div>
        
        <p class="description">{extension.description}</p>
        
        <div class="steps-section">
          <h4>Шаги выполнения:</h4>
          <ol class="steps-list">
            {#each extension.steps as step, index (index)}
              <li>{step}</li>
            {/each}
          </ol>
        </div>
        
        <button class="edit-btn">
          ✏️ Редактировать
        </button>
      </div>
    {/each}
  </div>
  
  <div class="add-extension-placeholder">
    <div class="placeholder-content">
      <span class="plus-icon">+</span>
      <h3>Создать расширение</h3>
      <p>Добавьте свой собственный алгоритм действий</p>
    </div>
  </div>
</div>

<style>
  .extensions-container {
    max-width: 1000px;
    margin: 0 auto;
  }
  
  .header {
    margin-bottom: 2rem;
  }
  
  .header h1 {
    font-size: 2rem;
    color: var(--text-primary);
    margin-bottom: 0.5rem;
  }
  
  .subtitle {
    color: var(--text-secondary);
    font-size: 1rem;
  }
  
  .extensions-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(400px, 1fr));
    gap: 1.5rem;
    margin-bottom: 2rem;
  }
  
  .extension-card {
    background: var(--bg-secondary);
    border-radius: 12px;
    padding: 1.5rem;
    border: 1px solid var(--border-color);
    transition: all 0.3s ease;
  }
  
  .extension-card.enabled {
    border-color: #10b981;
    box-shadow: 0 4px 12px rgba(16, 185, 129, 0.15);
  }
  
  .card-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 1rem;
  }
  
  .card-title {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .card-title h3 {
    font-size: 1.2rem;
    color: var(--text-primary);
  }
  
  .status-badge {
    display: inline-block;
    padding: 0.25rem 0.75rem;
    border-radius: 20px;
    font-size: 0.75rem;
    background: var(--bg-primary);
    color: var(--text-secondary);
  }
  
  .status-badge.active {
    background: rgba(16, 185, 129, 0.1);
    color: #10b981;
  }
  
  .toggle-switch {
    position: relative;
    display: inline-block;
    width: 50px;
    height: 26px;
  }
  
  .toggle-switch input {
    opacity: 0;
    width: 0;
    height: 0;
  }
  
  .slider {
    position: absolute;
    cursor: pointer;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: var(--bg-primary);
    border: 1px solid var(--border-color);
    transition: 0.3s;
    border-radius: 26px;
  }
  
  .slider:before {
    position: absolute;
    content: "";
    height: 20px;
    width: 20px;
    left: 2px;
    bottom: 2px;
    background-color: var(--text-secondary);
    transition: 0.3s;
    border-radius: 50%;
  }
  
  input:checked + .slider {
    background-color: #10b981;
    border-color: #10b981;
  }
  
  input:checked + .slider:before {
    transform: translateX(24px);
    background-color: white;
  }
  
  .description {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 1.5rem;
    line-height: 1.5;
  }
  
  .steps-section h4 {
    font-size: 0.9rem;
    color: var(--text-primary);
    margin-bottom: 0.75rem;
  }
  
  .steps-list {
    padding-left: 1.25rem;
    margin: 0;
  }
  
  .steps-list li {
    color: var(--text-secondary);
    font-size: 0.85rem;
    margin-bottom: 0.5rem;
    line-height: 1.4;
  }
  
  .edit-btn {
    width: 100%;
    margin-top: 1rem;
    padding: 0.75rem;
    background: transparent;
    border: 1px dashed var(--border-color);
    border-radius: 8px;
    color: var(--text-secondary);
    cursor: pointer;
    font-size: 0.9rem;
    transition: all 0.2s ease;
  }
  
  .edit-btn:hover {
    border-color: var(--accent-color);
    color: var(--accent-color);
  }
  
  .add-extension-placeholder {
    border: 2px dashed var(--border-color);
    border-radius: 12px;
    padding: 3rem;
    text-align: center;
    cursor: pointer;
    transition: all 0.2s ease;
  }
  
  .add-extension-placeholder:hover {
    border-color: var(--accent-color);
    background: var(--bg-hover);
  }
  
  .placeholder-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }
  
  .plus-icon {
    font-size: 3rem;
    color: var(--text-secondary);
  }
  
  .placeholder-content h3 {
    font-size: 1.2rem;
    color: var(--text-primary);
  }
  
  .placeholder-content p {
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
</style>
