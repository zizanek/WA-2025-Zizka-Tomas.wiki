## Editace záznamu v DB na frontendu

**Update (editace) záznamu** je z CRUD operací nejnáročnější implementovat.  

### Proč?

Na rozdíl od jednoduchého přidání nebo výpisu dat musíme při editaci řešit několik klíčových kroků:

1. **Načtení dat do formuláře**  
   Před samotnou editací potřebujeme získat stávající data z databáze a předvyplnit jimi formulář. Uživatel tak může upravit jen některé hodnoty, zatímco ostatní zůstanou nezměněné.

2. **Identifikace konkrétního záznamu**  
   Každý záznam v databázi musí mít unikátní identifikátor (typicky `id`), podle kterého poznáme, který záznam chceme upravit. Tento identifikátor musí být bezpečně přenesen z výpisu záznamů do editačního formuláře (např. pomocí URL parametru nebo skrytého inputu v HTML).

3. **Validace dat**  
   Před odesláním změn zpět do databáze je třeba nová data validovat – zkontrolovat, zda jsou v očekávaném formátu, zda nejsou prázdná, a případně zda nedojde k duplicitě.

4. **Zpracování formuláře a aktualizace v databázi**  
   Po odeslání formuláře se data zpracují v PHP skriptu, který provede SQL dotaz `UPDATE`. Je nutné dát pozor, aby byl dotaz bezpečný (ideálně s využitím **prepared statements** pro ochranu proti SQL injection).

5. **Zpětná vazba pro uživatele**  
   Po úspěšné aktualizaci je vhodné uživatele informovat, že změna proběhla v pořádku, případně zobrazit chybu v případě neúspěchu.

---

## Postup, jak implementovat editaci

