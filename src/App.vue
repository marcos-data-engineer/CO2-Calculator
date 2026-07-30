<script setup>
const highlights = [
  { title: 'Travel insights', text: 'Compare routes and better understand your impact.' },
  { title: 'Smarter choices', text: 'Plan more sustainable journeys with confidence.' },
  { title: 'Actionable results', text: 'Turn data into meaningful climate-conscious decisions.' }
];
</script>

<template>
  <div class="app-shell">
    <header class="hero-section">
      <div class="container py-5">
        <div class="row align-items-center g-4">
          <div class="col-lg-7">
            <p class="eyebrow">CO₂ footprint calculator</p>
            <h1>Carbon Compass</h1>
            <p class="lead">
              Measure your travel footprint and turn every journey into a smarter, greener choice.
            </p>
            <div class="d-flex flex-wrap gap-3 mt-4">
              <button class="btn btn-light btn-lg">Explore the dashboard</button>
              <button class="btn btn-outline-light btn-lg">See how it works</button>
            </div>
          </div>
          <div class="col-lg-5">
            <div class="card glass-card p-4">
              <h2 class="h5 mb-3">Your next trip</h2>
              <div class="mb-3">
                <label class="form-label">Origin</label>
                <input class="form-control" placeholder="Lisbon" />
              </div>
              <div class="mb-3">
                <label class="form-label">Destination</label>
                <input class="form-control" placeholder="Porto" />
              </div>
              <div class="mb-3">
                <label class="form-label">Mode</label>
                <select class="form-select">
                  <option>Train</option>
                  <option>Car</option>
                  <option>Flight</option>
                  <option>Bike</option>
                </select>
              </div>
              <button class="btn btn-primary w-100">Calculate footprint</button>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main class="container py-5">
      <div class="row g-4">
        <div class="col-md-4" v-for="item in highlights" :key="item.title">
          <div class="card h-100 shadow-sm border-0">
            <div class="card-body">
              <h3 class="h5">{{ item.title }}</h3>
              <p class="text-muted mb-0">{{ item.text }}</p>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>
