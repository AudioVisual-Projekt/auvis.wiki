# 🗓️ 05.04.2025 – 1. Meeting Audio Team

---
## 1. Vorstellung des Audioprozesses (Visualisierung in [Miro](https://miro.com/app/board/uXjVMHYy3CU=/))

**a) Input:**  
- Video als `.mp4`, `.mov`, `.mkv`

**b) Extraktion des Audios aus dem Video als `.wav`-Format**

**c) Denoising / Audio Cleanup:**  
- Ziel: Entfernung von Störgeräuschen
- Diskussion über zwei mögliche Varianten:
  - Variante 1: Komplettes Herausfiltern von Hintergrundgeräuschen
  - Variante 2: Kennzeichnung von Geräuschen im Transkript (z.B. `[TV noise in background]`, analog zu Netflix)
- Entscheidung:
  - Zunächst Umsetzung von Variante 1 (komplettes Herausfiltern), spätere Erweiterung um Variante 2 möglich.

**d) Speech-to-Text:**  
- Ziel: Umsetzung von Audio in Text mit Zeitstempeln und Textsegmenten
- Wichtig: Abstimmung mit dem Videoteam hinsichtlich eines einheitlichen Timestamp-Formats.

**e) Speech Diarization:**  
- Ziel: Zuordnung der Textsegmente zu einzelnen Sprechern
- Vorgehen: Identifikation der Sprecher und Abgleich mit Zeitstempeln aus der Speech-to-Text-Phase.

**f) Acoustic Features Extraction:**  
- Ziel: Extraktion stimmlicher Merkmale wie Energie, Lautstärke, Sprachmelodie
- Nutzung zur Analyse emotionaler Zustände:
  - Beispiele:
    - Lautes, energiereiches Sprechen → Interpretation: Überzeugung, positive Stimmung
    - Leises, zurückhaltendes Sprechen → Interpretation: Schüchternheit, Unsicherheit

**g) Embedding Extraction:**  
- Ziel: Konvertierung akustischer Merkmale in Vektorformate (Embeddings)

**h) Endergebnis:**  
- JSON-Datei mit dem Videoteam
- Inhalt der JSON-Datei:
  - Start- und Endzeitpunkte der Sprachsegmente
  - Sprecheridentifikation
  - Transkribierter Text
  - Akustische Merkmale (Audio Features)
  - Zusätzliche Informationen wie Überschneidungen zwischen Sprechern

---

## 2. Vorschlag zur Sicherstellung der Datenqualität

- Aufsplittung der Datensätze in:
  1. Training-Set
  2. Test-Set
  3. Validation-Set

- Verwendung:
  - Training-Set und Test-Set: Getrennte Nutzung für Audio- und Videogruppe (unabhängig voneinander).
  - Validation-Set: Gemeinsame Validierung für Audio- und Videodaten.

- Alison stimmt Vorgehen mit Architecture & Data Team sowie Tech PO ab.

---

## 3. Aufteilung der Leitfragen für das nächste große Gruppentreffen

**a) Mit welchen Aufgaben Eure Teilgruppe im Projektverlauf voraussichtlich konfrontiert sein wird:**  
![image](https://github.com/user-attachments/assets/c8c96394-7cf1-4901-ba30-fd673ce54dda)


**b) Erste mögliche Ansätze zur Umsetzung Eures Teilprojekts:**  
- Dagmar

**c) Welche Tools oder Modelle dafür infrage kommen – inklusive Vor- und Nachteilen:**  
- Dagmar für: Speech-to-Text, Speech Diarization, Denoising  
- Alison für: Acoustic Features Extraction, Embedding Extraction
### 🔊 Denoising Models/Tools (with Pricing)

| Model/Tool             | Features                          | Pros                                                                 | Cons                                                        | **Price**                             |
|------------------------|-----------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------|---------------------------------------|
| **RNNoise** (Xiph)     | RNN-based, real-time denoising    | - Very lightweight<br>- Real-time capable<br>- C implementation      | - Moderate quality<br>- Outdated vs DL models               | 🟢 Free & open-source (BSD)           |
| **Demucs** (Meta AI)   | Conv-TasNet + LSTM                | - High-quality<br>- Supports music/speech<br>- Python, GPU-ready    | - Large model<br>- Not real-time                            | 🟢 Free & open-source (MIT)           |
| **VoiceFixer**         | Restores degraded voice           | - Speech-focused<br>- Good on low-quality data                      | - Limited community<br>- Requires GPU                       | 🟢 Free & open-source                 |
| **DeepFilterNet v2**   | Neural filter, real-time speech   | - HPC/embedded friendly<br>- Maintained<br>- Lightweight            | - Limited docs/examples                                     | 🟢 Free & open-source (MIT)           |
| **Adobe Enhance**      | Cloud-based AI cleanup            | - Studio-level enhancement<br>- No tuning needed                    | - Privacy concerns<br>- Cloud only                          | 🔴 Free (limited); Pro ~€25–50/month  |
| **Whisper-JAX**        | ASR + noise robustness            | - Fast on TPUs<br>- Multilingual<br>- Transcribes + denoises       | - High memory<br>- Needs TPU/GPU                            | 🟢 Free; compute ~€0.10/hr on Colab    |


**d) Mögliche Risiken und Herausforderungen im Rahmen des Projekts:**  
- Johanna

**e) Eine potenzielle wissenschaftliche Leitfrage, die Ihr mit dem Teilprojekt verfolgen könntet:**  
- Johanna

---

## Offene Fragen für das große Projektgruppentreffen

1. Wann findet die Präsentation statt und was wird konkret von uns erwartet?
2. Wird eine wissenschaftliche Leitfrage bzw. Forschungsfrage explizit gefordert?

---

## ✅ Vereinbarte To-Dos

- Alison klärt Timestamp-Abstimmung mit dem Videoteam sowie den Vorschlag für den Umgang mit den Datensätzen mit dem Daten-Team.
- Alle: Umsetzung der Zulieferungen für die Beantwortung der Leitfragen.
- Dagmar und Johanna: Einarbeiten insbesondere in Speech Diarization und Speech-to-Text
