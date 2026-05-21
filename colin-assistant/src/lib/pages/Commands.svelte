<script lang="ts">
  type CommandType = 'response' | 'website' | 'application';
  
  interface Command {
    id: number;
    name: string;
    trigger: string;
    type: CommandType;
    value: string;
  }
  
  let commands = $state<Command[]>([
    { id: 1, name: 'Приветствие', trigger: 'привет', type: 'response', value: 'Здравствуйте! Чем могу помочь?' },
    { id: 2, name: 'Открыть Google', trigger: 'открой гугл', type: 'website', value: 'https://google.com' },
    { id: 3, name: 'Запустить браузер', trigger: 'запусти браузер', type: 'application', value: 'chrome' }
  ]);
  
  let showAddForm = $state(false);
  let newCommand = $state({
    name: '',
    trigger: '',
    type: 'response' as CommandType,
    value: ''
  });
  
  function addCommand() {
    if (newCommand.name && newCommand.trigger && newCommand.value) {
      commands.push({
        id: Date.now(),
        name: newCommand.name,
        trigger: newCommand.trigger,
        type: newCommand.type,
        value: newCommand.value
      });
      newCommand = { name: '', trigger: '', type: 'response', value: '' };
      showAddForm = false;
    }
  }
  
  function deleteCommand(id: number) {
    commands = commands.filter(cmd => cmd.id !== id);
  }
  
  function getTypeLabel(type: CommandType): string {
    const labels = {
      'response': 'Ответ',
      'website': 'Сайт',
      'application': 'Приложение'
    };
    return labels[type];
  }
  
  function getTypeIcon(type: CommandType): string {
    const icons = {
      'response': '💬',
      'website': '🌐',
      'application': '📱'
    };
    return icons[type];
  }
</script>

<div class="commands-container">
  <div class="header">
    <h1>Команды</h1>
    <button class="add-btn" on:click={() => showAddForm = !showAddForm}>
      {showAddForm ? '✕' : '+'} Добавить команду
    </button>
  </div>
  
  {#if showAddForm}
    <div class="add-form">
      <h2>Новая команда</h2>
      <div class="form-group">
        <label>Название</label>
        <input 
          type="text" 
          bind:value={newCommand.name}
          placeholder="Например: Приветствие"
        />
      </div>
      <div class="form-group">
        <label>Триггер (фраза активации)</label>
        <input 
          type="text" 
          bind:value={newCommand.trigger}
          placeholder="Например: привет"
        />
      </div>
      <div class="form-group">
        <label>Тип команды</label>
        <select bind:value={newCommand.type}>
          <option value="response">Ответ текстом</option>
          <option value="website">Открыть сайт</option>
          <option value="application">Запустить приложение</option>
        </select>
      </div>
      <div class="form-group">
        <label>
          {newCommand.type === 'response' ? 'Текст ответа' : 
           newCommand.type === 'website' ? 'URL сайта' : 'Имя приложения'}
        </label>
        <input 
          type="text" 
          bind:value={newCommand.value}
          placeholder={
            newCommand.type === 'response' ? 'Здравствуйте!' :
            newCommand.type === 'website' ? 'https://example.com' :
            'chrome'
          }
        />
      </div>
      <div class="form-actions">
        <button class="save-btn" on:click={addCommand}>Сохранить</button>
        <button class="cancel-btn" on:click={() => showAddForm = false}>Отмена</button>
      </div>
    </div>
  {/if}
  
  <div class="commands-list">
    {#if commands.length === 0}
      <div class="empty-state">
        <p>Нет команд. Добавьте первую команду!</p>
      </div>
    {:else}
      {#each commands as command (command.id)}
        <div class="command-card">
          <div class="command-header">
            <span class="command-icon">{getTypeIcon(command.type)}</span>
            <div class="command-info">
              <h3>{command.name}</h3>
              <p class="trigger">Триггер: "{command.trigger}"</p>
            </div>
            <span class="type-badge">{getTypeLabel(command.type)}</span>
          </div>
          <div class="command-value">
            {command.value}
          </div>
          <button class="delete-btn" on:click={() => deleteCommand(command.id)}>
            Удалить
          </button>
        </div>
      {/each}
    {/if}
  </div>
</div>

<style>
  .commands-container {
    max-width: 900px;
    margin: 0 auto;
  }
  
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
  }
  
  .header h1 {
    font-size: 2rem;
    color: var(--text-primary);
  }
  
  .add-btn {
    padding: 0.75rem 1.5rem;
    background: var(--accent-color);
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.95rem;
    transition: all 0.2s ease;
  }
  
  .add-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
  }
  
  .add-form {
    background: var(--bg-secondary);
    border-radius: 12px;
    padding: 2rem;
    margin-bottom: 2rem;
    border: 1px solid var(--border-color);
  }
  
  .add-form h2 {
    margin-bottom: 1.5rem;
    color: var(--text-primary);
  }
  
  .form-group {
    margin-bottom: 1.25rem;
  }
  
  .form-group label {
    display: block;
    margin-bottom: 0.5rem;
    color: var(--text-secondary);
    font-size: 0.9rem;
  }
  
  .form-group input,
  .form-group select {
    width: 100%;
    padding: 0.75rem 1rem;
    border: 1px solid var(--border-color);
    border-radius: 8px;
    background: var(--bg-primary);
    color: var(--text-primary);
    font-size: 1rem;
  }
  
  .form-group input:focus,
  .form-group select:focus {
    outline: none;
    border-color: var(--accent-color);
  }
  
  .form-actions {
    display: flex;
    gap: 1rem;
    margin-top: 1.5rem;
  }
  
  .save-btn {
    padding: 0.75rem 2rem;
    background: var(--accent-color);
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1rem;
  }
  
  .cancel-btn {
    padding: 0.75rem 2rem;
    background: transparent;
    color: var(--text-secondary);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    cursor: pointer;
    font-size: 1rem;
  }
  
  .commands-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }
  
  .empty-state {
    text-align: center;
    padding: 3rem;
    color: var(--text-secondary);
  }
  
  .command-card {
    background: var(--bg-secondary);
    border-radius: 12px;
    padding: 1.5rem;
    border: 1px solid var(--border-color);
    transition: all 0.2s ease;
  }
  
  .command-card:hover {
    border-color: var(--accent-color);
  }
  
  .command-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1rem;
  }
  
  .command-icon {
    font-size: 2rem;
  }
  
  .command-info {
    flex: 1;
  }
  
  .command-info h3 {
    font-size: 1.1rem;
    color: var(--text-primary);
    margin-bottom: 0.25rem;
  }
  
  .trigger {
    font-size: 0.85rem;
    color: var(--text-secondary);
  }
  
  .type-badge {
    padding: 0.25rem 0.75rem;
    background: var(--bg-primary);
    border-radius: 20px;
    font-size: 0.8rem;
    color: var(--text-secondary);
  }
  
  .command-value {
    padding: 0.75rem 1rem;
    background: var(--bg-primary);
    border-radius: 8px;
    color: var(--text-primary);
    font-family: monospace;
    margin-bottom: 1rem;
  }
  
  .delete-btn {
    padding: 0.5rem 1rem;
    background: transparent;
    color: #ef4444;
    border: 1px solid #ef4444;
    border-radius: 6px;
    cursor: pointer;
    font-size: 0.85rem;
    transition: all 0.2s ease;
  }
  
  .delete-btn:hover {
    background: #ef4444;
    color: white;
  }
</style>
