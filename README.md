# AntiDrone-Thermique

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)

**Module de détection de drones par imagerie thermique infrarouge**

## 🎯 Présentation

AntiDrone-Thermique exploite les caméras thermiques infrarouges (LWIR/MWIR) pour détecter les drones grâce à leur signature thermique. Ce module est particulièrement efficace de nuit et dans des conditions de faible visibilité où les caméras visibles sont limitées.

## ✨ Fonctionnalités

- **Détection thermique** : Exploitation signature chaleur moteurs/batteries
- **Opération 24/7** : Fonctionnement jour et nuit
- **Conditions dégradées** : Efficace brouillard, fumée, poussière
- **Détection automatique** : Algorithmes adaptés aux images thermiques
- **Tracking thermique** : Suivi basé sur profil de température
- **Fusion visible/thermique** : Corrélation multi-spectrale

## 🏗️ Architecture

```
AntiDrone-Thermique/
├── src/
│   ├── capture/            # Acquisition thermique
│   │   ├── flir.py         # Caméras FLIR
│   │   ├── seek.py         # Seek Thermal
│   │   ├── drs.py          # DRS/Leonardo
│   │   └── generic.py      # Interface générique
│   ├── preprocessing/      # Prétraitement thermique
│   │   ├── nuc.py          # Non-Uniformity Correction
│   │   ├── enhancement.py  # Amélioration contraste
│   │   ├── calibration.py  # Calibration radiométrique
│   │   └── filters.py      # Filtres spatiaux/temporels
│   ├── detection/          # Détection cibles chaudes
│   │   ├── blob_detector.py
│   │   ├── adaptive_threshold.py
│   │   ├── deep_detector.py # Détection DL thermique
│   │   └── motion.py       # Détection de mouvement
│   ├── tracking/           # Suivi thermique
│   │   ├── thermal_tracker.py
│   │   ├── temperature_profile.py
│   │   └── association.py
│   ├── analysis/           # Analyse thermique
│   │   ├── temperature.py  # Estimation température
│   │   ├── signature.py    # Signature thermique drone
│   │   └── classification.py
│   └── output/
│       ├── mqtt_publisher.py
│       └── visualizer.py
├── models/                 # Modèles détection thermique
├── config/                 # Configuration
├── calibration/            # Fichiers calibration
└── tests/                  # Tests
```

## 🚀 Installation

### Prérequis Matériels

| Caméra | Bande | Résolution | NETD | Usage |
|--------|-------|------------|------|-------|
| FLIR Boson | LWIR 8-14µm | 640×512 | <40mK | Haute performance |
| FLIR Lepton | LWIR 8-14µm | 160×120 | <50mK | Coût réduit |
| Seek Pro | LWIR 7.5-13.5µm | 320×240 | <70mK | Portable |
| FLIR A615 | LWIR 7.5-14µm | 640×480 | <50mK | Industriel |

### Installation

```bash
# Cloner le repository
git clone https://github.com/Moordrone/AntiDrone-Thermique.git
cd AntiDrone-Thermique

# Environnement virtuel
python -m venv venv
source venv/bin/activate

# Dépendances
pip install -r requirements.txt

# SDK FLIR (si utilisé)
# Télécharger depuis https://www.flir.com/products/spinnaker-sdk/
```

### Dépendances principales

```
numpy>=1.21.0
opencv-python>=4.8.0
scipy>=1.7.0
torch>=2.0.0
scikit-image>=0.19.0
paho-mqtt>=1.6.0
```

## 📡 Configuration

```yaml
# config/thermal.yaml
camera:
  type: flir_boson          # flir_boson, flir_lepton, seek_pro
  resolution: [640, 512]
  fps: 30
  interface: usb            # usb, gige, cameralink
  
  # Calibration radiométrique
  radiometric: true
  emissivity: 0.95
  reflected_temp: 20        # °C
  atmospheric_temp: 20      # °C
  distance: 100             # mètres
  humidity: 50              # %
  
preprocessing:
  nuc:
    enabled: true
    method: two_point       # one_point, two_point
    interval: 300           # secondes
  
  enhancement:
    method: clahe           # histogram_eq, clahe, agc
    clip_limit: 2.0
    
  temporal_filter:
    enabled: true
    alpha: 0.3              # Filtre IIR
    
detection:
  method: deep              # blob, adaptive, deep
  model: models/thermal_yolo.pt
  confidence: 0.4
  
  # Paramètres blob detection
  blob:
    min_area: 20
    max_area: 5000
    threshold_offset: 5     # K au-dessus du fond
    
tracking:
  algorithm: thermal_sort
  use_temperature_profile: true
  max_age: 15
  min_hits: 3
  
output:
  mqtt_broker: localhost
  mqtt_port: 1883
  mqtt_topic: antidrone/thermal
  colormap: inferno         # Pour visualisation
```

## 🔬 Pipeline de Traitement

```python
from src.capture import ThermalCamera
from src.preprocessing import ThermalPreprocessor
from src.detection import ThermalDetector
from src.tracking import ThermalTracker
from src.analysis import TemperatureAnalyzer

# Initialisation
camera = ThermalCamera(config='config/thermal.yaml')
preprocessor = ThermalPreprocessor()
detector = ThermalDetector(model='models/thermal_yolo.pt')
tracker = ThermalTracker()
analyzer = TemperatureAnalyzer()

# Boucle principale
while True:
    # Acquisition image thermique (raw 14-bit)
    raw_frame = camera.read()
    
    # Prétraitement
    # - Correction de non-uniformité (NUC)
    # - Amélioration de contraste
    # - Filtrage temporel
    processed = preprocessor.process(raw_frame)
    
    # Détection points chauds
    detections = detector.detect(processed)
    
    # Tracking
    tracks = tracker.update(detections)
    
    # Analyse thermique
    for track in tracks:
        roi = extract_roi(raw_frame, track['bbox'])
        track['thermal_analysis'] = analyzer.analyze(roi)
        # {'temp_max': 45.2, 'temp_mean': 38.7, 'signature': 'quadcopter'}
    
    # Publication
    publish_tracks(tracks)
```

