# ☀️ Smart Green and Fast Charger for Small Vehicles

**Équipe :** Adam Tanouti, Badr EL ouadi, Haitham Fouimtizi 
**Encadrant :** Pr. [Nom de votre professeur]  
**Établissement :** ENSAM Rabat — Université Mohammed V  
**Année universitaire :** 2026 - 2027

## 📋 Description du projet
Conception, dimensionnement et simulation d'une station de charge rapide alimentée par panneaux photovoltaïques destinée aux petits véhicules électriques (trottinettes, scooters électriques, micro-voitures), intégrant la régulation MPPT, une batterie tampon Li-ion et un onduleur pur sinus.

---

## 📁 Structure du dépôt

* **`/01_Documentation`** : Articles scientifiques de référence, comparatif des technologies photovoltaïques et fiche technique de l'onduleur (300–700 W).
* **`/02_Dimensionnement`** : Tableaux de référence des tensions de batteries EV et Li-ion pour le dimensionnement des étages de conversion.
* **`/03_Schemas`** : Architecture globale du système, schéma bloc de la station solaire et paramètres des panneaux PV.
* **`/04_Simulations_v0.1`** : Modèles MATLAB/Simulink (`.slx`) des panneaux solaires, du contrôleur MPPT, de la batterie tampon et du système global.

---

## 📊 État d'avancement

| Phase / Tâche | Statut | Livrables associés |
| :--- | :---: | :--- |
| Recherche bibliographique & Cahier des charges | ✅ Terminé | `/01_Documentation` |
| Analyse des tensions batteries (EV & Li-ion) | ✅ Terminé | `/02_Dimensionnement` |
| Architecture globale & Paramétrage PV | ✅ Terminé | `/03_Schemas` |
| Simulation du système sous Simulink (`v0.1`) | 🔄 En cours | `/04_Simulations_v0.1` |
| Optimisation MPPT & Gestion intelligente de charge | ⏳ À faire | À venir |
| Rédaction du rapport final & Présentation | ⏳ À faire | À venir |

---

## 📝 Journal de bord (Suivi d'avancement)

* **29 Nov 2026 :** Mise en place et structuration du dépôt GitHub ; dépôt des modèles Simulink `v0.1` (`global_model.slx`, `mppt_controller.slx`, `buffer_battery.slx`, `solar_panel.slx`, `solar_charging_sys_model.slx`).
* **12 – 13 Nov 2026 :** Finalisation des tableaux de référence des tensions batteries et du schéma bloc du système de charge solaire.
* **30 Oct 2026 :** Définition de l'architecture globale (`Overall_Model`) et revue bibliographique sur les technologies PV et onduleurs.
