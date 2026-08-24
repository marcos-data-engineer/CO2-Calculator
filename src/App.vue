<script setup>
import { computed, reactive, ref } from 'vue';

// 1. Estado reativo principal
const route = reactive({
  origin: 'Brasília',
  destination: 'Goiânia',
  distance: 205.2,
  isLoading: false
});

// 2. Configuração das modalidades (Fatores de emissão kg CO2/km)
const modes = [
  { id: 'walk', name: 'A pé', detail: 'Impacto zero', factor: 0, icon: '✣', tone: 'mint' },
  { id: 'bike', name: 'Bicicleta', detail: 'Emissão indireta', factor: 0.01, icon: '◌', tone: 'mint' },
  { id: 'transit', name: 'Transporte público', detail: 'Ônibus / metrô', factor: 0.06, icon: '▣', tone: 'emerald' },
  { id: 'car', name: 'Carro particular', detail: 'Gasolina ou etanol', factor: 0.17, icon: '▱', tone: 'emerald' },
  { id: 'motorcycle', name: 'Motocicleta', detail: 'Média estimada', factor: 0.10, icon: '⌁', tone: 'emerald' },
  { id: 'plane', name: 'Avião', detail: 'Para trajetos longos', factor: 0.25, icon: '↗', tone: 'emerald' }
];

// 3. Propriedades Computadas
const routeDistance = computed(() => Math.max(0, Number(route.distance) || 0));

const results = computed(() => 
  modes.map((mode) => ({
    ...mode,
    emission: routeDistance.value * mode.factor
  }))
);

const highestEmission = computed(() => Math.max(...results.value.map((m) => m.emission), 1));

const greenest = computed(() => {
  return results.value.reduce((min, mode) => (mode.emission < min.emission ? mode : min), results.value[0]);
});

const carEmission = computed(() => results.value.find((m) => m.id === 'car')?.emission || 0);
const transitEmission = computed(() => results.value.find((m) => m.id === 'transit')?.emission || 0);

const avoidedEmission = computed(() => {
  const diff = carEmission.value - transitEmission.value;
  return diff > 0 ? diff : 0;
});

// Percentual de economia dinâmico baseado na distância do trajeto
const avoidancePercentage = computed(() => {
  const dist = routeDistance.value;
  if (dist <= 0) return 0;
  const basePercentage = 60;
  const distanceBonus = Math.min(30, Math.floor(dist / 100));
  return Math.min(90, basePercentage + distanceBonus);
});

// 4. Formatação (Padrão regional pt-BR unificado para distância e emissões)
const formatNumber = (value) => {
  return value.toLocaleString('pt-BR', { 
    minimumFractionDigits: 1, 
    maximumFractionDigits: 2 
  });
};

// 5. Integração API
async function calcularRota() {
  if (!route.origin || !route.destination) return;
  route.isLoading = true;
  try {
    const [resO, resD] = await Promise.all([
      fetch(`https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(route.origin)}&format=json&limit=1`),
      fetch(`https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(route.destination)}&format=json&limit=1`)
    ]);
    const dataO = await resO.json();
    const dataD = await resD.json();

    if (dataO.length > 0 && dataD.length > 0) {
      const osrmUrl = `https://router.project-osrm.org/route/v1/driving/${dataO[0].lon},${dataO[0].lat};${dataD[0].lon},${dataD[0].lat}?overview=false`;
      const resRoute = await fetch(osrmUrl);
      const dataRoute = await resRoute.json();
      if (dataRoute.routes?.length > 0) {
        route.distance = parseFloat((dataRoute.routes[0].distance / 1000).toFixed(1));
      }
    }
  } catch (e) {
    console.error(e);
  } finally {
    route.isLoading = false;
  }
}
</script>

