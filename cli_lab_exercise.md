# CLI Lab: Bygg ett Logganalysverktyg
**Uppskattad tid:** 2h (nybörjare) / 45min (erfaren)  
**Svårighetsgrad:** Medel  
**Syfte:** Lära grundläggande CLI-operatörer och att bygga skript  

## Mål
Du ska bygga ett skript som analyserar webbserver-loggar och genererar användbara rapporter. Under vägen tränar du på alla viktiga CLI-operatörer.

---

## Del 1: Förberedelser (10 min)

### Skapa testdata
Först behöver vi en loggfil att arbeta med:

```bash
# Skapa arbetsmapp
mkdir ~/cli_lab && cd ~/cli_lab

# Skapa en simulerad webbserver-logg
cat > webserver.log << 'EOF'
2024-08-24 10:15:32 INFO [192.168.1.100] GET /api/users 200 0.123s
2024-08-24 10:16:45 ERROR [192.168.1.105] POST /api/login 401 0.045s
2024-08-24 10:17:12 INFO [192.168.1.100] GET /api/products 200 0.089s
2024-08-24 10:18:33 WARN [192.168.1.102] GET /api/users 429 2.341s
2024-08-24 10:19:44 INFO [192.168.1.101] POST /api/orders 201 0.234s
2024-08-24 10:20:15 ERROR [192.168.1.105] GET /admin 403 0.012s
2024-08-24 10:21:28 INFO [192.168.1.103] GET /api/products 200 0.156s
2024-08-24 10:22:39 ERROR [192.168.1.104] POST /api/payment 500 1.234s
2024-08-24 10:23:41 INFO [192.168.1.100] GET /api/users 200 0.078s
2024-08-24 10:24:52 WARN [192.168.1.102] GET /api/orders 408 5.123s
2024-08-24 10:25:53 INFO [192.168.1.101] POST /api/orders 201 0.234s
2024-08-24 10:26:54 ERROR [192.168.1.105] GET /admin 403 0.012s
2024-08-24 10:27:55 INFO [192.168.1.103] GET /api/products 200 0.157s
2024-08-24 10:28:56 ERROR [192.168.1.104] POST /api/payment 500 1.235s
2024-08-24 10:29:57 INFO [192.168.1.100] GET /api/users 200 0.079s
2024-08-24 10:30:58 WARN [192.168.1.102] GET /api/orders 408 5.124s
2024-08-24 10:31:59 INFO [192.168.1.101] POST /api/orders 201 0.235s
2024-08-24 10:32:00 ERROR [192.168.1.105] GET /admin 403 0.013s
2024-08-24 10:33:01 INFO [192.168.1.103] GET /api/products 200 0.158s
2024-08-24 10:34:02 ERROR [192.168.1.104] POST /api/payment 500 1.236s
2024-08-24 10:35:03 INFO [192.168.1.100] GET /api/users 200 0.080s
2024-08-24 10:36:04 WARN [192.168.1.102] GET /api/orders 408 5.125s
2024-08-24 10:37:05 INFO [192.168.1.101] POST /api/orders 201 0.236s
2024-08-24 10:38:06 ERROR [192.168.1.105] GET /admin 403 0.014s
2024-08-24 10:39:07 INFO [192.168.1.103] GET /api/products 200 0.159s
2024-08-24 10:40:08 ERROR [192.168.1.104] POST /api/payment 500 1.237s
2024-08-24 10:41:09 INFO [192.168.1.100] GET /api/users 200 0.258s
2024-08-24 10:42:10 WARN [192.168.1.102] GET /api/orders 408 5.126s
2024-08-24 10:43:11 INFO [192.168.1.101] POST /api/orders 201 0.237s
2024-08-24 10:44:12 ERROR [192.168.1.105] GET /admin 403 0.022s
2024-08-24 10:45:13 INFO [192.168.1.103] GET /api/products 200 0.160s
2024-08-24 10:46:14 ERROR [192.168.1.104] POST /api/payment 500 1.238s
2024-08-24 10:47:15 INFO [192.168.1.100] GET /api/users 200 0.278s
2024-08-24 10:48:16 WARN [192.168.1.102] GET /api/orders 408 5.127s
2024-08-24 10:49:17 INFO [192.168.1.101] POST /api/orders 201 0.534s
2024-08-24 10:50:18 ERROR [192.168.1.105] GET /admin 403 0.015s
2024-08-24 10:51:19 INFO [192.168.1.103] GET /api/products 200 0.161s
2024-08-24 10:52:20 ERROR [192.168.1.104] POST /api/payment 500 1.239s
2024-08-24 10:53:21 INFO [192.168.1.100] GET /api/users 200 0.279s
2024-08-24 10:54:22 WARN [192.168.1.102] GET /api/orders 408 5.128s
2024-08-24 10:55:23 INFO [192.168.1.101] POST /api/orders 201 0.238s
2024-08-24 10:56:24 ERROR [192.168.1.105] GET /admin 403 0.016s
2024-08-24 10:57:25 INFO [192.168.1.103] GET /api/products 200 0.162s
2024-08-24 10:58:26 ERROR [192.168.1.104] POST /api/payment 500 1.240s
2024-08-24 10:59:27 INFO [192.168.1.100] GET /api/users 200 0.081s
2024-08-24 11:00:28 WARN [192.168.1.102] GET /api/orders 408 5.129s
2024-08-24 11:01:29 INFO [192.168.1.101] POST /api/orders 201 0.239s
EOF

```

