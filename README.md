# Megerősítéses Tanulás - Évvégi Projekt

## Projektleírás

A projektben a Gymnasium LunarLander-v3 környezetét használtam, amelyben egy leszállóegységet kell biztonságosan landoltatni a kijelölt leszállóhelyre. 
A megfigyelés nyolc számból áll: ezek a leszállóegység helyzete, sebessége, dőlésszöge és szögsebessége, valamint az, hogy a két leszállóláb érintkezik-e a talajjal. 
Négy lehetséges akció van: az ágens nem használ hajtóművet, bekapcsolja a bal vagy a jobb oldalhajtóművet, vagy a főhajtóművet használja. 
A környezet a jó leszállást jutalmazza, a hajtóműhasználatot, a nagy sebességet, a dőlést és a zuhanást pedig bünteti. 
A feladatot általában akkor tekintik megoldottnak, ha az ágens átlagosan legalább 200 pontot ér el.

## Megvalósítás

Két modellt hasonlítottam össze, a DQN-t és a PPO-t, mindkettőt a Stable-Baselines3 könyvtár MlpPolicy megvalósításával. Fontos, hgoy mind a két modellet úgyanúgy teszteltem,
100 epizódon futtattam őket, ezen epizódok seedjei 1000-től 1099-ig tartottak. Tanítási seed mindekét esetben 42 volt. 

### DQN
A DQN-t 100 000 lépésig tanítottam a következő paraméterekkel: learning rate - 6,3e-4, learning_starts=1000, target_update_interval=250, a neurális háó pedig két, egyenként 256 egységből álló rejtett rétegt kapott.
Tanítás 5 percig tarott.

#### Teszt-eredmények:

- Átlagos pont: -23,64
- Szórás: 22,93
- Medián: -23,7
- Legjobb epizód: 21,08
- Legrosszabb epizód: -86,45

Ez azt mutatja, hogy a modell viszonylag következetesen teljesített, mert a szórása nem volt nagy, de valójában nem tanult meg rendesen leszállni. Inkább elkerülte a nagyon rossz, nagy negatív pontszámokat, viszont a 200 pontos küszöböt egyszer sem közelítette meg.

#### Videó
[dqn.mp4](videos%2Fdqn.mp4)

#### Hugging Face Repo
https://huggingface.co/LeventeTasy/LunarLander_DQN

### PPO 
A PPO során négy párhuzamos környezetet használtam, és 600 000 lépésig tanítottam. A tanítása viszonylag sok ideig, körübelül 18 percig tartott.

### Teszt-eredmények:

- Átlagos pont: 192,64
- Szórás: 94,81
- Medián: 239,01
- Legjobb epizód: 304,57
- Legrosszabb epizód: -40,97

Az átlag ugyan kicsit a 200 pontos küszöb alatt maradt, de a medián és a sikerarány alapján egyértelmű, hogy a PPO az epizódok többségében sikeresen leszállt. Maradtak rosszabb epizódok is, ezért a modell nem volt teljesen megbízható, de a DQN-hez képest sokkal jobban megtanulta a feladatot.

#### Videó
[ppo.mp4](videos%2Fppo.mp4)

#### Hugging Face Repo
https://huggingface.co/LeventeTasy/LunarLander_PPO

### Jutalommódosítás

A jutalommódosításos kísérletben a PPO-t erősebb üzemanyag-büntetéssel tanítottam. Az eredeti környezetben a főhajtómű használata lépésenként −0,3, az oldalhajtóműveké pedig −0,03 pont büntetést ad. Egy saját Gymnasium-wrapperrel ehhez további −0,2, illetve −0,02 pontot adtam hozzá. 
Azt vártam, hogy az ágens így takarékosabban használja majd a hajtóműveket, bár az is benne volt, hogy a túlzott takarékosság miatt későn korrigál, és emiatt rosszabbul száll le. 

A módosított modellt ugyanúgy 600 000 lépésig tanítottam, négy környezettel, a tanítás pedig körübelül 11 percig tartott. 

### Teszt-eredmények:

- Átlagos pont: 125,26
- Szórás: 122,03
- Medián: 189,38
- Legjobb epizód: 252,25
- Legrosszabb epizód: -177,4

Ez jóval gyengébb a módosítatlan PPO 192,64 pontos átlagánál és 74%-os sikerarányánál. 
Szerintem ez arra utal, hogy az erősebb büntetés egyes helyzetekben túlzottan visszafogta a szükséges hajtóműhasználatot. 
A kísérlet alapján tehát az erősebb üzemanyag-büntetés nem javította a teljesítményt, hanem kevésbé megbízhatóvá tette a leszállást. 

#### Videó
[ppo_reward.mp4](videos%2Fppo_reward.mp4)

#### Hugging Face Repo
https://huggingface.co/LeventeTasy/LunarLander_PPO_FuelReward

## Összefoglalás, tanulság

Összességében a PPO sokkal jobban teljesített a DQN-nél. 
A DQN egyetlen teszt epizódban sem érte el a 200 pontot, míg a PPO az epizódok majdnem háromnegyedében sikeres volt. 
Azt viszont figyelembe kell venni, hogy a két modell nem ugyanannyi lépésig tanult: a DQN 100 000, a PPO pedig 600 000 lépést kapott, ráadásul a PPO négy párhuzamos környezetet használt. 
Ezért az eredmény nem csak az algoritmusok közötti különbséget mutatja, hanem a tanítási beállítások hatását is. 
