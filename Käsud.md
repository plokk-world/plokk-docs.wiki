# Serveri käsud mängijatele

### Liikmed

Serveriga ühinemisel antakse mängijale liikme staatus ning luuakse talle maailm.
Maailma loomisel võetakse arvesse registreerimisvormi andmeid ning mängijale
antakse ligipääs tema tiimi maailmale. Juhul, kui tiimi andmed puuduvad, siis
luuakse maailm mängija nimega, AGA antud maailmale tehakse märge, et see ei
osale ehitusvõistlusel. Võistluse osalemiseks tuleb täita [registreerimisvorm](https://drive.google.com/open?id=1ZGONFoAgCDK2IJfl0AzsvXnEiBhGpa3N6lSE5SiNfP4).
Registreerimisandmed kantakse serverisse üle kord päevas. Kui on soov
erakorraliseks registreerimisandmete uuendamiseks, siis selleks tuleks pöörduda
[Discordis](https://discord.com/invite/F44sYSH) administraatori poole.

Liige saab ehitada ainult maailmas, millele ta ligi pääseb.

* `/list` - näitab serveris olevaid mängijaid.
* `/mvlist` - näitab maailmu, millele ta ligi pääsed.
* `/mvtp <maailm>` - saad ennast teleportida maailma, millele ligi pääsed.
* `/mvspawn` - telepordib sind maailma spawni.
* `/time`, `/day`, `/night` - saab muuta maailma aega, aga ainult enda maailmas.
* `/w`, `/m`, `/t`, `/pm`, `/emsg`, `/epm`, `/tell`, `/etell`, `/whisper`, `/ewhisper` - privaatsõnum mängijale.
* `/msgtoggle` - mängija privaatsõnumite sisse/välja lülitamine.
* Lubatud [WorldEdit](https://worldedit.enginehub.org/en/latest/commands/) käsud: `//copy`, `//cut`, `//paste`, `//flip`, `//rotate`, `/clearclipboard`, `//move`, `//wand`, `/tool none (/none)`, `/tool navwand (/navwand)`, `/tool selwand (/selwand)`, `//pos1`, `//pos2`, `//hpos1`, `//hpos2`, `//chunk`, `//contract`, `//shift`, `//outset`, `//inset`, `//size`, `//expand`, `/undo`, `/redo`
