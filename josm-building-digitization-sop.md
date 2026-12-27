# Standard Operating Procedure: Building Digitization in JOSM

This Standard Operating Procedure (SOP) explains how to install, configure, and use **JOSM (Java OpenStreetMap Editor)** to digitize buildings during humanitarian mapathons.

## 1. How to Install JOSM

Before installing JOSM, you need to create an account on OpenStreetMap.

1. Go to [OpenStreetMap](https://www.openstreetmap.org/)
2. Click **Sign up** and fill in the form
3. Click **Sign Up** and validate your account via the confirmation email
4. Go to [Download - JOSM](https://josm.openstreetmap.de/)
5. Scroll to the table and choose the appropriate version:
   * Windows: `josm-setup.exe` (A)
   * Apple macOS: `JOSM macOS .zip package` (B)

<img src="./assets/josm-download-table.png" alt="JOSM download table" width="600"><br>
<sub><i>Figure 1: The version number shown in the screenshot (for example, tested 19700) may vary as newer updates are released.</i></sub>

## 2. How to Configure JOSM

1. Open JOSM
2. Go to **Edit** and choose **Preferences**
3. Select the tab **OSM Server** and configure the following options:
   * `Use the default OSM URL (https://api.openstreetmap.org/api)` (C)
   * `Use OAuth 2.0` (D)
   * `Save to preferences` (E)
   * `Use OAuth for all requests to https://api.openstreetmap.org/api` (F)
   * Click **New Access Token** (G) and sign in on OpenStreetMap
  
    <img src="./assets/josm-download-preferences-OSMServer.png" alt="JOSM OSM Server preferences" width="450"><br>
   <sub><i>Figure 2: OSM Server connection settings and OAuth 2.0 authentication options.</i></sub>
   * Click **OK**
 4. Select the tab **Map Paint Styles**
 