# Pescallunes · El guió

La història sencera del joc, de la primera escena a la darrera, tal com és al codi (4/12/2026). Els diàlegs són els
del joc (`World.kt` i `GameView.kt`); quan un text canviï allà, cal canviar-lo també aquí. Entre parèntesis, la marca
de la partida (`flag`) que obre cada pas.

---

## Els personatges

| Qui | Què hi fa |
|---|---|
| **Tu**, l'aprenent del molí | Tornes de la vila la vigília de la Festa Major de Torelló i vols pescar la lluna. Al joc et diuen «pescallunes». |
| **La Roser**, la molinera | Et deixa el cove, t'explica què ha passat i t'ensenya a caçar criatures. Repeteix el que deia la seva àvia: les il·lusions també ajuden a viure. |
| **La teva família** | A casa, a Torelló, sempre dues persones. A cada partida, a l'atzar, és una mare i un pare, dos pares o dues mares. Una et cura les criatures, i l'altra et diu que tornis per sopar. |
| **La Laia**, la rival | La tafanera de la llegenda: et veu pescar la lluna i se'n riu. Et repta sis vegades al llarg del viatge i, a poc a poc, es fa amiga teva. És fan de la Laia Sanz perquè tenen el mateix nom. |
| **El director del Museu de la Torneria** | Et dona el Quadern de criatures i la missió. |
| **Els Vigatans de la Boira** (la Colla de la Boira) | Els dolents, de broma: barret, paraigua, el «vostè» i aires de capital. Volen tots els bocins per fer-se una lluna només per a ells a la Plaça Major de Vic, «amb horari de visites». |
| **El Tinent Soler-Soler** | El cap dels Vigatans a Bellmunt. |
| **La Rosa** | La guarda del santuari de Bellmunt. Et dona el mapa d'Osona. |
| **La Pilarín Bayés** | A Vic, al Passeig. Fa de contrapès: «No tots els vigatans som així!» |
| **Els vuit mestres** | Cadascun guarda un bocí de lluna a la seva sala (vegeu l'Acte II). |
| **En Perot Rocaguinarda** | El bandoler cortès d'Oristà, al pont del Camí del Meandre. |
| **El Consell del Meandre** | La lliga, a Sant Pere de Casserres: l'Abat Oliba, en Pep Sala, en Jaume Balmes, l'Ermessenda i en Guifré. |
| **La Plenilúnia** | La lluna sencera feta criatura (tipus Llum i Fada; l'única de tipus Llum). |

**El fil**: la nit de la vigília de la Festa Major pesques la lluna al Gorg del Saule i la lluna es trenca en vuit
bocins de llum, que s'escampen per Osona. Allà on en cau un, hi neixen criatures. Si la lluna no torna a ser sencera
abans del 31 de juliol vinent, s'apagarà per sempre. Has de recuperar els vuit bocins (que fan de medalles), guanyar
la lliga i tornar a fer la lluna sencera.

**El to**: humor subtil i de la comarca. Hi ha la picabaralla de sempre entre Torelló i Vic, la boira de la Plana i
les manies dels veïns. Res de tòpics gruixuts.

---

## Pròleg · La llegenda (la pantalla del començament)

Narrador, sobre la nit, el molí i el gorg (START la salta):

1. «Fa molts anys, a Torelló, una nit d'estiu de lluna plena…»
2. Un noi que treballava al molí tornava cap a casa per la vora del Ges. Al Gorg del Saule, l'aigua era tan quieta que
   la lluna s'hi veia sencera.
3. «Si és a l'aigua, es pot pescar!» Va córrer al molí, va agafar el cove més gran i es va ficar al gorg.
4. Cada vegada que l'aixecava, la lluna se li escapava entre els forats.
5. Des de la riba, un altre noi se'n reia: «Pescallunes! Torna al molí, que la lluna no es pesca!» I des d'aleshores,
   a la gent de Torelló els diuen pescallunes.
6. Han passat molts anys. Avui és la vigília de la Festa Major, i la lluna plena torna a mirar-se al gorg… Diuen que
   si algun dia algú la pesca de debò, la lluna es trencarà.

---

## Acte I · La nit que es va trencar la lluna

### Escena 1 · El Gorg del Saule (de nit)
Comences al camí del gorg, tornant de la vila. Al gorg, la lluna plena es reflecteix a l'aigua quieta. «Si tinguessis
alguna cosa per pescar-la… Al molí hi ha un cove ben gran.»

### Escena 2 · El molí
**Roser**: «Ja ets aquí? Fa estona que t'esperem al molí!» / «Com? Que vols el cove gran? Per pescar… la lluna?! Ai, tu
i les teves il·lusions.» Et deixa el cove (`cove`).

### Escena 3 · Pescar la lluna
- Primer intent: fiques el cove sota la lluna, l'aixeques… i se t'escapa (`intent1`).
- Segon intent: «Un altre cop! Aquest cop, de pressa.» Res (`intent2`).
- Tercer intent (escena dibuixada): esperes que l'aigua s'aquieti del tot i aquest cop la lluna no s'escapa. Crac!
  Allà dalt, la lluna s'esquerda de punta a punta i es trenca en vuit bocins de llum que volen per sobre d'Osona. Dins
  el cove hi ha quedat una mica de llum, i en surten **tres criatures**: Tapuc (Planta), Braset (Foc) i Gorguet
  (Aigua). En tries una (`criatura`).

### Escena 4 · La tafanera
La **Laia** t'ha vist des de la riba, com el noi que reia a la llegenda: «Ei, pescallunes!» Agafa la criatura que
guanya la teva i et repta (primer combat). Guanyis o perdis, marxa corrent cap a Torelló: «Tothom sabrà que vas voler
pescar la lluna!» (`laia`). Mires el cel: a la lluna li falta un tros.

### Escena 5 · La Roser ho explica
**Roser**: «Així que has pescat la lluna… i s'ha trencat en vuit bocins!» / «La meva àvia deia que les il·lusions també
ajuden a viure. Però ara la feina és teva, pescallunes: has de recuperar els vuit bocins i tornar a fer sencera la
lluna.» A cada poble hi ha un mestre que en guarda un. T'ensenya a caçar: una criatura petita que ronda pel molí, per
provar-ho. Et dona 5 lluneres i 3 poms de farigola, i t'envia a Torelló, al Museu de la Torneria (`regal`).

### Escena 6 · Torelló, el Museu de la Torneria
**Director**: «Tu deus ser qui va pescar la lluna del Gorg del Saule! Tot Torelló en parla. Bé, tot Torelló i mig Vic.»
/ «Si la lluna no torna a ser sencera abans del 31 de juliol vinent, s'apagarà. Per sempre.» T'ha tornejat les tapes
d'un quadern, de boix: el **Quadern de criatures** (`quadern`).

**La teva missió**: 1. Recuperar els 8 bocins de la lluna. 2. Omplir el quadern amb totes les criatures d'Osona.

La primera sala és a Manlleu, al sud, però la Colla de la Boira ha tancat el camí per ordre de Bellmunt. La Sala del
Ter, aquí a Torelló, és l'última: en Segimon només rep qui ja en porta set. (El porter de la sala diu que en Segimon
és a l'Ajuntament, en una reunió pel tema dels pisos ocupats del poble, «i això va per llarg».)

### Escena 7 · La Vall del Ges i el Camí de Sant Pere
Al nord de Torelló: herba alta, excursionistes i pescadors que et repten, i el primer **Vigatà de la Boira**: «Miri qui
tenim aquí: qui va voler pescar la lluna. A Vic ja en parlem, a la sortida de missa.» / «A Vic les llunes no se'ns
trenquen. Les cuidem.» Quan el guanyes: «Ho deixarem en empat tècnic. A Vic diré que plovia.»

### Escena 8 · Bellmunt
Al santuari, el **Tinent Soler-Soler**: «Aquest bocí estarà molt millor en una vitrina a Vic, amb una placa i horari de
visites. De dimarts a diumenge.» Quan el guanyes: «Inacceptable. En faré un informe. Retirada! Tothom a Manlleu… i
traieu la barrera del camí, que hi hem de passar nosaltres!» (`cami_manlleu`).

La **Rosa**, la guarda del santuari, et vol provar. Després et fa mirar per la finestra: «Allò blanc, a baix, és la
boira de la Plana. I al mig, Vic.» / «Els de la Colla de la Boira volen tots els bocins per fer-se una lluna només per
a ells, a la plaça Major. I la resta, a les fosques.» Et dona el **mapa d'Osona** (`mapa`).

---

## Acte II · Els vuit bocins

Cada sala és en un poble i el seu mestre és una persona real, històrica o d'ara. Guanyar-lo dona un bocí: el bocí puja
al cel girant i encaixa a la lluna amb juntes daurades. Cada camí nou s'obre amb el bocí anterior.

### 1 · Manlleu, Can Sanglas · Mestre Llucià Ferrer (Vent) → `boci1`
- **El camí**: el Camí del Ter, sortint pel sud de Torelló. Segon combat amb la **Laia**, que s'ha assabentat que hi
  ha una pilot de motos que es diu Laia Sanz, com ella: «Doncs jo seré igual de ràpida.»
- **Llucià**: «Bona tarda i benvinguts al programa! …Ai, no, que això no és la tele.» / «El primer bocí de lluna el
  tinc jo. Vinga, que el públic espera!»
- **Després**: «A Manlleu sempre hi ha vent… i bon humor.» La sala següent és a Roda, Ter avall.

### 2 · Roda de Ter, La Blava · Mestre Miquel Martí i Pol (Normal) → `boci2`
- **El poble**: s'hi entra pel pont vell. Tercer combat amb la **Laia**: «Fa una hora que t'espero. Bé, cinc minuts,
  però se m'han fet llargs.»
- **Miquel**: hi va entrar a treballar als catorze anys. «Entre teler i teler hi cabien paraules. I les paraules, com
  el Ter, troben el camí a poc a poc.» / «Guanya'l amb calma: les presses no han escrit mai res de bo.» (No cita cap
  poema.)

### 3 · Folgueroles, la Casa Museu · Mestre Jacint Verdaguer (Roca) → `boci3`
- **Jacint**: «Aquí hi vaig néixer, l'any 1845, i d'aquests camps i d'aquestes fonts en vaig fer versos.» / «Les
  muntanyes ensenyen paciència.»
- **Després**: «Tens peus de muntanyenc i cor de poeta, encara que no ho sàpigues.» Cap al sud: Taradell.

### 4 · Taradell, Ràdio Taradell · Mestre Albert Om (Planta) → `boci4`
- **El camí**: el Camí del Castell.
- **Albert** t'entrevista com si fossis a la ràdio: «Avui tenim a l'estudi qui va pescar la lluna. Com estàs? No cal
  que contestis, és ràdio.» / «Si fossis un arbre, quin series? Pensa-t'ho durant el combat.»
- **Després**: «La resposta bona era "un pi". Aquí sempre és un pi.» Ara pots pujar a Viladrau: «Porta jersei, que al
  Montseny refresca.»

### 5 · Viladrau, la Sala de la Castanya · Mestre Martí Genís i Aguilar (Sinistre) → `boci5`
- **El camí**: el Camí de Viladrau, entre castanyers.
- **Martí**: «Totes les meves històries tenen un capítol difícil. Aquest combat serà el teu.»
- **Després**: «Si mai escric una novel·la de pescallunes, hi sortiràs. Amb el nom canviat, això sí: costum
  d'escriptor.» T'envia a Seva, a una sala on la boira no deixa veure res.

### 6 · Seva, la Sala de la Boira · Mestra Laia Sanz (Gel, la boira) → `boci6`
- **El camí**: el Camí de Seva, de Taradell cap a ponent, entre alzines i pins. Hi ha un Vigatà que diu que la boira
  «la fem a Vic; aquí només la tenim en dipòsit».
- **El poble**: quart combat amb la **Laia**: «La mestra d'aquí és la Laia Sanz! Tenim el mateix nom. Ella fa trial i
  el Dakar; jo, de moment, et guanyo a tu.» I després: «Demana-li una foto signada, que jo no m'hi atreveixo.»
- **Laia Sanz**: «Al trial i al Dakar he après una cosa: quan no veus el camí, mira on poses la roda.» / «L'hauràs de
  guanyar sense posar el peu a terra!»
- **Després**: «Ara, cap a Vic. Diuen que allà la boira la volen tancar en una vitrina. La boira no es tanca: es
  travessa.»

### 7 · Vic, La Central · El cap de colla dels Sagals d'Osona (Roca) → `boci7`
- **Com s'hi arriba**: la primera vegada, només per Folgueroles, pel Camí de la Plana («a Vic s'hi entra per la porta
  gran»). Els camins de Manlleu i de Roda els tallen els Vigatans fins que tens aquest bocí.
