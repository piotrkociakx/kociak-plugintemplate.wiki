# Jak wykorzystywać chathelpera?

chathelper służy do kolorowania wiadomosci za pomocą znaku &

na początku upewnij się czy importujesz chathelpera:
```java
import pl.piotrkociakx.template.helpers.ChatHelper;
```
gdy go importujesz aby używać go dodaj go w miejsce wyslania wiadomosci np. tutaj:
```java
player.sendMessage(ChatHelper.colored("&aTwoja wiadomosc"));
```
można go wykorzystywać z każdą minecraftową wiadomoscią w tym title, subtitle itp wystarczy dodać
```java
ChatHelper.colored()
```
aby działało