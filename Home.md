Welcome to the googleglass-rally wiki!

TODO:
* ouvrir une nouvelle activité avec gesture sensor
* réaliser une activité avec une vue XML
* comment communiquer entre google glass et téléphone
* use cases --> maquettes --> structure de code

![](https://framapic.org/dlvcA0JdrZXm/itD6V0qDdth1)

Désinstaller une app Glass:

``` bash
adb shell
pm list packages | grep -i rally # list all apps that contains rally
pm uninstall com.xxx.xxx
```