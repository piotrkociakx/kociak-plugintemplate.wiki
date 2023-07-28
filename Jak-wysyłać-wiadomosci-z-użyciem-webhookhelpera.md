# jak wykorzystać webhookhelpera?

webhookhelper to prosty helper do wysyłania webhookow np na discordzie

jak to działa?

na początku upewnij się czy masz zaimportowanego webhookhelpera:
```java
import pl.piotrkociakx.template.helpers.WebhookHelper;
```
nastepnie tam gdzie ma się wywołać kod z wysłania webhooka wpisujesz
```java
String webhookUrl = "https://twój-adres-url-webhooka";
WebhookHelper webhookHelper = new WebhookHelper(webhookUrl);
```
i tam dalej jeżeli wysłanym webhookiem ma być embed na discordzie to wpisujesz:
```java
String title = "tytul embeda";
String description = "opis embeda";
String colorHex = "#FF5733"; // Zmień na wybrany kolor podany na https://gist.github.com/thomasbnt/b6f455e2c7d743b796917fa3c205f812
webhookHelper.sendEmbed(title, description, colorHex); // wyslij embeda
```
jednak jesli chcesz wyslac zwykla wiadomosc uzyj tego kodu:
```java
String webhooktext = "wiadomosc wyslana przez webhooka";
webhookHelper.sendMessage(webhooktext);
```