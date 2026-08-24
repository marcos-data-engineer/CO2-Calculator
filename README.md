<div align="center">

# 🌱 EcoTrack (CO2 Calculator)

[![Vue.js](https://img.shields.io/badge/Vue.js-3.3%2B-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0%2B-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![OSRM & Nominatim](https://img.shields.io/badge/APIs-OpenStreetMap-339933?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

*Uma aplicação web moderna, reativa e interativa desenvolvida em Vue.js para calcular e comparar o impacto ambiental e a pegada de carbono de trajetos rodoviários em tempo real.*

</div>

---

## 📋 Sobre o Projeto

O **EcoTrack** é uma ferramenta interativa projetada para ajudar usuários a estimarem as emissões de dióxido de carbono equivalente ($\text{CO}_2\text{e}$) com base em viagens de ponto a ponto. Através da inserção de endereços de origem e destino, o aplicativo consulta serviços de rotas geográficas abertas, calcula a distância real percorrida em quilômetros e compara o impacto ambiental entre diferentes modalidades de transporte (a pé, bicicleta, transporte público, carro particular, motocicleta e avião).

---

## ✨ Funcionalidades Principais

* 🌍 **Busca e Cálculo de Rotas por API:** Insira o ponto de origem e de destino para obter automaticamente a distância rodoviária real.
* 📊 **Pegada de Carbono Multimodal:** Análise comparativa do impacto em tempo real para 6 modalidades de transporte diferentes, com barras de progresso proporcionais.
* 🌿 **Destaque Ecológico:** Identificação automática da opção de transporte mais sustentável para o trajeto.
* 📉 **Métrica de Sustentabilidade Dinâmica:** Banner inferior interativo que calcula o volume exato de $\text{CO}_2$ evitado e o percentual de redução ao optar pelo transporte coletivo em relação ao carro particular.
* 🎨 **Design Sustentável:** Interface limpa e responsiva utilizando um sistema de cores focado em tons floresta e menta.

---

## 🗺️ Como Funciona a Integração de APIs

O EcoTrack utiliza um ecossistema de APIs abertas baseadas no **OpenStreetMap** para automatizar o cálculo das distâncias:

1. **Nominatim (OpenStreetMap Search API):** 
   * Responsável pela geocodificação. Quando você digita a origem e o destino, a aplicação realiza requisições para traduzir os nomes dos locais em coordenadas geográficas reais de latitude e longitude.
2. **OSRM (Open Source Routing Machine):** 
   * Utilizando as coordenadas obtidas pelo Nominatim, a API de roteamento do OSRM (`router.project-osrm.org`) calcula o trajeto rodoviário de carro e retorna a distância exata em metros, convertida dinamicamente para quilômetros na interface.

---

## 🛠️ Tecnologias Utilizadas

* **[Vue.js 3](https://vuejs.org/)** (Composition API / `<script setup>`) - Framework progressivo para interfaces reativas.
* **[Vite](https://vitejs.dev/)** - Ferramenta de build ultrarrápida para desenvolvimento frontend.
* **Nominatim & OSRM APIs** - Serviços abertos de geolocalização e roteamento.
* **CSS Moderno / Grid & Flexbox** - Estilização limpa, responsiva e adaptável.

---

## 🚀 Como Executar o Projeto Localmente

Siga os passos abaixo para configurar e executar o projeto no seu ambiente de desenvolvimento (testado em distribuições Linux como **Fedora Workstation**):

### Pré-requisitos
Certifique-se de ter o [Node.js](https://nodejs.org/) e o gerenciador de pacotes `npm` instalados em sua máquina.

No **Fedora Workstation**, você pode instalar rapidamente via DNF:
```bash
sudo dnf install nodejs npm
Instalação
Clone este repositório ou acesse a pasta do projeto:

Bash
cd CO2-Calculator
Instale as dependências do projeto:

Bash
npm install
Inicie o servidor de desenvolvimento:

Bash
npm run dev
Abra o navegador e acesse o endereço local fornecido pelo Vite (geralmente http://localhost:5173).

📦 Build para Produção
Para gerar os arquivos otimizados para produção, execute:

Bash
npm run build
🤝 Contribuindo
Contribuições são sempre bem-vindas! Sinta-se à vontade para abrir uma issue ou enviar um pull request com melhorias, novas categorias de cálculo ou correções.

Faça um Fork do projeto (https://github.com/marcos-data-engineer/CO2-Calculator/fork)

Crie uma Branch para sua Feature (git checkout -b feature/NovaFuncionalidade)

Faça o Commit das alterações (git commit -m 'Adiciona nova funcionalidade')

Faça o Push para a Branch (git push origin feature/NovaFuncionalidade)

Abra um Pull Request

📄 Licença
Este projeto está sob a licença MIT.