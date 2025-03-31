🐍🐍 Python Ways of Working 🐍🐍

🛠️ Setup  
- Nutze eine virtuelle Umgebung:  
python -m venv .venv  
source .venv/bin/activate  
requirements.txt   

Falls neue requirements benötigt werden füge sie in 
der requirements.txt hinzu

📁 Struktur  
project/  
├── .venv/  
├── src/  
├── tests/  
├── requirements.txt  
├── README.md  
└── .gitignore  

✨ Code-Stil  
Verwende für Produktion Code .py files. Für investigations sind .ipynb´s ok.  
Aussagekräftige Namen, kurze Funktionen  
Docstrings und sinnvolle Kommentare schreiben.  
-> Beschreibe "Warum wurde etwas so gemacht" und nicht was gemacht wurde.  

🧪 Testing  
Nutze pytest für Unit Tests  
Tests in tests/ ablegen  
Vor jedem Commit testen:  


🧠 Git-Workflow  
Kleine, klare Commits (z. B. feat: add video analysis module)   
Branches für Features/Bugfixes  
Nicht auf main commiten, es wird nur neuer code über  
nur über merges von gereviewten feature branches ergänzt.  

Regelmäßig pullen & pushen  