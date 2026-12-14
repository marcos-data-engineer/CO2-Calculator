<div align="center">

# 🌱 EcoTrack (CO2 Calculator)

[![Vue.js](https://img.shields.io/badge/Vue.js-3.3%2B-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0%2B-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![OSRM & Nominatim](https://img.shields.io/badge/APIs-OpenStreetMap-339933?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

*A modern, reactive Vue.js web application to calculate and compare the environmental impact and carbon footprint of road trips in real time.*

</div>

---

## 📋 About the Project

**EcoTrack** is an interactive tool designed to help users estimate carbon dioxide equivalent ($\text{CO}_2\text{e}$) emissions for point-to-point trips. By entering origin and destination addresses, the app queries open geographic routing APIs, calculates the real road distance in kilometers, and compares environmental impact across 6 transport modes (walking, bike, public transit, private car, motorcycle, and plane).

---

## ✨ Key Features

* 🌍 **API-Powered Route Search & Distance Calculation:** Enter origin and destination to automatically compute real driving distance.
* 📊 **Multimodal Carbon Footprint:** Real-time comparative analysis across 6 transport modes with proportional progress bars.
* 🌿 **Eco Choice Highlight:** Automatically flags the most sustainable transport option for the route.
* 📉 **Dynamic Sustainability Metric:** Interactive summary banner showing exact $\text{CO}_2$ saved and percentage reduction when choosing public transit over a private car.
* 🎨 **Clean ESG-Focused UI:** Responsive layout styled with forest and mint color palettes.

---

## 🗺️ How the API Integration Works

EcoTrack uses open **OpenStreetMap** APIs to automate route distance calculations:

1. **Nominatim (OpenStreetMap Search API):** Geocodes origin and destination names into real latitude and longitude coordinates.
2. **OSRM (Open Source Routing Machine):** Uses the coordinates from `router.project-osrm.org` to compute the road route and exact distance in meters, converted dynamically to kilometers.

---

## 🛠️ Tech Stack

* **[Vue.js 3](https://vuejs.org/)** (Composition API / `<script setup>`)
* **[Vite](https://vitejs.dev/)**
* **Nominatim & OSRM APIs**
* **Modern CSS (Grid & Flexbox)**

---

## 🚀 Running Locally

### Prerequisites
Install [Node.js](https://nodejs.org/) and `npm` (on **Fedora Workstation**: `sudo dnf install nodejs npm`).

### Setup & Development Server
```bash
cd CO2-Calculator
npm install
npm run dev
```
Open the local URL shown by Vite (usually `http://localhost:5173`).

### 📦 Production Build
```bash
npm run build
```

---

## 🤝 Contributing

Contributions are welcome! Fork the repo, create a feature branch, commit your changes, and open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.