- **La ciutat**: és plena de Vigatans de la Boira («Vostè és a la plaça més gran de la comarca. Ho dic perquè ho
  sàpiga, no per res.»).
- **La Pilarín Bayés**, al Passeig: «No tots els vigatans som com els de la Colla de la Boira, eh? N'hi ha que
  dibuixem, i que no volem la lluna per a nosaltres sols.»
- **El cap de colla**: «Aquí fem castells: força, equilibri, valor i seny. Un castell aguanta si cadascú fa la seva
  feina. Les teves criatures, igual.» Només hi combat qui porta sis bocins.
- **Després**: «Carregat i descarregat!» / «Ara et queda l'últim, a Torelló, a la Sala del Ter.»

### 8 · Torelló, la Sala del Ter · Mestre Segimon Serrallonga (Aigua) → `boci8`
- **La sala**: s'obre quan portes set bocins (`set_bocins`); abans, l'aprenent Marc.
- **Segimon**: «Tota la vida he traduït poetes. I sé que, a vegades, el que importa no és la paraula, sinó el que vol
  dir.» / «Tu vas voler pescar la lluna. Doncs ara veurem si saps tornar-la a fer sencera!»
- **Després**: «Amb aquest, ja els tens tots vuit. Ara, la lliga: el Consell del Meandre, a Sant Pere de Casserres.
  Ves a Roda i agafa el camí de llevant, vora el Ter.»

