# Jak dodać własne komendy i je zarejstrować?

Stwórz nową klase w pakiecie **commands** i następnie nazwijcie ją jak chcecie następnie skopiujcie kod klasy TestCommand i wklejcie go do nowej klasy następnie zmien w tej linijce TestCommand na nazwe waszej klasy (linijka 11):

_public class TestCommand implements CommandExecutor {_

i tak samo zrób z tą linijką (linijka 16):

_   public TestCommand(JavaPlugin plugin, FileConfiguration config) {_

i teraz w linijce tej linijce (linijka 19):

_        plugin.getCommand("testkomenda").setExecutor(this);_

zmiencie testkomenda na komende w która ma być zarejstrowana (np. pomoc) bez /

jesli komenda ma mieć uprawnienie to zmien w tej linijce (linijka 31) testpermisja na twoje uprawnienie np. twojplugin.pomoc a jeśli nie chcesz aby komenda wyamgała uprawnienia to usun całą linijke od 31 do 34:

_        if(!player.hasPermission("testpermisja")) {_
            _player.sendMessage(ChatHelper.colored("&cNie posiadasz wymaganych permisji!"));_
            _return false;_
        _}_

i tam gdzie jest skomentowane:
        // Kod komendy
tam masz zacząć pisać kod komendy i ważne aby zostawić na końcu:

_        return true;_

następnie aby komenda działała należy ją dodać do plugin.yml który znajduje się w resources w taki sposob:
commands:
  komenda:
    description: opis komendy
    aliases:
    - skrotkomendy1
    - skrotkomendy2

to tyle! komenda zostala dodana
