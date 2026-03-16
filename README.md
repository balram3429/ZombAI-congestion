# 🚦 ZombAI-Congestion
### Chennai Traffic Intelligence Dashboard

---

```
███████╗ ██████╗ ███╗   ███╗██████╗       █████╗ ██╗
╚══███╔╝██╔═══██╗████╗ ████║██╔══██╗     ██╔══██╗██║
  ███╔╝ ██║   ██║██╔████╔██║██████╔╝     ███████║██║
 ███╔╝  ██║   ██║██║╚██╔╝██║██╔══██╗     ██╔══██║██║
███████╗╚██████╔╝██║ ╚═╝ ██║██████╔╝     ██║  ██║██║
╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚═════╝      ╚═╝  ╚═╝╚═╝
                 · POWERED BY ZOMBAI · @balram3429
```

---
**ZombAI-Congestion** is a modern **traffic intelligence dashboard** designed to analyze and visualize **urban traffic congestion in Chennai**.  
It integrates **Google Maps routing, congestion analysis, and real-time visualization tools** to help users understand traffic conditions between two locations.

The project demonstrates how **traffic analytics, routing APIs, and visualization dashboards** can be combined into a clean and interactive web interface.

---

# 🚀 Features

## 🗺 Route Search
Users can search routes using:

- **Origin input**
- **Destination input**
- **Travel mode selection**

Supported travel modes include:

- 🚗 Driving
- 🚶 Walking
- 🚴 Cycling
- 🚌 Transit

Routes are calculated using the **Google Maps Directions API**.

---

# 🚦 Traffic Congestion Analysis

The dashboard analyzes route traffic and displays **color-coded congestion levels**.

| Congestion Level | Color Indicator |
|------------------|----------------|
| Free Flow | 🟢 Green |
| Moderate Traffic | 🟡 Yellow |
| Heavy Congestion | 🔴 Red |

Each route result appears as a **visual route card** with congestion status.

---

# 🗺 Map Intelligence Layers

The application includes multiple **Google Maps overlays** for better situational awareness:

- **Traffic Layer** – displays live traffic flow
- **Transit Layer** – shows public transport routes
- **Dynamic route visualization**

These overlays provide a **realistic urban traffic view**.

---

# 📊 Traffic Statistics Panel

The dashboard includes a **live stats strip** displaying key traffic metrics:

- **Average Speed**
- **Estimated Delay**
- **Congestion Percentage**

This provides a quick summary of **route efficiency and traffic conditions**.

---

# ⚡ Quick Locality Selection

For faster route searches, the app includes **quick locality chips** for common Chennai areas.

Example neighborhoods:

- T. Nagar
- Adyar
- Velachery
- Anna Nagar
- OMR
- Tambaram

Users can quickly select locations without typing full addresses.

---

# 🧠 Use Cases

ZombAI-Congestion can be used for:

- Urban traffic visualization
- Smart city dashboards
- Transport analytics demonstrations
- Routing UI prototypes
- Traffic awareness tools

---

# 🧩 Technology Stack

| Layer | Technology |
|------|-------------|
| Map Engine | Google Maps API |
| Routing | Google Maps Directions API |
| UI | HTML5 |
| Styling | CSS3 |
| Logic | Vanilla JavaScript |

The project runs as a **lightweight standalone web application**.

---

# 📦 Project Structure
 
zombai-congestion/
│
├── congestion.html
├── README.md
└── assets/
├── styles.css
└── scripts.js


---

# ⚙️ Setup

## 1️⃣ Get a Google Maps API Key

Create a key from:

https://console.cloud.google.com/

Enable:

- **Maps JavaScript API**
- **Directions API**
- **Places API (optional)**

---

## 2️⃣ Add the API Key

Insert your API key inside the `initMap` function.

Example:

```javascript
<script async defer
src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap">
</script>
