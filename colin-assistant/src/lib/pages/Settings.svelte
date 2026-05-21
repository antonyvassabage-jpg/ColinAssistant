<script lang="ts">
  type SettingsTab = 'general' | 'tts' | 'stt';
  
  let activeSettingsTab: SettingsTab = 'general';
  
  // Theme state
  let isDarkTheme = $state(true);
  
  // System settings
  let minimizeToTray = $state(true);
  let autoStart = $state(false);
  
  // TTS settings
  let selectedVoice = $state('ru-RU-Svetlana');
  let voiceSpeed = $state(1.0);
  let voiceVolume = $state(1.0);
  
  const voices = [
    { id: 'ru-RU-Svetlana', name: 'Светлана (RU)' },
    { id: 'ru-RU-Dmitri', name: 'Дмитрий (RU)' },
    { id: 'en-US-Aria', name: 'Aria (EN)' },
    { id: 'en-US-Guy', name: 'Guy (EN)' }
  ];
  
  // STT settings
  let sttEngine = $state<'gsl' | 'vosk'>('vosk');
  let keywordDetector = $state<'rustpotter' | 'pvporcupine'>('rustpotter');
  let sensitivity = $state(0.7);
  
  const settingsTabs = [
    { id: 'general' as SettingsTab, label: 'Основное' },
    { id: 'tts' as SettingsTab, label: 'Озвучка' },
    { id: 'stt' as SettingsTab, label: 'Распознавание' }
  ];
</script>

