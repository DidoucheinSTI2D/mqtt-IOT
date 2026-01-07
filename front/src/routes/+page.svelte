<script>
  import { onMount, onDestroy } from 'svelte';

  let ws = $state(null);
  let devices = $state(new Map());
  let selectedDevice = $state(null);

  const locations = {
    'esp32-01': 'Paris',
    'esp32-02': 'Lyon',
    'esp32-03': 'Marseille',
    'esp32-04': 'Toulouse',
    'esp32-05': 'Bordeaux',
    'esp32-06': 'Nice',
    'esp32-07': 'Nantes'
  };

  function connectWebSocket() {
    ws = new WebSocket('ws://localhost:8080');
    
    ws.onopen = () => {
      console.log('Connecté au WebSocket');
    };
    
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      const topicParts = data.topic.split('/');
      const deviceId = topicParts[1];
      
      // Ignorer les devices qui ne sont pas dans la liste des locations
      if (!locations[deviceId]) {
        return;
      }
      
      if (data.topic.includes('telemetry')) {
        const payload = JSON.parse(data.payload);
        const deviceData = {
          deviceId,
          location: locations[deviceId],
          temperature: payload.tempC,
          humidity: payload.humPct,
          battery: payload.batteryPct,
          lastUpdate: new Date()
        };
        
        devices.set(deviceId, deviceData);
        devices = new Map(devices);
        
        if (selectedDevice && selectedDevice.deviceId === deviceId) {
          selectedDevice = deviceData;
        }
      }
    };
    
    ws.onerror = (error) => {
      console.error('Erreur WebSocket:', error);
    };
    
    ws.onclose = () => {
      console.log('Déconnecté, reconnexion...');
      setTimeout(connectWebSocket, 3000);
    };
  }

  function isOnline(device) {
    if (!device.lastUpdate) return false;
    const diff = Date.now() - device.lastUpdate.getTime();
    return diff < 60000;
  }

  function selectDevice(device) {
    selectedDevice = device;
  }

  onMount(() => {
    connectWebSocket();
  });

  onDestroy(() => {
    if (ws) ws.close();
  });

  let devicesArray = $derived(Array.from(devices.values()));
</script>