---

## Acte III · El Consell del Meandre

### Escena 1 · El Camí del Meandre
- **El camí**: surt de Roda cap a llevant, només amb els vuit bocins (`boci8`), i el Ter el travessa per un pont.
- **Al pont, en Perot Rocaguinarda**:
  - «Quiet aquí! Sóc en Perot Rocaguinarda, d'Oristà. Perot lo Lladre, per als amics.»
  - «Fa quatre-cents anys, aquests camins eren meus. Un escriptor de Castella em va posar en un llibre, amb un cavaller
    esbojarrat i el seu escuder. Diu que jo era un bandoler cortès.»
  - «I ho sóc: no et robaré res. Només vull veure com combats.»
  - Si el guanyes, et regala tres lluneres blaves. «En Serrallonga, el de Viladrau? Va venir després. Bon noi, però li
    faltava estil.»
- **L'excursionista Montse**, que baixa dels Cingles de Tavertet.
- **Cinquè combat amb la Laia**: «Vuit bocins, eh? Jo no en tinc cap, però tinc moltes ganes, que també compta.» /
  «A dins de Casserres, cadascú pel seu compte. Així que aquest és l'últim combat entre nosaltres.» Després: «Ets la
  persona més pesada que conec. I la més bona. No ho diguis a ningú.»

