<script lang="ts">
  let isActive = $state(false);
  
  function toggleAssistant() {
    isActive = !isActive;
  }
</script>

<div class="home-container">
  <div class="assistant-button-wrapper">
    <button 
      class:active={isActive}
      class="assistant-button"
      on:click={toggleAssistant}
    >
      <div class="button-content">
        <div class="pulse-ring"></div>
        <svg class="mic-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/>
          <path d="M19 10v2a7 7 0 0 1-14 0v-2"/>
          <line x1="12" y1="19" x2="12" y2="23"/>
          <line x1="8" y1="23" x2="16" y2="23"/>
        </svg>
        <span class="button-text">
          {isActive ? 'Ассистент активен' : 'Включить ассистент'}
        </span>
        <span class="button-subtext">
          {isActive ? 'Нажмите чтобы выключить' : 'Нажмите для активации голосового управления'}
        </span>
      </div>
    </button>
  </div>
  
  <div class="status-info">
    <h2>ColinAssistant</h2>
    <p>Ваш персональный голосовой помощник</p>
    {#if isActive}
      <div class="status-indicator active">
        <span class="dot"></span>
        <span>Слушаю...</span>
      </div>
    {:else}
      <div class="status-indicator">
        <span class="dot inactive"></span>
        <span>Ожидание активации</span>
      </div>
    {/if}
  </div>
</div>

<style>
  .home-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    gap: 3rem;
  }
  
  .assistant-button-wrapper {
    display: flex;
    justify-content: center;
    align-items: center;
  }
  
  .assistant-button {
    width: 280px;
    height: 280px;
    border-radius: 50%;
    border: none;
    background: linear-gradient(135deg, var(--accent-color), var(--accent-gradient-end, #667eea));
    color: white;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: all 0.3s ease;
    box-shadow: 0 10px 40px rgba(102, 126, 234, 0.4);
  }
  
  .assistant-button:hover {
    transform: scale(1.05);
    box-shadow: 0 15px 50px rgba(102, 126, 234, 0.5);
  }
  
  .assistant-button:active {
    transform: scale(0.98);
  }
  
  .assistant-button.active {
    background: linear-gradient(135deg, #10b981, #059669);
    box-shadow: 0 10px 40px rgba(16, 185, 129, 0.4);
    animation: pulse 2s infinite;
  }
  
  @keyframes pulse {
    0%, 100% {
      box-shadow: 0 10px 40px rgba(16, 185, 129, 0.4);
    }
    50% {
      box-shadow: 0 10px 60px rgba(16, 185, 129, 0.6);
    }
  }
  
  .button-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    height: 100%;
    position: relative;
    z-index: 1;
  }
  
  .pulse-ring {
    position: absolute;
    width: 100%;
    height: 100%;
    border-radius: 50%;
    border: 2px solid rgba(255, 255, 255, 0.3);
    opacity: 0;
  }
  
  .assistant-button.active .pulse-ring {
    animation: ring-pulse 2s infinite;
  }
  
  @keyframes ring-pulse {
    0% {
      transform: scale(0.8);
      opacity: 1;
    }
    100% {
      transform: scale(1.2);
      opacity: 0;
    }
  }
  
  .mic-icon {
    width: 64px;
    height: 64px;
  }
  
  .button-text {
    font-size: 1.5rem;
    font-weight: 600;
  }
  
  .button-subtext {
    font-size: 0.9rem;
    opacity: 0.8;
  }
  
  .status-info {
    text-align: center;
  }
  
  .status-info h2 {
    font-size: 2rem;
    margin-bottom: 0.5rem;
    color: var(--text-primary);
  }
  
  .status-info p {
    font-size: 1.1rem;
    color: var(--text-secondary);
    margin-bottom: 1.5rem;
  }
  
  .status-indicator {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    padding: 0.75rem 1.5rem;
    background: var(--bg-secondary);
    border-radius: 50px;
    font-size: 0.95rem;
    color: var(--text-secondary);
  }
  
  .status-indicator.active {
    background: rgba(16, 185, 129, 0.1);
    color: #10b981;
  }
  
  .dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #10b981;
    animation: blink 1.5s infinite;
  }
  
  .dot.inactive {
    background: var(--text-secondary);
    animation: none;
  }
  
  @keyframes blink {
    0%, 100% {
      opacity: 1;
    }
    50% {
      opacity: 0.5;
    }
  }
</style>
