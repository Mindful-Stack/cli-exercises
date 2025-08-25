# CLI Äventyr - Praktisk Övning

**Uppskattad tid:** 1-3 timmar   
**Svårighetsgrad:** Nybörjare  
**Syfte:** Lära grundläggande filhantering och navigering i kommandotolken

---

## Före du börjar
**Windows-användare:** Öppna valfri terminal med **Git Bash** som shell  
**Mac/Linux-användare:** Öppna Terminal *(zsh eller bash, båda fungerar)*  
- Se till att du är i din hemkatalog (`cd ~`)
- Skriv kommandon exakt som de visas
- Om något går fel, fråga om hjälp! (fråga först en klasskamrat)

---

## 1. Bygg Din Bas
Skapa projektstrukturen för ditt äventyr:
```bash
mkdir -p aventyr/{start,mystik,skatt}
cd aventyr
```
**Kontrollera att det fungerade:** `ls -la`

---

## 2. Skapa Testfiler
Först skapar vi innehåll att arbeta med:
```bash
cd ~
echo "Detta är min dagbok" > dagbok.txt
echo "Hemlig skattkarta finns här" > karta.txt
echo "Vanlig anteckning" > anteckningar.txt
```
**Kontrollera:** `ls *.txt`

---

## 3. Flytta Till Start
Flytta dagbok.txt från din hemkatalog till mappen start:
```bash
cd ~/aventyr
mv ~/dagbok.txt start/
```
**Kontrollera:** `ls start/`

---

## 4. Dela Hemligheten
Skapa en ledtråd i mystik och flytta den till skatt:
```bash
echo "Skatten finns där X markerar platsen" > mystik/ledtrad.txt
cd mystik
mv ledtrad.txt ../skatt/
```
**Kontrollera:** `ls ../skatt/`

---

## 5. Skapa En Karta
Dokumentera din mappstruktur:
```bash
cd ~/aventyr
ls -1 > karta.txt
cat karta.txt
```

---

## 6. Sök och Rädda
Hitta alla filer med "hemlig" i innehållet:
```bash
echo "Detta är en hemlig kod: ABC123" > mystik/hemlig_kod.txt
echo "Hemlig information om skatten" > start/hemlig_info.txt
grep -l "hemlig" */*.txt | xargs -I {} mv {} skatt/
```
**Kontrollera:** `ls skatt/`

---

## 7. Kod och Kryptera
Lägg till kodad information:
```bash
cd skatt
echo "Skatten finns vid koordinat: ROT13(gernfher)" >> ledtrad.txt
cat ledtrad.txt
```

---

## 8. Bygg Ett Labb
Skapa laboratorium för experiment:
```bash
cd ~/aventyr
mkdir labb
mv start/* labb/ 2>/dev/null
```
**Kontrollera:** `ls labb/` och `ls start/`

---

## 9. Experimentera
Dokumentera dina experiment:
```bash
cd labb
cat > experiment.txt << 'EOF'
Experiment 1: Testade mv-kommandot
Experiment 2: Använde grep för att hitta filer  
Experiment 3: Skapade mappstrukturer
EOF
cat experiment.txt
```

---

## 10. Dölja Mystik
Lär dig om dolda filer:
```bash
cd ~/aventyr
mv mystik .dold_mystik
ls
ls -a
```
**Notera skillnaden mellan `ls` och `ls -a`**

---

## 11. Återvänd Till Start
Flytta tillbaka experimentfiler:
```bash
mv labb/* start/ 2>/dev/null
```
**Kontrollera:** `ls start/` och `ls labb/`

---

## 12. Rensa Skattkammaren
Töm skatt-mappen utan att radera själva mappen:
```bash
rm skatt/* 2>/dev/null
ls skatt/
```

---

## 13. Skapa Arkiv
Komprimera start-mappen:
```bash
tar -czf start_backup.tar.gz start/
ls -lh start_backup.tar.gz
```

---

## 14. Tidsbaserad Sökning
Hitta filer skapade idag:
```bash
find . -type f -mtime 0
```

---

## 15. Säkerhetskopiera Äventyret
Skapa fullständig backup:
```bash
cd ~
cp -r aventyr aventyr_backup
```
**Kontrollera:** `ls -la aventyr_backup/`

---

## 16. Säkra Skatten
Flytta skatter till säkerhetsvalv:
```bash
cd ~/aventyr
mkdir sakerhet
echo "Guld och ädelstenar" > skatt/guld.txt
echo "Forntida mynt" > skatt/mynt.txt
mv skatt/* sakerhet/ 2>/dev/null
```
**Kontrollera:** `ls sakerhet/`

---

## 17. Återställ Mystik
Återställ den dolda mappen:
```bash
mv .dold_mystik mystik
ls -la | grep mystik
```

---

## 18. Skapa Portal
Använd symboliska länkar:
```bash
cd ~
ln -s ~/aventyr/skatt portal_till_skatt
ls -la portal_till_skatt
```

---

## 19. Städa Upp Laboratoriet
Ta bort labb-mappen helt:
```bash
cd ~/aventyr
ls labb/
rm -rf labb/
```
**Kontrollera att den är borta:** `ls labb/`

---

## 20. Avsluta Äventyret
Städa upp helt:
```bash
cd ~
rm portal_till_skatt 2>/dev/null
echo "Innehåll innan borttagning:"
find aventyr -type f
rm -rf aventyr/
ls aventyr/ 2>/dev/null || echo "✅ Äventyret är avslutat!"
```

---

## Reflektion
**Svara på dessa frågor när du är klar:**

1. Vilka kommandon använde du för att navigera mellan mappar?
2. Vad är skillnaden mellan `mv` och `cp`?
3. Varför visas inte dolda filer med vanligt `ls`-kommando?
4. Vad händer om du försöker ta bort en fil som inte finns?
5. Hur kan symboliska länkar vara användbara i praktiken?

---

## Kommandon du lärt dig
| Kommando | Vad det gör |
|----------|-------------|
| `mkdir -p` | Skapar mappar och undermappar |
| `mv` | Flyttar eller byter namn på filer |
| `cp -r` | Kopierar mappar rekursivt |
| `ls -la` | Listar alla filer inklusive dolda |
| `find` | Söker efter filer |
| `grep -l` | Hittar filer som innehåller text |
| `tar -czf` | Skapar komprimerat arkiv |
| `ln -s` | Skapar symbolisk länk |
| `rm -rf` | Tar bort mappar och innehåll |

**Bra jobbat! Du har nu lärt dig grunderna i filhantering via kommandotolken.**

---