<div class="app">
  <header class="header">
    <div class="header-content">
      <h1>☁️ MeteoStation</h1>
      <p>Surveillance météo en temps réel</p>
    </div>
  </header>

  {#if selectedDevice}
    <div class="featured">
      <div class="featured-content">
        <div class="featured-header">
          <h2>{selectedDevice.location}</h2>
          <span class="status-badge" class:online={isOnline(selectedDevice)}>
            {isOnline(selectedDevice) ? 'En ligne' : 'Hors ligne'}
          </span>
        </div>
        
        <div class="featured-metrics">
          <div class="big-metric">
            <div class="metric-icon">🌡️</div>
            <div class="metric-content">
              <span class="metric-value">{selectedDevice.temperature?.toFixed(1)}°C</span>
              <span class="metric-label">Température</span>
            </div>
          </div>
          
          <div class="big-metric">
            <div class="metric-icon">💧</div>
            <div class="metric-content">
              <span class="metric-value">{selectedDevice.humidity?.toFixed(1)}%</span>
              <span class="metric-label">Humidité</span>
            </div>
          </div>
          
          <div class="big-metric">
            <div class="metric-icon">🔋</div>
            <div class="metric-content">
              <span class="metric-value">{selectedDevice.battery}%</span>
              <span class="metric-label">Batterie</span>
            </div>
          </div>
        </div>
        
        <button class="close-btn" onclick={() => selectedDevice = null}>Fermer</button>
      </div>
    </div>
  {/if}

  <div class="container">
    <h3 class="section-title">Toutes les stations</h3>
    
    <div class="stations">
      {#each devicesArray as device}
        <button class="station" class:offline={!isOnline(device)} onclick={() => selectDevice(device)}>
          <div class="station-header">
            <h3>{device.location}</h3>
            <span class="status-dot" class:online={isOnline(device)}></span>
          </div>
          
          <div class="station-data">
            <div class="data-item">
              <span class="icon">🌡️</span>
              <div>
                <div class="data-label">Température</div>
                <div class="data-value">{device.temperature?.toFixed(1)}°C</div>
              </div>
            </div>
            
            <div class="data-item">
              <span class="icon">💧</span>
              <div>
                <div class="data-label">Humidité</div>
                <div class="data-value">{device.humidity?.toFixed(1)}%</div>
              </div>
            </div>
            
            <div class="data-item">
              <span class="icon">🔋</span>
              <div>
                <div class="data-label">Batterie</div>
                <div class="data-value">{device.battery}%</div>
              </div>
            </div>
          </div>
          
          <div class="station-footer">
            <small>Mis à jour : {device.lastUpdate?.toLocaleTimeString('fr-FR')}</small>
          </div>
        </button>
      {:else}
        <div class="loading">
          <div class="spinner"></div>
          <p>En attente des données...</p>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  * {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    padding: 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    min-height: 100vh;
  }

  .app {
    min-height: 100vh;
  }

  .header {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
    padding: 30px 20px;
    text-align: center;
    color: white;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  }

  .header-content h1 {
    margin: 0;
    font-size: 3rem;
    font-weight: 700;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
  }

  .header-content p {
    margin: 10px 0 0;
    font-size: 1.2rem;
    opacity: 0.9;
  }

  .featured {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    padding: 40px 20px;
    margin-bottom: 20px;
  }

  .featured-content {
    max-width: 1000px;
    margin: 0 auto;
    background: white;
    border-radius: 20px;
    padding: 40px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  }

  .featured-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 40px;
  }

  .featured-header h2 {
    margin: 0;
    font-size: 2.5rem;
    color: #2c3e50;
  }

  .status-badge {
    padding: 8px 20px;
    border-radius: 20px;
    background: #e74c3c;
    color: white;
    font-weight: 600;
    font-size: 0.9rem;
  }

  .status-badge.online {
    background: #2ecc71;
  }

  .featured-metrics {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 30px;
    margin-bottom: 30px;
  }

  .big-metric {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 25px;
    background: #f8f9fa;
    border-radius: 15px;
  }

  .metric-icon {
    font-size: 3rem;
  }

  .metric-content {
    display: flex;
    flex-direction: column;
  }

  .metric-value {
    font-size: 2rem;
    font-weight: 700;
    color: #2c3e50;
  }

  .metric-label {
    font-size: 0.9rem;
    color: #7f8c8d;
    margin-top: 5px;
  }

  .close-btn {
    width: 100%;
    padding: 15px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.3s;
  }

  .close-btn:hover {
    background: #5568d3;
  }

  .container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 40px 20px;
  }

  .section-title {
    color: white;
    font-size: 1.8rem;
    margin-bottom: 30px;
    text-align: center;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
  }

  .stations {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 25px;
  }

  .station {
    background: white;
    border: none;
    border-radius: 15px;
    padding: 25px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
    cursor: pointer;
    text-align: left;
    width: 100%;
  }

  .station:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  }

  .station.offline {
    opacity: 0.6;
  }

  .station-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
    padding-bottom: 15px;
    border-bottom: 2px solid #ecf0f1;
  }

  .station-header h3 {
    margin: 0;
    color: #2c3e50;
    font-size: 1.4rem;
  }

  .status-dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: #e74c3c;
  }

  .status-dot.online {
    background: #2ecc71;
    box-shadow: 0 0 8px rgba(46, 204, 113, 0.5);
  }

  .station-data {
    display: flex;
    flex-direction: column;
    gap: 15px;
  }

  .data-item {
    display: flex;
    align-items: center;
    gap: 15px;
    padding: 12px;
    background: #f8f9fa;
    border-radius: 10px;
  }

  .icon {
    font-size: 1.5rem;
  }

  .data-label {
    font-size: 0.85rem;
    color: #7f8c8d;
  }

  .data-value {
    font-size: 1.1rem;
    font-weight: 600;
    color: #2c3e50;
  }

  .station-footer {
    margin-top: 15px;
    padding-top: 15px;
    border-top: 1px solid #ecf0f1;
    text-align: center;
    color: #95a5a6;
    font-size: 0.85rem;
  }

  .loading {
    grid-column: 1 / -1;
    text-align: center;
    padding: 60px 20px;
    color: white;
  }

  .loading p {
    margin-top: 20px;
    font-size: 1.2rem;
  }

  .spinner {
    width: 50px;
    height: 50px;
    border: 4px solid rgba(255, 255, 255, 0.3);
    border-top-color: white;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin: 0 auto;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  @media (max-width: 768px) {
    .header-content h1 {
      font-size: 2rem;
    }

    .featured-content {
      padding: 25px;
    }

    .featured-header h2 {
      font-size: 1.8rem;
    }

    .featured-metrics {
      grid-template-columns: 1fr;
    }

    .stations {
      grid-template-columns: 1fr;
    }
  }
</style>
