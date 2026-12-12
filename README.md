## Instalacja

### 1. Pobierz i rozpakuj projekt
Pobierz archiwum `vaultify beta 1.0.zip` z zakładki **Releases** (lub sklonuj repozytorium), a następnie przejdź do folderu z projektem:

```bash
unzip "vaultify beta 1.0.zip"
cd "vaultify beta 1.0"
```

*(Jeśli folder nazywa się inaczej, np. `Vaultify-v2`, wejdź do właściwego katalogu i upewnij się, że w środku znajduje się `install.sh`.)*

### 2. Uruchom skrypt instalacyjny
Otwórz terminal w katalogu projektu i uruchom instalator:

```bash
bash install.sh
```

Jeśli skrypt wymaga uprawnień wykonywania, możesz najpierw nadać mu uprawnienia:

```bash
chmod +x install.sh run.sh uninstall.sh
./install.sh
```

### 3. Zależności (jeśli `install.sh` nie instaluje ich automatycznie)
Projekt korzysta z zależności wymienionych w pliku `requirements.txt`. W razie potrzeby zainstaluj je poleceniem:

```bash
pip install -r requirements.txt
```

### 4. Uruchom aplikację
Po zakończeniu instalacji uruchom program skryptem `run.sh` lub bezpośrednio przez `main.py`:

```bash
bash run.sh
```

Alternatywnie:

```bash
python3 main.py
```

### 5. Odinstalowanie
Aby usunąć instalację, uruchom skrypt `uninstall.sh` z folderu projektu:

```bash
bash uninstall.sh
```