### Escena 2 · Sant Pere de Casserres
- **El germà**: «El monestir es va consagrar l'any 1006, i des d'aleshores el Ter li fa la volta, com qui abraça.»
- **El claustre**: el germà hospitaler et cura les criatures («Aquí no cobrem res. Bé, una pregària, si de cas.»).
- **Les sales**: n'hi ha cinc, una darrere l'altra, i cada porta del fons s'obre quan guanyes qui hi ha a dins.

### Escena 3 · Les cinc sales
1. **L'Abat Oliba** (Gel i Aigua), la Sala de la Treva: «Fa mil anys vaig proposar la Pau i Treva: uns dies de la
   setmana, ningú no es podia barallar. Avui, però, no és un d'aquells dies. Treva acabada!»
2. **En Pep Sala** (Llamp), la Sala del Llamp: «Música, guitarra i un grup que es deia com el pantà d'aquí al costat.
   Aquí combatem amb llamps: amplificadors a tot volum. Tapa't les orelles!»
3. **En Jaume Balmes** (Psíquic), la Sala del Criteri: «Vaig escriure un llibre sobre com pensar bé: El Criteri.
   Abans de cada atac, pensa: què vull, què puc i què em convé.»
4. **L'Ermessenda de Carcassona** (Roca i Foc), la Sala de la Comtessa: «Vaig governar aquests comtats durant dècades.
   No m'agrada perdre, i no hi estic gens acostumada.»