<div class="settings-container">
  <div class="settings-header">
    <h1>Настройки</h1>
  </div>
  
  <div class="settings-tabs">
    {#each settingsTabs as tab}
      <button 
        class:active={activeSettingsTab === tab.id}
        on:click={() => activeSettingsTab = tab.id}
      >
        {tab.label}
      </button>
    {/each}
  </div>
  
  <div class="settings-content">
    {#if activeSettingsTab === 'general'}
      <div class="settings-section">
        <h2>Тема оформления</h2>
        <div class="setting-item">
          <div class="setting-info">
            <span class="setting-label">Тёмная тема</span>
            <span class="setting-description">Переключить между светлой и тёмной темой</span>
          </div>
          <label class="toggle-switch">
            <input type="checkbox" checked={isDarkTheme} />
            <span class="slider"></span>
          </label>
        </div>
      </div>
      
      <div class="settings-section">
        <h2>Системные настройки</h2>
        <div class="setting-item">
          <div class="setting-info">
            <span class="setting-label">Сворачивать в трей</span>
            <span class="setting-description">При закрытии окна сворачивать приложение в системный трей</span>
          </div>
          <label class="toggle-switch">
            <input type="checkbox" checked={minimizeToTray} />
            <span class="slider"></span>
          </label>
        </div>
        
        <div class="setting-item">
          <div class="setting-info">
            <span class="setting-label">Автозапуск с Windows</span>
            <span class="setting-description">Запускать приложение автоматически при загрузке системы</span>
          </div>
          <label class="toggle-switch">
            <input type="checkbox" checked={autoStart} />
            <span class="slider"></span>
          </label>
        </div>
      </div>
    {:else if activeSettingsTab === 'tts'}
      <div class="settings-section">
        <h2>Голос ассистента</h2>
        <div class="setting-item vertical">
          <label class="setting-label">Выберите голос</label>
          <select bind:value={selectedVoice} class="setting-select">
            {#each voices as voice}
              <option value={voice.id}>{voice.name}</option>
            {/each}
          </select>
        </div>
        
        <div class="setting-item vertical">
          <div class="setting-label-row">
            <span class="setting-label">Скорость речи</span>
            <span class="setting-value">{voiceSpeed.toFixed(1)}x</span>
          </div>
          <input 
            type="range" 
            min="0.5" 
            max="2.0" 
            step="0.1"
            bind:value={voiceSpeed}
            class="setting-slider"
          />
        </div>
        
        <div class="setting-item vertical">
          <div class="setting-label-row">
            <span class="setting-label">Громкость</span>
            <span class="setting-value">{Math.round(voiceVolume * 100)}%</span>
          </div>
          <input 
            type="range" 
            min="0" 
            max="1" 
            step="0.05"
            bind:value={voiceVolume}
            class="setting-slider"
          />
        </div>
        
        <div class="setting-item">
          <button class="test-voice-btn">
            🔊 Тестировать голос
          </button>
        </div>
      </div>
    {:else if activeSettingsTab === 'stt'}
      <div class="settings-section">
        <h2>Движок распознавания речи</h2>
        <div class="setting-item vertical">
          <span class="setting-label">Выберите движок</span>
          <div class="radio-group">
            <label class="radio-option">
              <input 
                type="radio" 
                name="stt-engine"
                value="gsl"
                checked={sttEngine === 'gsl'}
                on:change={() => sttEngine = 'gsl'}
              />
              <span class="radio-label">
                <strong>GSR</strong>
                <span>Google Speech Recognition</span>
              </span>
            </label>
            <label class="radio-option">
              <input 
                type="radio" 
                name="stt-engine"
                value="vosk"
                checked={sttEngine === 'vosk'}
                on:change={() => sttEngine = 'vosk'}
              />
              <span class="radio-label">
                <strong>Vosk</strong>
                <span>Оффлайн распознавание</span>
              </span>
            </label>
          </div>
        </div>
      </div>
      
      <div class="settings-section">
        <h2>Keyword Detection</h2>
        <div class="setting-item vertical">
          <span class="setting-label">Детектор ключевых слов</span>
          <div class="radio-group">
            <label class="radio-option">
              <input 
                type="radio" 
                name="keyword-detector"
                value="rustpotter"
                checked={keywordDetector === 'rustpotter'}
                on:change={() => keywordDetector = 'rustpotter'}
              />
              <span class="radio-label">
                <strong>Rustpotter</strong>
                <span>Нативный Rust детектор</span>
              </span>
            </label>
            <label class="radio-option">
              <input 
                type="radio" 
                name="keyword-detector"
                value="pvporcupine"
                checked={keywordDetector === 'pvporcupine'}
                on:change={() => keywordDetector = 'pvporcupine'}
              />
              <span class="radio-label">
                <strong>PvPorcupine</strong>
                <span>Picovoice Porcupine</span>
              </span>
            </label>
          </div>
        </div>
        
        <div class="setting-item vertical">
          <div class="setting-label-row">
            <span class="setting-label">Чувствительность</span>
            <span class="setting-value">{Math.round(sensitivity * 100)}%</span>
          </div>
          <input 
            type="range" 
            min="0" 
            max="1" 
            step="0.05"
            bind:value={sensitivity}
            class="setting-slider"
          />
          <p class="setting-description">
            Чем выше чувствительность, тем чаще будет активироваться ассистент
          </p>
        </div>
      </div>
    {/if}
  </div>
</div>

<style>
  .settings-container {
    max-width: 800px;
    margin: 0 auto;
  }
  
  .settings-header h1 {
    font-size: 2rem;
    color: var(--text-primary);
    margin-bottom: 1.5rem;
  }
  
  .settings-tabs {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 0.5rem;
  }
  
  .settings-tabs button {
    padding: 0.75rem 1.5rem;
    background: transparent;
    border: none;
    border-radius: 8px;
    color: var(--text-secondary);
    cursor: pointer;
    font-size: 0.95rem;
    transition: all 0.2s ease;
  }
  
  .settings-tabs button:hover {
    background: var(--bg-hover);
    color: var(--text-primary);
  }
  
  .settings-tabs button.active {
    background: var(--accent-color);
    color: white;
  }
  
  .settings-content {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }
  
  .settings-section {
    background: var(--bg-secondary);
    border-radius: 12px;
    padding: 1.5rem;
    border: 1px solid var(--border-color);
  }
  
  .settings-section h2 {
    font-size: 1.3rem;
    color: var(--text-primary);
    margin-bottom: 1.25rem;
    padding-bottom: 0.75rem;
    border-bottom: 1px solid var(--border-color);
  }
  
  .setting-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 0;
    border-bottom: 1px solid var(--border-color);
  }
  
  .setting-item:last-child {
    border-bottom: none;
  }
  
  .setting-item.vertical {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .setting-info {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }
  
  .setting-label {
    font-size: 1rem;
    color: var(--text-primary);
    font-weight: 500;
  }
  
  .setting-description {
    font-size: 0.85rem;
    color: var(--text-secondary);
  }
  
  .setting-label-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
  }
  
  .setting-value {
    font-size: 0.9rem;
    color: var(--accent-color);
    font-weight: 600;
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
    background-color: var(--accent-color);
    border-color: var(--accent-color);
  }
  
  input:checked + .slider:before {
    transform: translateX(24px);
    background-color: white;
  }
  
  .setting-select {
    width: 100%;
    padding: 0.75rem 1rem;
    border: 1px solid var(--border-color);
    border-radius: 8px;
    background: var(--bg-primary);
    color: var(--text-primary);
    font-size: 1rem;
    cursor: pointer;
  }
  
  .setting-select:focus {
    outline: none;
    border-color: var(--accent-color);
  }
  
  .setting-slider {
    width: 100%;
    height: 6px;
    border-radius: 3px;
    background: var(--bg-primary);
    outline: none;
    -webkit-appearance: none;
  }
  
  .setting-slider::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--accent-color);
    cursor: pointer;
  }
  
  .test-voice-btn {
    padding: 0.75rem 1.5rem;
    background: var(--accent-color);
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.95rem;
    transition: all 0.2s ease;
  }
  
  .test-voice-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
  }
  
  .radio-group {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    width: 100%;
  }
  
  .radio-option {
    display: flex;
    align-items: flex-start;
    gap: 0.75rem;
    padding: 1rem;
    background: var(--bg-primary);
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s ease;
    border: 1px solid var(--border-color);
  }
  
  .radio-option:hover {
    border-color: var(--accent-color);
  }
  
  .radio-option input[type="radio"] {
    margin-top: 0.25rem;
    accent-color: var(--accent-color);
  }
  
  .radio-label {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }
  
  .radio-label strong {
    color: var(--text-primary);
    font-size: 0.95rem;
  }
  
  .radio-label span {
    color: var(--text-secondary);
    font-size: 0.8rem;
  }
</style>
