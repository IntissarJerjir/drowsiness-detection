🚗💡 AI-Powered Drowsiness Detection System

🧠 Partie Intelligence Artificielle
🔍 Objectif IA

L’objectif de la partie IA est d’analyser le visage du conducteur en temps réel afin de déterminer s’il présente des signes de somnolence ou de distraction.

📊 Méthodologie

Acquisition des données :

Flux vidéo en temps réel depuis la caméra embarquée.

Détection du visage et suivi des yeux.

Traitement d’images (Computer Vision) :

Détection du visage et des yeux avec OpenCV .

Extraction des régions d’intérêt (yeux, clignements).

Modèle de Deep Learning :

Un réseau de neurones convolutionnel (CNN) a été entraîné pour classer les états du conducteur :

👀 Éveillé

😴 Somnolent

Le modèle utilise un dataset d’images annotées (yeux ouverts/fermés).

Détection en temps réel :

Le modèle est exécuté en inférence sur Raspberry Pi.

Analyse frame par frame.

Si l’état "somnolent" est détecté plusieurs fois consécutives → alarme.

⚙️ Stack Technique

Langages : Python

Librairies principales :

OpenCV (détection d’images et traitement vidéo)

TensorFlow / Keras (modèle CNN pour classification)