5. **En Guifré** (de tots els tipus, sis criatures), la Sala del Comte: «Sóc en Guifré, comte d'Urgell, de Cerdanya,
   de Barcelona, de Girona… i d'Osona. Osona, la vaig fer jo.» / «Ara tu vols tornar a fer la lluna sencera. Veurem
   si en saps tant com jo, de fer les coses de nou.»
   - Quan el guanyes (`campio`): «Ho has fet. Osona la vaig fer jo, d'acord; però la lluna, la tornes a fer tu.» /
     «Torna a casa, a Torelló, d'on són els pescallunes: diuen que tota la vila t'espera a la vora del Ter.»

(Si tornes al gorg: «En Guifré t'ho ha dit: ves allà d'on són els pescallunes. A Torelló, a la vora del Ter, tota la
vila t'espera.»)

---

## Acte IV · El final, a Torelló

### Escena 1 · La vora del Ter
És la nit de la Festa Major i tot Torelló ha baixat al riu: garlandes de llums, les cases i el campanar de Sant Feliu
amb les finestres enceses, i la gent a la riba.
- La **Laia**: «Tota la vila ha baixat al riu. Fins i tot la meva àvia, que no baixa ni per les rebaixes. Va, que et
  miren!»
- Un **avi**: «Jo era petit quan em van dir pescallunes per primer cop. Em vaig enfadar molt. Avui, no sé per què, em
  fa gràcia.»
- **En Segimon**: «Fa molts anys, un noi del molí va voler pescar la lluna i un altre noi se'n va riure. Des
  d'aleshores, ens diuen pescallunes. Avui ningú no riurà. Agafa el cove, fica't al riu i torna-la a fer sencera.»

### Escena 2 · La lluna sencera (escena dibuixada)
1. «T'hi fiques amb el cove del molí, com aquell primer pescallunes. Però aquesta vegada ningú no riu.» Poses els vuit
   bocins dins el cove: brillen tots alhora, com si es reconeguessin.
2. Els bocins s'enlairen, giren i van a trobar el seu lloc, un per un… i la lluna torna a ser sencera, amb unes juntes
   daurades allà on hi havia les esquerdes.
3. Al Ter, el reflex de la lluna es mou tot sol. De l'aigua en surt una llum que pren forma…

### Escena 3 · La Plenilúnia
«És la Plenilúnia, la lluna sencera feta criatura! Et mira, com si et conegués de fa temps…» És un combat de nivell 55
i la pots capturar.
- Si la captures: «La Plenilúnia s'ha quedat amb tu.»
- Si la guanyes: «La Plenilúnia torna a pujar al cel.»
- En tots dos casos, «la lluna brilla més que mai» (`plenilunia`).
- Si fuges o perds, hi pots tornar parlant amb en Segimon.

### Escena 4 · Epíleg
Tu i la Laia, a la riba, mirant la lluna sencera:
1. «La lluna torna a brillar sobre Osona, sencera. A Torelló, a Manlleu, a Roda, a Vic i a tots els pobles, la gent
   surt al carrer a mirar-la. Els Vigatans de la Boira, fins i tot, tanquen el paraigua.»
2. «A Vic diuen que la lluna es veu més bé des de la Plaça Major. A Torelló, que des del gorg. Fan les paus… més o
   menys.»
3. «I diuen que, des d'aquella nit, quan a algú de Torelló li diuen pescallunes, ja no s'enfada: somriu.»
4. **FI.** «Pescallunes, una història d'Osona. Gràcies per jugar!» (`fi`)

Després, en Segimon es queda a la vora del Ter: «Cada nit, ara, la lluna es mira al Ter sencera. Hi ha paraules que no
calen traduir: aquesta n'és una.»

---

## Què queda per fer (idees del pla, encara no al joc)

- **La Boirassa i el campanar de Vic**: la Colla de la Boira es queda un bocí dalt del campanar de la catedral i crida
  la Boirassa, que colga Vic de boira; els Sagals hi aixequen un castell per recuperar-lo. Al joc, ara, el setè bocí es
  guanya directament a La Central.
- **Les llegendàries de les muntanyes**: la Boirassa als Cingles, la Dona d'Aigua a les fonts de les Guilleries, el
  Bandolot als camins de Sau i el Matagallot sota el Matagalls.
- **En Quimi Portet**: una missió musical en un racó de Vic.
