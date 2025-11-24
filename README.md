 ToneSense AI – Reconocimiento de Emociones en Voz

ToneSense AI es un sistema de Inteligencia Artificial que analiza la voz humana y detecta la emoción predominante únicamente a partir del tono, volumen, ritmo, pausas y otros rasgos acústicos, sin analizar el contenido de las palabras. Su objetivo es hacer que asistentes virtuales y sistemas de acompañamiento respondan de forma más empática, identificando cambios en el estado emocional del usuario.

---

## 🚀 ¿Qué hace ToneSense AI?

✔ Recibe un audio de aproximadamente 5 segundos  
✔ Elimina ruido y normaliza la señal  
✔ Extrae características acústicas (MFCC, espectrograma Mel, energía, etc.)  
✔ Clasifica la emoción utilizando una red neuronal convolucional (CNN)  
✔ Devuelve una salida con emoción detectada, porcentaje de confianza y una recomendación opcional  

Ejemplo real:

Emoción detectada: Estrés (78%)
Recomendación: Tómate un pequeño descanso.

yaml
Copiar código

---

## 🧠 Tecnologías utilizadas

- Python 3.9+
- TensorFlow / Keras
- Librosa
- NumPy
- Matplotlib
- Scikit-learn
- Minecraft (visualización del sistema en entorno 3D)

Datasets utilizados:

- RAVDESS  
- TESS

---

## 🧩 Arquitectura del sistema

Audio → Preprocesamiento → Extracción de MFCC/Espectrograma →
Red Neuronal CNN → Emoción + Confianza → Recomendación

yaml
Copiar código

Características que extrae el sistema:

- Frecuencia fundamental  
- Energía  
- Coeficientes MFCC  
- Ritmo vocal  
- Pausas  

---

## 📂 Estructura del proyecto

ToneSenseAI/
│
├── datasets/
│ ├── RAVDESS
│ └── TESS
│
├── src/
│ ├── preprocessing.py # Limpieza y normalización
│ ├── extract_features.py # MFCC y espectrogramas
│ ├── model_cnn.py # Entrenamiento del modelo
│ └── predict.py # Clasificación de nuevo audio
│
├── results/
│ ├── confusion_matrix.png
│ ├── accuracy_graph.png
│ └── test_outputs.txt
│
├── minecraft/
│ ├── arquitectura_3D.jpg
│ └── demo_predicciones.jpg
│
├── requirements.txt
└── README.md

yaml
Copiar código

---

## ⚙️ Instalación

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/usuario/ToneSenseAI.git
2️⃣ Instalar dependencias
bash
Copiar código
pip install -r requirements.txt
3️⃣ (Opcional) Descargar datasets
Colocar RAVDESS y TESS dentro de la carpeta datasets/.

🧪 Entrenar el modelo
bash
Copiar código
python src/model_cnn.py
Esto generará:

Pesos del modelo entrenado

Gráfica de precisión

Matriz de confusión

🔊 Clasificar un audio nuevo
bash
Copiar código
python src/predict.py --audio ejemplo.wav
Salida esperada:

less
Copiar código
Emoción detectada: Tristeza (65%)
Recomendación: ¿Te gustaría probar una actividad relajante?
🎮 Integración con Minecraft
ToneSense AI también cuenta con una visualización DE LA EXPLICACION DE LO QUE VIENE SIENDO EL PROYECTO EN MINECRAFT

📊 Resultados obtenidos
Precisión estimada por emoción:

Emoción	Precisión
Neutral	81%
Tristeza	78%
Felicidad	76%
Estrés	72%

⚠️ Limitaciones actuales
Depende de buena calidad de audio

Dataset aún limitado

Solo analiza tono, no el significado de lo que se dice

La interfaz aún es un prototipo técnico

🧭 Próximos pasos (Roadmap)
Ampliar dataset con voces reales locales

Añadir análisis multimodal (texto + voz)

Implementar interfaz gráfica

Optimizar modelo para móviles

Mejorar experiencia en Minecraft

📚 Referencias
RAVDESS Dataset

TESS – Toronto Emotional Speech Set

Jurafsky, D. – Speech and Language Processing

Librosa Documentation

TensorFlow Documentation

👤 Autor
Proyecto realizado para Proyecto NEXO – ITIID
Universidad Politécnica de Santa Rosa Jáuregui
ALUMNOS:
CRUZ MIRANDA VALERIA
DELAGO MARTINEZ EMILIANO
RIVERA GARCÍA ILSE MARIEL 
HERNÁNDEZ LONGINO EDGAR 
JUÁREZ GARCÍA FERNANDO