## 🌡️ Analyse de Signature Thermique

### Profils Thermiques des Drones

| Composant | Température typique | Signature |
|-----------|---------------------|-----------|
| Moteurs brushless | 40-70°C | Points chauds localisés |
| Batterie LiPo | 35-50°C | Zone centrale chaude |
| ESC | 45-65°C | Zones périphériques |
| Hélices | Ambient + 5°C | Gradient de rotation |

### Estimation de Température

```python
from src.analysis import TemperatureEstimator

estimator = TemperatureEstimator(
    camera_calibration='calibration/radiometric.yaml'
)

# Conversion valeurs raw -> température
temp_map = estimator.raw_to_temperature(raw_frame)

# Analyse ROI
bbox = [x1, y1, x2, y2]
stats = estimator.analyze_roi(temp_map, bbox)
# {'min': 22.3, 'max': 48.7, 'mean': 35.2, 'std': 8.4}
```

## 🎯 Détection Adaptative

```python
from src.detection import AdaptiveThermalDetector

detector = AdaptiveThermalDetector(
    background_model='gmm',     # Gaussian Mixture Model
    learning_rate=0.01,
    threshold_sensitivity=3.0   # σ au-dessus du background
)

# La détection s'adapte aux variations de température ambiante
while True:
    frame = camera.read()
    
    # Mise à jour modèle de fond
    detector.update_background(frame)
    
    # Détection anomalies thermiques
    hot_spots = detector.detect(frame)
```

## 📊 Classification Thermique

```python
from src.analysis import ThermalClassifier

classifier = ThermalClassifier(model='models/thermal_classifier.onnx')

# Features thermiques
features = {
    'spatial_distribution': compute_spatial_features(thermal_roi),
    'temperature_profile': compute_temp_profile(thermal_roi),
    'temporal_variation': compute_temporal_features(thermal_history)
}

# Classification
result = classifier.predict(features)
# {'class': 'drone_quadcopter', 'confidence': 0.82}
```

| Classe | Signature caractéristique |
|--------|---------------------------|
| Drone quadcopter | 4 points chauds périphériques + centre |
| Drone hexacopter | 6 points chauds périphériques |
| Oiseau | Distribution uniforme, pas de points chauds localisés |
| Avion | Signature linéaire (réacteur) |

## 📈 Performances

| Métrique | Valeur |
|----------|--------|
| Portée détection | 500m - 2km (selon NETD caméra) |
| FPS traitement | 30 Hz |
| Sensibilité | < 50 mK |
| Précision classification | > 80% |
| Opération | 24/7, toutes conditions météo |

## 🔧 Calibration Radiométrique

```python
from src.preprocessing import RadiometricCalibration

calibration = RadiometricCalibration(
    blackbody_temps=[25, 35, 45, 55],  # °C
)

# Procédure de calibration
for temp in calibration.blackbody_temps:
    print(f"Placer corps noir à {temp}°C")
    input("Appuyer sur Entrée quand prêt...")
    calibration.capture_reference(temp)

# Générer courbe de calibration
calibration.compute_calibration()
calibration.save('calibration/radiometric.yaml')
```

## 🌙 Mode Nuit

Le module thermique excelle en conditions de faible luminosité :

```yaml
# config/thermal_night.yaml
detection:
  # Réduction seuils car meilleur contraste la nuit
  confidence: 0.35
  blob:
    threshold_offset: 3    # K (plus sensible)
    
enhancement:
  method: clahe
  clip_limit: 3.0          # Plus agressif
```

## 🧪 Tests

```bash
# Tests unitaires
pytest tests/ -v

# Test avec séquence thermique
python scripts/test_thermal_sequence.py --input data/thermal_seq/

# Évaluation détection
python scripts/evaluate_detection.py --dataset data/thermal_test/

# Calibration caméra
python scripts/calibrate_camera.py
```

## 📊 Visualisation

```python
from src.output import ThermalVisualizer

viz = ThermalVisualizer(colormap='inferno')

# Visualisation avec overlay
display = viz.render(
    thermal_frame=processed,
    detections=detections,
    tracks=tracks,
    show_temperature=True,
    show_colorbar=True
)

cv2.imshow('AntiDrone Thermal', display)
```

## 📚 Documentation

- [Guide caméras thermiques](docs/cameras.md)
- [Calibration radiométrique](docs/calibration.md)
- [Signatures thermiques drones](docs/signatures.md)
- [Fusion visible/thermique](docs/fusion.md)

## 🤝 Contribution

Voir [CONTRIBUTING.md](CONTRIBUTING.md)

## 📄 Licence

MIT License - voir [LICENSE](LICENSE)

## 🔗 Modules Associés

- [AntiDrone-Dashboard](https://github.com/Moordrone/AntiDrone-Dashboard)
- [AntiDrone-VISION](https://github.com/Moordrone/AntiDrone-VISION)
- [AntiDrone-Fusion](https://github.com/Moordrone/AntiDrone-Fusion)