---

## Del 2: Grundläggande analys (20 min)

### Uppgift 2.1: Räkna fel och varningar
Skapa kommandon som räknar olika typer av loggmeddelanden:

```bash
# Räkna ERROR-meddelanden (använd grep + wc)
# Ditt kommando här: ________________

# Räkna WARNING-meddelanden  
# Ditt kommando här: ________________

# Skapa en sammanfattning som visar alla nivåer
# Tips: Använd grep för varje nivå och omdirigera till en rapport
```

**Målresultat:** En fil `summary.txt` med antal av varje loggtyp.

### Uppgift 2.2: Hitta långsamma requests
```bash
# Hitta alla requests som tog över 1 sekund
# Tips: Använd grep med lämpligt mönster
# Ditt kommando här: ________________

# Sortera dessa efter response-tid (längst tid först)
# Tips: Kombinera grep | sort med lämpliga flaggor
```

---

## Del 3: Avancerad filtrering (30 min)

### Uppgift 3.1: IP-adressanalys
```bash
# Extrahera alla unika IP-adresser
# Tips: Använd grep/awk för att plocka ut IP-delen, sedan sort + uniq
# Ditt kommando här: ________________

# Hitta IP-adressen som genererat flest requests
# Tips: Utöka föregående kommando med uniq -c | sort -nr
# Ditt kommando här: ________________

# Lista alla ERROR från specifik IP (192.168.1.105)
# Kombinera grep-kommandon med &&
# Ditt kommando här: ________________
```

### Uppgift 3.2: Conditional execution
```bash
# Skapa ett kommando som:
# 1. Söker efter ERROR i loggen
# 2. OM fel hittas: spara dem i error_report.txt
# 3. OM inga fel: skriv "No errors found" till rapporten
# 4. Visa antalet rader i rapporten

# Tips: Använd && och ||
# Ditt kommando här: ________________
```

---

## Del 4: Bygga skriptet (45 min)

### Uppgift 4.1: Skapa grundskriptet
Skapa filen `log_analyzer.sh`:

```bash
#!/bin/bash
# Logganalysverktyg v1.0

LOGFILE="$1"
REPORT_DIR="reports"

# Kontrollera om loggfil finns, annars avsluta
# Tips: Använd test-kommandot och || för error handling
# Din kod här: ________________

# Skapa rapport-mapp om den inte finns
# Tips: Använd mkdir med lämplig flagga && echo bekräftelse
# Din kod här: ________________

echo "Analyserar $LOGFILE..."
echo "Rapport genereras i $REPORT_DIR/"
```

### Uppgift 4.2: Lägg till analyslogik
Utöka skriptet med följande funktioner:

```bash
# Skapa olika rapporter med redirection
generate_summary() {
    echo "=== LOGG-SAMMANFATTNING ===" > "$REPORT_DIR/summary.txt"
    echo "Genererad: $(date)" >> "$REPORT_DIR/summary.txt"
    echo "" >> "$REPORT_DIR/summary.txt"
    
    # Lägg till logik för att räkna olika meddelandetyper
    # Använd >> för att lägga till i rapporten
    # Din kod här: ________________
}

generate_error_report() {
    # Skapa detaljerad felrapport
    # Använd pipes och redirection
    # Din kod här: ________________
}

generate_performance_report() {
    # Analysera långsamma requests
    # Kombination av grep, sort och head/tail
    # Din kod här: ________________
}
```

### Uppgift 4.3: Command substitution
```bash
# Lägg till dynamisk information i rapporterna
echo "Loggfil: $LOGFILE ($(wc -l < "$LOGFILE") rader)" >> summary.txt
echo "Analysperiod: $(head -1 "$LOGFILE" | cut -d' ' -f1-2) till $(tail -1 "$LOGFILE" | cut -d' ' -f1-2)"

# Använd command substitution för att skapa backup
# cp "$LOGFILE" "backup_$(date +%Y%m%d_%H%M%S).log"
```

---

## Del 5: Avancerade features (30 min)

### Uppgift 5.1: Interaktiv input
```bash
# Lägg till användarval med read
echo "Vilken typ av rapport vill du ha?"
echo "1) Sammanfattning"
echo "2) Felrapport" 
echo "3) Prestanda"
echo "4) Alla rapporter"
read -p "Välj (1-4): " choice

# Använd case-statement eller if-else med && och || operatörer
```

### Uppgift 5.2: Background processing
```bash
# För stora loggfiler, kör analysen i bakgrunden
if [ $(wc -l < "$LOGFILE") -gt 1000 ]; then
    echo "Stor loggfil detekterad. Kör analys i bakgrunden..."
    # Lägg till & för background execution
    # Din kod här: ________________
fi
```

### Uppgift 5.3: Error handling och logging
```bash
# Lägg till felhantering med stderr redirection
analyze_log() {
    grep "ERROR" "$LOGFILE" > error_temp.txt 2>/dev/null || {
        echo "Inga fel hittades i loggfilen" >&2
        return 1
    }
    
    # Använd tee för att både visa och spara
    cat error_temp.txt | tee "$REPORT_DIR/errors.txt"
    rm error_temp.txt
}
```

---

## Del 6: Testning och validering (15 min)

### Kör ditt skript:
```bash
# Gör skriptet körbart
chmod +x log_analyzer.sh

# Testa med din loggfil
./log_analyzer.sh webserver.log

# Testa error handling
./log_analyzer.sh nonexistent.log

# Testa med stor fil
./log_analyzer.sh large_webserver.log
```

### Validering:
- [ ] Skriptet hanterar missing files korrekt
- [ ] Alla rapporter genereras i reports/-mappen
- [ ] Output både visas på skärm och sparas till fil
- [ ] Command substitution fungerar för datum/tid
- [ ] Background processing fungerar för stora filer

---

## Bonusutmaningar (för de som har tid över)

1. **Real-time monitoring:**
   ```bash
   # Övervaka loggfil i realtid med tail -f
   tail -f webserver.log | grep --line-buffered "ERROR" | tee -a live_errors.log
   ```

2. **Email-notifikationer:**
   ```bash
   # Skicka email om kritiska fel hittas (simulerat)
   critical_errors=$(grep -c "500\|503" "$LOGFILE")
   [ "$critical_errors" -gt 5 ] && echo "ALERT: $critical_errors kritiska fel!" | mail -s "Server Alert" admin@company.com
   ```

3. **JSON-rapport:**
   ```bash
   # Generera JSON-format för API-integration
   echo "{\"errors\": $(grep -c ERROR "$LOGFILE"), \"timestamp\": \"$(date -Iseconds)\"}" > report.json
   ```

---

## Lösningsförslag

Se separat fil `solutions.md` för kompletta lösningar och förklaringar.

## Lärdomar
Efter denna lab kan du:
- Använda pipes (`|`) för att koppla kommandon
- Hantera in/ut-put med `>`, `>>`, `<`, `2>`
- Styra kommandoflöde med `&&`, `||`, `;`
- Använda command substitution med `$()` och backticks
- Bygga användbara shell-scripts med felhantering
- Kombinera alla operatörer för komplex databehandling