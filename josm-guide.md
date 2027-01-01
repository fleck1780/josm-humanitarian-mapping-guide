# Getting Started with JOSM

A step-by-step guide for beginners to install, configure, and use **JOSM (Java OpenStreetMap Editor)** for humanitarian mapathons.

## 1. How to Install JOSM

Before installing JOSM, you need to create an account on OpenStreetMap.

1. Go to [OpenStreetMap](https://www.openstreetmap.org/)
2. Click **Sign Up** and fill in the form
3. Click **Sign Up** and validate your account via the confirmation email
4. Go to [Download - JOSM](https://josm.openstreetmap.de/)
5. Scroll to the table and select the appropriate version:
   * Windows: `josm-setup.exe` (A)
   * Apple macOS: `JOSM macOS .zip package` (B)

<p align="center">
<img src="./assets/josm-download-table.png" alt="JOSM download table" width="600"><br>
<sub><i>Figure 1: The version number shown in the screenshot (for example, tested 19700) may vary after new updates.</i></sub>
</p>

## 2. How to Configure JOSM

1. Open JOSM
2. Go to **Edit** and **Preferences**

### 2.1 Connect Your OSM Account
1. Select the tab **OSM Server** and configure the following options:
   * `Use the default OSM URL (https://api.openstreetmap.org/api)` (C)
   * `Use OAuth 2.0` (D)
   * `Save to preferences` (E)
   * `Use OAuth for all requests to https://api.openstreetmap.org/api` (F)
   * Click **New Access Token** (G) and sign in on OpenStreetMap
  
   <p align="center">
    <img src="./assets/josm-download-preferences-OSMServer.png" alt="JOSM OSM Server preferences" width="450"><br>
   <sub><i>Figure 2: OSM Server connection settings and OAuth 2.0 authentication options.</i></sub>
   </p>

   * Click **OK**
  
  ### 2.2 Set Up Map Paint Styles

1. Select the tab **Map Paint Styles**
2. Type `mis` in (H)
3. Select `Missing Maps / Youth Mappers Validators Checks`
4. Click on the arrow (I)
   
   <p align="center">
   <img src="./assets/josm-download-preferences-MapPaintStyles2.png" alt="Map Paint Styles configuration in JOSM" width="350"><br>
   <sub><i>Figure 3: Map Paint Styles selection in JOSM preferences.</i></sub>
   </p>
5. Click **OK**

 ### 2.3 Install Essential Plugins
1. Select the tab **Plugins**
2. Go to **All** and type `buildings_` in (J)
3. Select `buildings_tools`
4. Type `mapa` in (J)
5. Select `mapathoner`
6. Type `mark` in (J)
7. Select `markseen`
8. Type `utilsp` in (J)
9.  Select `utilsplugin2`
10. Click **Download**
11. Go to **Installed** and check the plugins
  
  <p align="center">
  <img src="./assets/josm-download-preferences-Plugins.png" alt="Map Paint Styles configuration in JOSM" width="350"><br>
  <sub><i>Figure 4: Plugins selection in JOSM preferences.</i></sub>
   </p>

12. Click **OK**

### 2.4 Enable Remote Control
1. Select the tab **Remote Control**
2. Select `Enable remote control`
3. Click **OK**

### 2.5 Restart JOSM
1. Go to **File** and **Restart**

