# 🌿 AirSentinel CM

**Surveiller l'air. Protéger les populations.**  
*Monitor the air. Protect the people.*

> IndabaX Cameroon 2026
> Hackathon : "L'IA au service de la résilience climatique et sanitaire"  
> Équipe **InsightX D_Vas**

---

## 📋 Description

AirSentinel CM est une application web basée sur l’intelligence artificielle, conçue pour prédire la qualité de l’air et améliorer la prévention des risques environnementaux.

Elle permet notamment de prédire l’indice de qualité de l’air (Proxy PM2.5) à l’aide d’un modèle XGBoost performant (R² = 0,85 ; MAE = 1,81), intégrant comme innovation majeure la prise en compte des vagues de chaleur comme facteur aggravant.

L’application offre également un système d’alertes en temps réel, déclenchées en fonction des niveaux de pollution prédits. Ces alertes suivent un processus de validation : elles sont d’abord transmises à un administrateur pour vérification, avant d’être diffusées à la population sous forme de messages de sensibilisation.

Par ailleurs, AirSentinel CM permet d’anticiper les épisodes de pollution en réalisant des prédictions à un jour à l’avance, offrant ainsi la possibilité de prendre des mesures préventives pour mieux protéger les populations.
---

## 🚀 Installation et lancement local

```bash
# 1. Cloner le dépôt
git clone https://github.com/votre-username/airsentinel-cm.git
cd airsentinel-cm

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Lancer l'application
streamlit run app.py
```

L'app s'ouvre sur un port de votre localhost

**Compte admin par défaut :**  
Email: `admin@airsentinel.cm` | Mot de passe: `admin123`

---

## 📁 Structure du projet

```
airsentinel_cm/
├── app.py                          # Point d'entrée principal
├── requirements.txt
├── models/
│   ├── modele_pm25_insightx_final.pkl   # XGBoost AQI (R²=0.86)
│   └── heatwave_model.pkl               # LogReg Heatwave (AUC=0.96)
├── assets/
│   └── profile_*.jpg/png           # Photos équipe
├── utils/
│   ├── database.py                 # SQLite (users, prédictions, alertes)
│   ├── models.py                   # Prédiction ML
│   ├── weather_api.py              # Open-Meteo API
│   ├── pdf_report.py               # Génération rapports PDF
│   ├── styles.py                   # CSS Dark/Light
│   └── translations.py             # FR/EN + données villes
└── pages/
    ├── dashboard.py                # KPIs + cartes + graphes
    ├── aqi_prediction.py           # Formulaire + prédiction AQI
    ├── heatwave_prediction.py      # Formulaire + prédiction vague
    ├── interactive_map.py          # Carte Folium interactive
    ├── alerts.py                   # Gestion alertes + SMS sim.
    ├── about.py                    # À propos + équipe
    ├── profile.py                  # Profil utilisateur
    └── admin.py                    # Administration (admin only)
```

---

## 🤖 Modèles ML

### Modèle pour le Proxy PM2.5 — XGBoost
- **Target** : PM2.5 proxy (µg/m³)
- **R² entrainement : | R² validation** : 0.8518 | **R² holdout** : 0.8543
- **MAE** : 1,81 µg/m³
- **Top features (20/43)** : 'rain_sum', 'precipitation_sum', 'precipitation_hours', 'time_cos', 'temperature_2m_max', 'time_month', 'sunshine_duration', 'time_sin', 'apparent_temperature_max', 'wind_speed_10m_max'

---

## 🎨 Code couleur

| Score | Niveau | Couleur |
|-------|--------|---------|
| <= 12.7 | ✅ SAFE | #007A5E (vert) |
| 12.7 - 22.2| ⚠️ VIGILANCE | #FCD116 (jaune) |
| > 22.2 | 🚨 DANGER | #CE1126 (rouge) |

---

## 🌐 Déploiement Streamlit Cloud

1. Pusher le code sur GitHub
2. Aller sur [share.streamlit.io](https://share.streamlit.io)
3. Connecter le dépôt GitHub
4. Fichier principal : `app.py`
5. Cliquer **Deploy**

---

## 👥 Équipe InsightX D_Vas

| Membre | Rôle |
|--------|------|
| **Christy ALOTSE** | Data Scientist — Responsable de l’orchestration du projet, de la supervision des équipes, et de la validation des modèles |
| **Danielle FOTSI** | Data Scientist — Modèle pour la qualité de l'air (GradientBoosting) |
| **Belgrade YONYA** | Data Scientist — Etude et mmodèle sur les vagues de chaleur |
| **Lionel LEUMENI** | Software Engineer — Architecture & Développement |

---

## 📄 Données utilisées pour l'implémentation du modèle

- **Dataset** : 87 240 observations • 40 villes • 10 régions • 2020–2025
- **Source** : Open-Meteo Historical Archive
---

*AirSentinel CM © 2026 — InsightX D_Vas — IndabaX Cameroon*
