# Ways of Working

## 🛠️ Setup  
- Nutze eine virtuelle Umgebung:  
python -m venv .venv  
source .venv/bin/activate  
requirements.txt   

Falls neue requirements benötigt werden füge sie in 
der requirements.txt hinzu

## 📁 Struktur  
project/  
├── .venv/  
├── src/  
├── tests/  
├── requirements.txt  
├── README.md  
└── .gitignore  

## ✨ Code-Stil  
Verwende für Produktion Code .py files. Für investigations sind .ipynb´s ok.  
Aussagekräftige Namen, kurze Funktionen  
Docstrings und sinnvolle Kommentare schreiben.  
-> Beschreibe "Warum wurde etwas so gemacht" und nicht was gemacht wurde.  

## 🧪 Testing  
Nutze pytest für Unit Tests  
Tests in tests/ ablegen  
Vor jedem Commit testen:  


## 🧠 Git-Workflow  
Kleine, klare Commits (z. B. feat: add video analysis module)   
Branches für Features/Bugfixes  
Nicht auf main commiten, es wird nur neuer code über  
nur über merges von gereviewten feature branches ergänzt.  
Regelmäßig pullen & pushen  


## 📚 Board
- "Aufgaben" ToDo  => In progress => In Review => Done

- ToDo: Die Aufgaben werden besprochen, sodass jeder die Aufgaben versteht   
  Ergänzen von passenden Labels (Audio, Frontend, Visuell, .. )

- In progess: eine oder mehrere Personen arbeiten an der Userstory  
  Code wird in einem neuen Branch ergänzt.  
  Branch naming convention: Bsp für Aufgabe #8 des Boards  
  feature/008_github_basics 
  nachdem der letzte commit wird ein Pull request (PR) erstellt.

- In Review, Personen die nicht bei der Implementierung dabei waren überprüfen den code
- Nach dem Freigeben des Reviews, wird der PR gemerged.
- Aufgabe in "Done" schieben.