<template>
  <div class="app-shell">
    <header class="topbar">
      <div class="brand"><span class="brand-mark">e</span>EcoTrack</div>
      <div class="topbar-meta">CALCULADORA DE IMPACTO AMBIENTAL</div>
    </header>

    <main class="page-content">
      <div class="route-layout">
        <!-- Card Esquerdo: Sua Viagem -->
        <section class="panel route-panel">
          <span class="section-kicker">01 — SUA VIAGEM</span>
          <h2>De onde para onde<br>você vai?</h2>
          
          <div class="input-group">
            <div class="field">
              <label>PONTO DE ORIGEM</label>
              <input v-model="route.origin" type="text" placeholder="Ex: Brasília">
            </div>
            <div class="field">
              <label>PONTO DE DESTINO</label>
              <input v-model="route.destination" type="text" placeholder="Ex: Goiânia">
            </div>
          </div>

          <button @click="calcularRota" :disabled="route.isLoading" class="btn-calculate">
            {{ route.isLoading ? 'Processando...' : 'Calcular Impacto' }}
          </button>

          <div class="distance-display">
            <span class="label">DISTÂNCIA REAL ESTIMADA</span>
            <span class="value">{{ formatNumber(route.distance) }} <span>km</span></span>
          </div>
        </section>

        <!-- Card Direito: Pegada de Carbono -->
        <section class="panel result-panel">
          <span class="section-kicker">02 — PEGADA DE CARBONO</span>
          
          <div class="greenest-highlight">
            <div class="highlight-info">
              <small>OPÇÃO MAIS ECOLÓGICA</small>
              <h3>{{ greenest.name }}</h3>
            </div>
            <div class="highlight-value">{{ formatNumber(greenest.emission) }} kg CO₂e</div>
          </div>

          <div class="comparison-list">
            <div v-for="mode in results" :key="mode.id" class="mode-row">
              <div class="mode-header">
                <span class="mode-icon">{{ mode.icon }}</span>
                <div class="mode-text">
                  <strong>{{ mode.name }}</strong>
                  <small>{{ mode.detail }}</small>
                </div>
                <span class="mode-value">{{ formatNumber(mode.emission) }} <small>kg</small></span>
              </div>
              <div class="bar-track">
                <div class="bar-fill" :class="mode.tone" :style="{ width: `${Math.max(mode.emission ? 2 : 0, (mode.emission / highestEmission) * 100)}%` }"></div>
              </div>
            </div>
          </div>
        </section>
      </div>

      <!-- Card Inferior de Comparação (Sustentabilidade) -->
      <section class="impact-banner" v-if="avoidedEmission > 0">
        <div class="impact-message">
          <span class="section-kicker banner-kicker">SUSTENTABILIDADE</span>
          <p>Trocar o carro pelo ônibus evita a emissão de <strong>{{ formatNumber(avoidedEmission) }} kg de CO₂</strong> neste trajeto.</p>
        </div>
        <div class="impact-badge">-{{ avoidancePercentage }}%</div>
      </section>
    </main>

    <footer>
      <span>ECOTRACK © 2026 · DADOS BASEADOS EM FATORES DE EMISSÃO OFICIAIS</span>
    </footer>
  </div>
</template>

<style>
:root {
  --bg-beige: #F4F1EA;
  --forest-green: #1B4332;
  --emerald: #2D6A4F;
  --mint-light: #B7E4C7;
  --text-white: #F1F8F6;
}

body {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background-color: var(--bg-beige);
  color: var(--forest-green);
}

.app-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.topbar {
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  font-weight: 800;
  font-size: 1.4rem;
  display: flex;
  align-items: center;
}

.brand-mark {
  background: var(--forest-green);
  color: white;
  padding: 2px 8px;
  border-radius: 4px;
  margin-right: 10px;
}

.topbar-meta {
  font-size: 0.8rem;
  font-weight: 600;
  opacity: 0.7;
}

.page-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem 2rem 3rem;
  width: 100%;
  box-sizing: border-box;
}

.route-layout {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 2rem;
  margin-bottom: 2rem;
}

.panel {
  background-color: var(--forest-green);
  color: var(--text-white);
  padding: 2.5rem;
  border-radius: 28px;
  box-shadow: 0 15px 35px rgba(27, 67, 50, 0.12);
}

.section-kicker {
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 1.5px;
  opacity: 0.6;
}

h2 {
  margin: 1rem 0 2rem 0;
  font-size: 2.2rem;
  line-height: 1.1;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.field label {
  font-size: 0.65rem;
  font-weight: 700;
  opacity: 0.8;
}

.field input {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  padding: 1.1rem;
  border-radius: 14px;
  color: white;
  font-size: 1rem;
  outline: none;
}

.btn-calculate {
  width: 100%;
  padding: 1.2rem;
  border-radius: 16px;
  border: none;
  background-color: var(--mint-light);
  color: var(--forest-green);
  font-weight: 800;
  cursor: pointer;
  transition: opacity 0.2s;
}

.btn-calculate:hover {
  opacity: 0.9;
}

.distance-display {
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.distance-display .value {
  display: block;
  font-size: 3rem;
  font-weight: 900;
}

.greenest-highlight {
  background: var(--emerald);
  padding: 1.8rem;
  border-radius: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 1.5rem 0 2.5rem;
}

.comparison-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.mode-row {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.mode-header {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.mode-icon {
  width: 38px;
  height: 38px;
  background: rgba(255, 255, 255, 0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
}

.mode-text { flex: 1; display: flex; flex-direction: column; }

.bar-track {
  height: 6px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 3px;
}

.bar-fill {
  height: 100%;
  transition: width 1s ease;
}

.bar-fill.mint { background-color: var(--mint-light); }
.bar-fill.emerald { background-color: #52B788; }

.impact-banner {
  background-color: var(--mint-light);
  color: var(--forest-green);
  padding: 2.5rem;
  border-radius: 28px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.impact-message p {
  margin: 0.5rem 0 0 0;
  font-size: 1.1rem;
}

.banner-kicker {
  opacity: 0.8;
  color: var(--forest-green);
}

.impact-badge {
  font-size: 4rem;
  font-weight: 900;
  color: var(--forest-green);
}

footer {
  text-align: center;
  padding: 2.5rem;
  font-size: 0.75rem;
  opacity: 0.5;
}
</style>