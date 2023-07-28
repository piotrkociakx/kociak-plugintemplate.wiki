# Jak dodać własne komendy i je zarejstrować?

Stwórz nową klase w pakiecie **commands** i następnie nazwijcie ją jak chcecie następnie skopiujcie kod klasy TestCommand i wklejcie go do nowej klasy następnie zmien w tej linijce TestCommand na nazwe waszej klasy (linijka 11):
```java
public class TestCommand implements CommandExecutor {
```

i tak samo zrób z tą linijką (linijka 16):
```java
public TestCommand(JavaPlugin plugin, FileConfiguration config) {
```
i teraz w linijce tej linijce (linijka 19):
```java
plugin.getCommand("testkomenda").setExecutor(this);
```
zmiencie testkomenda na komende w która ma być zarejstrowana (np. pomoc) bez /

jesli komenda ma mieć uprawnienie to zmien w tej linijce (linijka 31) testpermisja na twoje uprawnienie np. twojplugin.pomoc a jeśli nie chcesz aby komenda wyamgała uprawnienia to usun całą linijke od 31 do 34:
```java
if(!player.hasPermission("testpermisja")) {
    player.sendMessage(ChatHelper.colored("&cNie posiadasz wymaganych permisji!"));
    return false;
}
```
i tam gdzie jest skomentowane:
```java
// Kod komendy
```
tam masz zacząć pisać kod komendy i ważne aby zostawić na końcu:
```java
return true;
```
następnie aby komenda działała należy ją dodać do plugin.yml który znajduje się w resources w taki sposob:
```yaml
commands:
  komenda:
    description: opis komendy
    aliases:
    - skrotkomendy1
    - skrotkomendy2
```
następnie zarejstruj komende w głównej klasie pluginu importując ją:
```java
import pl.piotrkociakx.template.commands.*;
```
następnie wpsujesz gdzies po:
```java
    public void onEnable() {
```
masz dwie możlwiości:
1. twoj plugin ma pare komend i chcesz aby komende dało się włączać i wyłączać w configu
2. twoj plugin ma jedną komende i nie chcesz aby ten komendy dało się wyłączać

metoda 1:

wklejasz to:
```java
registerCommand("komenda1.enabled", "komenda1",new TestCommand(this, getConfig()));
```
"komenda1.enabled" zmieniasz na ścieżke boolena z configu który decyduje czy ma być ona włączona np.
```yaml
komenda1:
  enabled: true
```
tam gdzie pisze "komenda1" zmieniasz ją na nazwe komendy np. pomoc

i tam gdzie pisze TestCommand wpisujesz nazwe klasy komendy którą chcesz zarejstrować

metoda 2:
wpisujesz poprostu:
```java
new TestCommand(this, getConfig()
```
i zmieniasz TestCommand na nazwe klasy gdzie jest komenda

**To tyle! komenda zostala dodana**