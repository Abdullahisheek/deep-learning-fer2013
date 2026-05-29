# Deep Learning FER2013

## Projektbeskrivning

Detta projekt genomfördes som en individuell inlämningsuppgift inom Deep Learning. Syftet är att bygga en Convolutional Neural Network (CNN) som kan klassificera ansiktsuttryck från bilder i datasetet FER2013.

## Dataset

Projektet använder FER2013-datasetet som innehåller gråskalebilder (48x48 pixlar) av ansikten uppdelade i olika känslokategorier:

- Angry
- Disgust
- Fear
- Happy
- Sad
- Surprise
- Neutral

## Genomförande

Projektet innehåller följande steg:

1. Utforskning av datasetet (EDA)
2. Förbehandling och normalisering av bilder
3. Skapande av en CNN-modell med TensorFlow/Keras
4. Träning av modellen
5. Utvärdering på testdata
6. Prediktion på ny bild
7. Analys och reflektion

## Resultat

Modellen uppnådde cirka 54,5 % accuracy på testdatan.

## Tekniker och bibliotek

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Pandas
- Scikit-learn

## Projektstruktur

```
deep-learning-fer2013/
│
├── Fer2013.ipynb
├── Requirements.txt
├── README.md
└── FER-2013/
```

## Författare

Abdullahi Sheek Elmi# deep-learning-fer2013
