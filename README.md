<h1 align="center">
  <a href="#"> Tethered GeoDrone X4L as an Aerial LoRa/5G Base Station for Forestry Vehicle </a>
</h1>

<p align="center">
  <a href="https://github.com/MauroDeBruyn/">
    <img alt="MauroDeBruyn - tetheredDrone" src="https://img.shields.io/static/v1?label=MauroDeBruyn&message=tetheredDrone&color=purple&logo=github"></a>
  </a>

  <img alt="Stars" src="https://img.shields.io/github/stars/MauroDeBruyn/tetheredDrone?style=social">
  
  <a href="https://github.com/MauroDeBruyn/tetheredDrone">
    <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/MauroDeBruyn/tetheredDrone">
  </a>
</p>

![Project Banner](./resources/media/banner2.png)

<h4 align="center"> 
   Status: 🚧 Work In Progress
</h4>

<p align="center">
 <a href="#about">About</a> •
 <a href="#technical-approach">Technical Approach</a> • 
 <a href="#installation">Installation</a> •
 <a href="#roadmap">Roadmap</a> • 
 <a href="#research-questions">Research Questions</a> • 
 <a href="#documentation">Documentation</a> •
 <a href="#contributors">Contributors</a>
</p>

---

## 🧭 About <a name="about"></a>
_This project upgrades the GeoDrone X4L into a tethered aerial communication node. A cable supplies continuous power, and an optical fiber link connects the drone to a ground base station. This removes the flight-time limit of battery-powered drones and gives a stable, high-bandwidth backhaul connection._

_While airborne, the drone acts as a LoRa/5G base station. It provides wireless coverage for forestry devices, such as environmental sensors, in areas where terrestrial networks are unavailable or unreliable._

_The project was developed as part of a bachelor thesis. It addresses two common problems in remote forest monitoring: limited drone endurance and poor network coverage. The solution is aimed at forestry professionals, researchers and network engineers who need a temporary and flexible connectivity solution in remote environments._  


---

## 🚀 Technical Approach <a name="technical-approach"></a>
- ✨ **Drone assessment** — _Inspect the crash damage and list which parts of the GeoDrone X4L can be reused._
- 🧩 **Open-source flight control** — _Investigate if the old proprietary flight controller can be replaced by an open-source one._
- ⚙️ **Power distribution** — _Develop the electronics that share the tether power with all on-board systems._
- 📱 **Base-station integration** — _Mount the networking and radio equipment on the drone to make it an airborne base station._
- 🌡️ **Arctic testing** — _Test and document how cold weather affects the drone, the tether and the network._
- 📡 **LoRa and 5G research** — _Compare both options for range and reliability to connect forestry vehicles._
- 🔋 **Tethered power and optical link** — _Supply continuous power and a two-way data link (fibre optic) through one cable._
- 🛠️ **Testing and documentation** — _Test each part and the full prototype, then publish results and recommendations on GitHub._

---

## 🛠️ Installation <a name="installation"></a>

```bash
# Clone this repository
git clone https://github.com/MauroDeBruyn/REPO-NAME.git

# Navigate into the project folder
cd REPO-NAME

# Install dependencies
# Example for npm, flutter, python, etc.
npm install
# or
flutter pub get
# or
pip install -r requirements.txt

# Run the app
npm start
# or
flutter run
# or
python app.py
```

---

## 🗺️ Roadmap <a name="roadmap"></a>
- ✅ **Completed**
   - _Repairing damage from previous crash_
   - _Measuring maximum current in first test flight_

- 🔄 **Ongoing**
   - _Ordering parts_
   - _Selecting ACDC & DCDC converters based on voltage drop_

- 🚀 **Future**
   - _Building ground base station_
   - _Creating network monitorring_
   - _Installing tether cable_
   - _Modifying drone for payload_

---

## ⚙️ Research Questions <a name="research-questions"></a>
- **Main :** _To what extent does a tether-powered aerial LoRa/5G base station increase the coverage area of a forestry research area?_
- **Sub 1 :** _What is the influence of the 5G module on the reliability of the connection between the UAS and its remote controller?_
- **Sub 2 :** _To what extent can the existing electronics of the UAS be upcycled to operate with an open source flight controller?_

---

## 📚 Documentation <a name="documentation"></a>
- See [Application Note](./resources/docs/application_note.md) for technical details.
- System architecture, hardware specs, and YAML setup guides are available in the `/hardware` directory.

---

## 👥 Contributors <a name="contributors"></a>

- **Mauro De Bruyn** – Author / Student – [GitHub](https://github.com/MauroDeBruyn)  

