# ML Learning Lab | UISY

Deutschsprachiges KI-Portfolio mit vierzehn interaktiven Lernmodulen und industriellen Anwendungsszenarien. Statische, responsive Oberfläche mit Suche, Fachgebietsfilter und Hell-/Dunkelmodus. Keine externe API für die Plattform.

[Live-Plattform](https://uisy.github.io/ml-learning-lab/)

## Module

| Modul | Praxisbeispiel | Anwendung |
|---|---|---|
| Lineare Regression | Energieverbrauch prognostizieren | [Öffnen](https://uisy.github.io/linear-regression-visualizer/) |
| Logistische Regression | Ausfallwahrscheinlichkeit schätzen | [Öffnen](https://uisy.github.io/logistic-regression-visualizer/) |
| Decision Tree | Qualitätsentscheidungen erklären | [Öffnen](https://uisy.github.io/decision-tree-visualizer/) |
| Random Forest | Robuste Fehlerklassifikation | [Öffnen](https://uisy.github.io/random-forest-visualizer/) |
| Gradient Boosting | Prognosefehler iterativ reduzieren | [Öffnen](https://uisy.github.io/gradient-boosting-visualizer/) |
| K-Nearest Neighbors | Ähnliche Maschinenzustände finden | [Öffnen](https://uisy.github.io/ml-learning-lab/knn.html) |
| Klassifikationsmetriken | Übersehene Ausfälle gegen Fehlalarme abwägen | [Öffnen](https://uisy.github.io/classification-metrics-lab/) |
| K-Means | Betriebszustände gruppieren | [Öffnen](https://uisy.github.io/k-means-playground/) |
| PCA | Korrelierte Sensordaten verdichten | [Öffnen](https://uisy.github.io/pca-visualizer/) |
| Feature Scaling | Drehzahl und Drehmoment vergleichbar machen | [Öffnen](https://uisy.github.io/feature-scaling-lab/) |
| Support Vector Machine (SVM) | Qualitätsklassifikation mit Kerneln und Margin | [Öffnen](https://uisy.github.io/svm-playground/) |
| Naive Bayes | Fehlerwahrscheinlichkeiten aus Sensordaten berechnen | [Öffnen](https://uisy.github.io/naive-bayes-playground/) |
| Polynomial Regression | Überanpassung an synthetischen Prozessdaten erkennen | [Öffnen](https://uisy.github.io/polynomial-regression/) |
| Ridge & Lasso | Korrelierte Sensoren und Merkmalsauswahl mit Regularisierung | [Öffnen](https://uisy.github.io/ridge-lasso-lab/) |

## Architektur

HTML, CSS und JavaScript ohne Build-Schritt. Dreizehn eigenständige GitHub-Pages-Anwendungen werden verlinkt; KNN wird als unveränderte eigenständige HTML-Anwendung eingebunden, ohne das private Steuerungsrepository zu veröffentlichen. Die Module verwenden didaktische Beispiele; sie sind keine produktionsvalidierten Modelle.

## Lokal starten

`index.html` im Browser öffnen. Die dreizehn extern verlinkten Module benötigen Internetzugang. KNN ist lokal verfügbar. Die zentrale Oberfläche speichert nur die Theme-Auswahl lokal.
