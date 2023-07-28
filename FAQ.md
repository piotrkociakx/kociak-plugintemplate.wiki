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
to tyle! komenda zostala dodana