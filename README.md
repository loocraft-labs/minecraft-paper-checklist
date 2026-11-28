# Checklista optymalizacji i bezpieczeństwa serwera Minecraft (Paper / Purpur)

Praktyczna lista kontrolna przygotowana przez **[LooCraft Labs](https://loocraft.pl)** dla administratorów serwerów **Paper**, **Purpur** oraz sieci **Velocity**. Pomaga utrzymać stabilne **20 TPS**, ograniczyć zużycie CPU/RAM i zamknąć najczęstsze luki w uprawnieniach.

---

## 1. Silnik Paper / Purpur i konfiguracja świata
- [ ] **Użyj Paper lub Purpur** (zamiast czystego Spigota/Vanilla) i utrzymuj aktualny build dla swojej wersji Minecrafta.
- [ ] **Skonfiguruj `simulation-distance` i `view-distance`** w `server.properties`:
  - `simulation-distance=5`–`6` (zmniejsza obciążenie CPU przez AI mobów i redstone, bez obcinania zasięgu widzenia),
  - `view-distance=8`–`10` (lub `no-tick-view-distance` / konfiguracja Paper dla dalszego renderowania).
- [ ] **Ogranicz spawnowanie i aktywację bytów** w `config/paper-world-defaults.yml` oraz `bukkit.yml` (`spawn-limits`, `ticks-per`, `entity-activation-range`, `merge-radius`).
- [ ] **Włącz optymalizacje Purpur** (jeśli używasz Purpur), np. ograniczenie AI wieśniaków (`villager.lobotomize`) w zatłoczonych farmach oraz `use-alternate-keepalive`.

## 2. Pre-generacja mapy (Chunky)
- [ ] **Ustaw granicę świata** (`/worldborder set <średnica>` lub plugin granicy) przed startem serwera.
- [ ] **Wygeneruj chunki z wyprzedzeniem w pluginie Chunky**:
  - `chunky world <nazwa_świata>`
  - `chunky radius <promień>`
  - `chunky start`
- [ ] **Dotyczy to także Netheru i Endu** — generowanie nowych chunków w locie przy 30+ graczach jest jedną z najczęstszych przyczyn spadków TPS.

## 3. Flagi startowe JVM (Aikar's Flags)
- [ ] **Uruchamiaj serwer z flagami Aikara** (G1GC) dopasowanymi do Java 17/21:
  - Ustaw **identyczną wartość `-Xms` i `-Xmx`** (np. `-Xms8G -Xmx8G`), aby uniknąć dynamicznego rozszerzania sterty podczas gry.
  - Zostaw 1.5–2 GB wolnego RAM dla systemu operacyjnego i procesów poza stertą JVM.
  - Przykładowe kluczowe flagi G1GC:
    ```bash
    java -Xms8G -Xmx8G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -jar paper.jar --nogui
    ```

## 4. Diagnostyka wydajności (Spark Profiler)
- [ ] **Zainstaluj plugin `spark`** (lub korzystaj z wbudowanego profilera w nowszych wersjach Paper).
- [ ] **Monitoruj MSPT i TPS**: celuj w **20.0 TPS** oraz **MSPT poniżej 35–40 ms** pod docelowym obciążeniem graczy.
- [ ] **Zbierz profil pod realnym ruchem**:
  - `/spark profiler start --timeout 60`
  - Sprawdź na wygenerowanym raporcie, które pluginy, eventy lub typy bytów (`TileEntity`, `EntityTick`, `ChunkGeneration`) pochłaniają najwięcej czasu ticka.
- [ ] **Wykrywaj wycieki pamięci i lag-machiny**: użyj `/spark heapsummary` oraz `/spark tickmonitor`.

## 5. Hierarchia uprawnień i bezpieczeństwo (LuckPerms)
- [ ] **Zbuduj przejrzystą hierarchię grup w LuckPerms** z użyciem dziedziczenia (`parent add`) oraz wag (`weight`):
  - `default` (Gracz) → `vip` / `svip` → `helper` → `mod` → `admin` → `owner`
- [ ] **Stosuj zasadę najmniejszych uprawnień (Least Privilege)**:
  - Nie dawaj uprawnienia `*` ani statusu `OP` osobom, które nie zarządzają infrastrukturą.
  - Jawnie odbieraj wrażliwe komendy (`luckperms.*`, `op`, `deop`, `stop`, `plugman.*`, `spark.*`) na niższych rangach administracyjnych.
- [ ] **Zabezpiecz sieć i backend (Velocity / BungeeCord)**:
  - Użyj `modern` player-info-forwarding z sekretem w Velocity (`forwarding.secret`) i zablokuj porty serwerów backendowych na firewallu (lub `BungeeGuard`), aby nikt nie połączył się bezpośrednio z pominięciem proxy.
- [ ] **Regularne kopie zapasowe**: automatyczny backup światów oraz baz danych (LuckPerms, ekonomia) poza głównym serwerem.

---

## Potrzebujesz pełnego audytu lub gotowej paczki?
Sprawdź ofertę **LooCraft Labs** — konfiguracja serwerów Minecraft (Paper / Purpur / Velocity), serwerów Discord oraz szczegółowe audyty bezpieczeństwa i wydajności:
👉 **Cennik i pakiety usług:** https://loocraft.pl/cennik/
