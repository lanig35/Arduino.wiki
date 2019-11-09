* encodage UTF-8:  
   `with open ('countries.json', 'r', encoding='utf8') as f:`    
        `d = json.load(f)`  
  
   **winpty python script.py** pour afficher unicode dans la console windows  

* Virtualenv  
   `mkdir flask && cd flask`  
   `python3 -m venv venv`  
   `source venv/Scripts/activate`