## Index
- [1. Value Proposition](#1-value-proposition)
  - [1.1 How do smart features generate value?](#11-how-do-smart-features-generate-value)
  - [1.2 How do CAS features generate value?](#12-how-do-cas-features-generate-value)
- [2. UI/UX Rationale](#2-uiux-rationale)
  - [2.1 Colour Palette](#21-colour-palette)
  - [2.2 Fonts](#22-fonts)
  - [2.3 Icons](#23-icons)
  - [2.4 Images and Illustrations](#24-images-and-illustrations)
  - [2.5 UI Prototype](#25-ui-prototype)
- [3. Views](#3-views)

---

## 1. Value Proposition 

### 1.1 How do smart features generate value?

The smart features — real-time occupancy display, predictive availability forecasting, and dynamic desist recommendations — generate value by **reducing information asymmetry**. Currently, users make blind decisions (drive or not, wait or leave) that produce cascading inefficiencies: congestion, wasted fuel, late arrivals. Smart features convert that uncertainty into actionable probability scores, cutting average search time and letting users make informed decisions *before* they contribute to the problem. For the university, the analytics dashboard transforms raw sensor data into institutional knowledge, enabling infrastructure planning that wasn't previously possible.

### 1.2 How do CAS (Connected/Automated System) features generate value?

The CAS features — LPR-based automated entry/exit, GPS-based queue detection, and distance-triggered reservation restrictions — generate value by **eliminating manual friction points**. The current bottleneck is not just lack of information; it's that every access event requires human intervention (ID checks, manual gates, physical payment). Automating entry/exit via LPR directly attacks the congestion source rather than just warning users about it. GPS-based queue detection feeds the predictive system with live data it couldn't otherwise have, making the smart features accurate. Without CAS, smart features are predicting on stale data; without smart features, CAS is just automation with no decision support layer. The two are interdependent.

---

## 2. UI/UX Rationale
### 2.1 Colour Palette 
* **Primary Blue:** Used for main calls-to-action (buttons), active tab icons, and header branding. *Rationale:* Conveys trust, reliability, and aligns with standard iOS UI conventions for interactive elements.
* **Semantic Colors (Green, Red, Orange):** Green for available spots/success, Red for occupied spots/log out, Orange for warnings/manager tags. *Rationale:* Provides instant, universal visual feedback for status and availability without needing to read text.
* **Neutrals (White, Light Gray, Dark Gray, Black):** White/off-white backgrounds, light gray for secondary text and disabled buttons, black for primary typography. *Rationale:* Creates a clean, spacious interface with high contrast for maximum readability.

### 2.2 Fonts
* **Typeface:** Clean, modern Sans-Serif.
* **Hierarchy:** * *Bold/Large:* Screen titles, key metrics (available spots, revenue numbers).
    * *Medium:* Button labels and tab navigation.
    * *Regular/Small:* Secondary text, timestamps, and placeholders. 
* *Rationale:* Maximizes legibility at a glance, crucial for users driving or navigating on the go.

### 2.3 Icons
* **Style:** Minimalist, flat vector icons with consistent stroke weights. Uses a mix of solid shapes (active states/key indicators) and outlines (inactive states).
* **Key Icons:** Car profiles, user silhouettes, map pins, navigation arrows, bar charts, and gear cogs.
* *Rationale:* Universally recognizable symbols reduce cognitive load and keep the interface uncluttered.

### 2.4 Images and Illustrations
* **Illustrations:** Very minimal. Relies on simple, flat vector graphics, such as the blue car with a lock on the login screen.
* **Images:** No decorative photography is used. The only complex imagery is the live **Map Integration** (Apple Maps standard UI) for routing.
* *Rationale:* Focuses entirely on utility, fast loading times, and functional data representation rather than visual fluff.

### 2.5 UI Prototype
* **Authentication:** Straightforward Login and Registration screens with distinct pathways for Users and Managers.
* **Navigation System:** Fixed bottom tab bar for quick switching between core modules.
* **User Flow:** * **Home:** Quick overview of live capacity and wait times.
    * **Spots:** Visual grid representation of parking floors indicating red (occupied) and green (available) spaces.
    * **Navigation:** Integrated map routing the user directly to the parking building.
* **Manager/Admin Flow:** * **Vehicle Registry:** Real-time logging of car entries and exits.
    * **Reports:** Bar charts tracking revenue and capacity caps over time.
    * **Configuration:** Input fields and steppers to manage floors, pricing, and camera OCR confidence thresholds.

---

## 3. Views 
<img alt="image" src="https://github.com/user-attachments/assets/3dab5c01-c214-4732-bcb4-38134745d183" />

<img alt="image" src="https://github.com/user-attachments/assets/c96a7585-c1df-45a4-b8a9-f50bef98737e" />

<img alt="image" src="https://github.com/user-attachments/assets/830c68e1-71e4-4346-9556-abd630f3276d" />

<img alt="image" src="https://github.com/user-attachments/assets/19cb05ac-dbd2-499f-be42-9907636597cf" />

<img alt="image" src="https://github.com/user-attachments/assets/e308a6f8-d63b-4353-b699-056b54a490b4" />

<img alt="image" src="https://github.com/user-attachments/assets/3ae6f8b2-2098-44b3-98a0-9b341467dbd8" />

<img alt="image" src="https://github.com/user-attachments/assets/a2313137-122c-4f9e-9e86-2265f7f2632b" />

<img alt="image" src="https://github.com/user-attachments/assets/9bf65222-7041-4294-a89f-dd99f67ccb9c" />

<img alt="image" src="https://github.com/user-attachments/assets/6fe6c326-9e14-4ffa-bac5-97cf710ef031" />

<img width="356" alt="Captura de pantalla 2026-03-06 225503" src="https://github.com/user-attachments/assets/0a2f0443-2c39-4e7a-bb18-ff76f4a23c73" />

<img width="356" alt="Captura de pantalla 2026-03-06 225519" src="https://github.com/user-attachments/assets/7bbacd1f-4312-48d9-8482-075e12416d27" />

<img width="356" alt="Captura de pantalla 2026-03-06 225621" src="https://github.com/user-attachments/assets/cbdee0f5-938b-4317-a4b1-675217cf8f91" />

<img width="356" alt="Captura de pantalla 2026-03-06 225630" src="https://github.com/user-attachments/assets/a914669c-3c36-4b5c-85b0-c9ecc265e380" />

<img width="352" alt="Captura de pantalla 2026-03-06 225640" src="https://github.com/user-attachments/assets/443353c1-8afd-4a97-8f7a-ae1f406089ee" />

<img width="357" alt="Captura de pantalla 2026-03-06 225648" src="https://github.com/user-attachments/assets/8b48429b-83bb-49fd-b373-e333269bbb60" />

<img width="354" alt="Captura de pantalla 2026-03-06 225657" src="https://github.com/user-attachments/assets/5d8d5bb4-8887-4548-a9ef-d77e4ebd66d8" />







