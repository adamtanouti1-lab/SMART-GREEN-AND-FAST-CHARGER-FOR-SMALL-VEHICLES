# ☀️ Smart Green & Fast Charger for Small Vehicles

<p align="center">
  <img src="https://img.shields.io/badge/Status-Simulation%20Valid%C3%A9e-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tool-MATLAB%2FSimulink%20R2024b-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Institution-ENSAM%20Rabat-orange?style=for-the-badge" />
</p>

---

## 👥 Équipe du Projet
* **TANOUTI Adam**
* **EL OUADI Badr**
* **FOUIMTIZI Haitam**

**Encadrant :** M. NAJOUI  
**Établissement :** École Nationale Supérieure d'Arts et Métiers (ENSAM) — Université Mohammed V, Rabat  
**Année universitaire :** 2026 - 2027

---

## 📋 Description du Projet
Ce dépôt regroupe les travaux de conception, de dimensionnement analytique et de modélisation dynamique d'une **station de recharge solaire domestique et autonome**. 

Le système est taillé pour alimenter des véhicules électriques légers (type micro-voiture Citroën Ami et scooter électrique NIU NQi). Il intègre une chaîne complète d'électronique de puissance :
* Un champ photovoltaïque avec **Tracker 1 axe** (Panneaux N-Type TOPCon bifaciaux - 1260 Wc).
* Un étage de conversion DC/DC régulé (**Hacheur Buck** piloté par un algorithme MPPT *Incremental Conductance*).
* Un stockage stationnaire tampon (**Batterie Lithium-Ion NMC 48V / 100Ah**).
* Un onduleur DC/AC Pur Sinus (**3 kVA, 230V / 50Hz**).
* Un système de gestion intelligente de l'énergie (**EMS**) assurant la priorité de charge et le délestage.

---

## 🏗️ Architecture du Système
Le modèle sous **MATLAB/Simulink (Specialized Power Systems)** repose sur une approche de conception modulaire (*Model-Based Design*) :

```text
[ Champ PV TOPCon + Tracker ] ---> [ Hacheur Buck (MPPT) ] ---> [ Bus DC 48V + Batterie NMC ] ---> [ Onduleur Pur Sinus 3kW ] ---> [ Véhicules (Ami / Scooter) ]
                                              ^
                                              |
                                    [ Charge Controller (EMS) ]
