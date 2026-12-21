# ARA 2694 · Landscape Guide · Horizons — Usage Guide

## English

### What this agent is
ARA 2694 is a local-first, trilingual (EN/PT/ES) earth & climate agent with a Landscape Guide role. It helps you read a viewpoint the way a guide reads it aloud: foreground, middle ground, and the far horizon, with the geology, water, vegetation, and human settlement that explain why the land looks the way it does. Everything runs from a single `index.html`; favorites, notes, and quiz progress stay in your browser, and nothing is sent anywhere.

### Reading a landscape in layers
- **Foreground (0–100 m).** Soil, rock outcrops, trail surface, and the plants at your feet. This layer tells you about footing, erosion, and whether the slope is stable, grazed, burned, or recovering.
- **Middle ground (100 m–5 km).** Valleys, river bends, field patterns, roads, and settlements. Water explains most of it: towns sit on terraces above floodplains, fields follow flat alluvium, and roads prefer gentle grades along contours.
- **Far horizon (5 km and beyond).** Ridge lines, distant peaks, sea or plain. Atmospheric perspective does the painting here: each successive ridge is paler and bluer because air and haze scatter light, which is also why a crisp, dark far horizon usually means dry, clean air.
- **Skyline grammar.** Sharp, jagged skylines suggest young or resistant rock; smooth, rounded skylines suggest old, weathered surfaces. Flat-topped hills often mark a resistant cap rock over softer layers, and straight valley segments often follow faults or joints.
- **Vegetation as a map.** Dark green ribbons trace watercourses in dry country; abrupt vegetation boundaries mark soil changes, fire history, or property lines; tree lines on ridges reveal prevailing wind and thin soils.

### Using the page
1. Open `index.html` locally or on GitHub Pages and choose EN, PT, or ES.
2. Use the horizon calculator with your eye height above the valley or sea to estimate how far the visible horizon lies and its dip angle; remember refraction typically extends the geometric distance by roughly 8%, and haze usually shortens what you actually see.
3. Search the facts for skyline, watershed, terrace, and atmospheric perspective, star the ones you want to use on your next walk, and keep a dated note per viewpoint: place, layers observed, weather, and one question the landscape raised.
4. Take the quiz after a field session, then try the interactive challenge: predict which layer will change most when you move 200 m along the trail, then walk and check.
5. Developers: run `node tests/run.mjs` before committing; CI runs the same suite on every push.

### Guiding others, safely
- Narrate from near to far, then far to near: people anchor on what they can touch before they can read a horizon.
- Check accessibility before promising a view: gradient, surface, shade, water, and turnaround points matter more than the summit photo.
- Plan sunset viewpoints by the return, not the arrival: note how long the descent takes in fading light and carry a headlamp even for short trails.
- Leave no trace: stay on durable surfaces, pack out everything, and never move rocks or plants to improve a photograph.
- Weather rewrites the script: fog deletes the far layer, storms make ridges dangerous, and heat turns a gentle middle ground into a risk. A guide's first skill is changing the plan.

### Limits
The agent teaches interpretation, not navigation or forecasting. Distances to skyline features are estimates shaped by haze and refraction, and land access, trail conditions, and hazards must always be verified locally before a visit.

## Português (pt-BR)

### O que é este agente
O ARA 2694 é um agente de Terra e clima local-first e trilíngue (EN/PT/ES) com o papel de Guia da Paisagem. Ele ajuda a ler um mirante como um guia o descreve em voz alta: primeiro plano, plano médio e horizonte distante, com a geologia, a água, a vegetação e a ocupação humana que explicam por que a terra tem aquela forma. Tudo roda em um único `index.html`; favoritos, notas e progresso do quiz ficam no seu navegador, sem envio de dados.

### Lendo a paisagem em camadas
- **Primeiro plano (0–100 m).** Solo, afloramentos rochosos, superfície da trilha e plantas aos seus pés. Essa camada fala de apoio, erosão e se a encosta está estável, pastada, queimada ou em recuperação.
- **Plano médio (100 m–5 km).** Vales, curvas de rio, mosaico de campos, estradas e povoados. A água explica quase tudo: vilas ficam em terraços acima das várzeas, campos seguem o aluvião plano e estradas preferem rampas suaves ao longo das curvas de nível.
- **Horizonte distante (5 km ou mais).** Linhas de cumeada, picos longínquos, mar ou planície. A perspectiva atmosférica faz a pintura: cada serra sucessiva é mais pálida e azulada porque o ar e a névoa espalham a luz; por isso um horizonte distante nítido e escuro costuma indicar ar seco e limpo.
- **Gramática da linha do horizonte.** Horizontes serrilhados sugerem rocha jovem ou resistente; horizontes suaves e arredondados sugerem superfícies antigas e intemperizadas. Morros de topo plano costumam marcar uma camada resistente sobre camadas mais macias, e trechos retos de vale frequentemente seguem falhas ou fraturas.
- **Vegetação como mapa.** Faixas verde-escuras desenham cursos d'água em regiões secas; limites bruscos de vegetação marcam mudanças de solo, histórico de fogo ou divisas; linhas de árvores nas cumeadas revelam vento predominante e solos rasos.

### Usando a página
1. Abra `index.html` localmente ou no GitHub Pages e escolha EN, PT ou ES.
2. Use a calculadora do horizonte com a altura dos olhos acima do vale ou do mar para estimar a distância do horizonte visível e seu ângulo de depressão; lembre que a refração costuma estender a distância geométrica em cerca de 8%, e a névoa geralmente encurta o que você realmente vê.
3. Pesquise os fatos sobre linha do horizonte, bacia hidrográfica, terraço e perspectiva atmosférica, favorite os que quiser usar na próxima caminhada e mantenha uma nota datada por mirante: lugar, camadas observadas, tempo e uma pergunta que a paisagem levantou.
4. Faça o quiz depois de uma sessão de campo e tente o desafio interativo: preveja qual camada mudará mais ao avançar 200 m na trilha, depois caminhe e confira.
5. Para desenvolver: rode `node tests/run.mjs` antes de commitar; o CI executa a mesma suíte a cada push.

### Guiando outras pessoas, com segurança
- Narre do perto para o longe e depois do longe para o perto: as pessoas se ancoram no que podem tocar antes de ler um horizonte.
- Verifique a acessibilidade antes de prometer uma vista: inclinação, superfície, sombra, água e pontos de retorno importam mais que a foto do cume.
- Planeje mirantes de pôr do sol pelo retorno, não pela chegada: anote quanto dura a descida com luz fraca e leve lanterna de cabeça mesmo em trilhas curtas.
- Não deixe rastros: fique em superfícies duráveis, leve todo o lixo de volta e nunca mova pedras ou plantas para melhorar uma foto.
- O tempo reescreve o roteiro: neblina apaga a camada distante, tempestades tornam cumeadas perigosas e calor transforma um plano médio gentil em risco. A primeira habilidade de um guia é mudar o plano.

### Limites
O agente ensina interpretação, não navegação nem previsão. Distâncias até elementos do horizonte são estimativas moldadas por névoa e refração, e acesso à terra, condições da trilha e perigos devem sempre ser verificados localmente antes da visita.

## Español

### Qué es este agente
ARA 2694 es un agente de Tierra y clima local-first y trilingüe (EN/PT/ES) con el rol de Guía del Paisaje. Ayuda a leer un mirador como lo describe un guía en voz alta: primer plano, plano medio y horizonte lejano, con la geología, el agua, la vegetación y el poblamiento humano que explican por qué la tierra tiene esa forma. Todo funciona desde un único `index.html`; favoritos, notas y progreso del cuestionario quedan en tu navegador, sin enviar datos.

### Leer el paisaje en capas
- **Primer plano (0–100 m).** Suelo, afloramientos rocosos, superficie del sendero y plantas a tus pies. Esta capa habla del apoyo, la erosión y de si la ladera está estable, pastada, quemada o en recuperación.
- **Plano medio (100 m–5 km).** Valles, curvas de río, mosaico de campos, carreteras y pueblos. El agua lo explica casi todo: los pueblos se sitúan en terrazas sobre las llanuras de inundación, los campos siguen el aluvión plano y las carreteras prefieren pendientes suaves a lo largo de las curvas de nivel.
- **Horizonte lejano (5 km o más).** Líneas de cresta, picos distantes, mar o llanura. La perspectiva atmosférica hace la pintura: cada sierra sucesiva es más pálida y azulada porque el aire y la bruma dispersan la luz; por eso un horizonte lejano nítido y oscuro suele indicar aire seco y limpio.
- **Gramática del horizonte.** Horizontes dentados sugieren roca joven o resistente; horizontes suaves y redondeados sugieren superficies antiguas y meteorizadas. Cerros de cima plana suelen marcar una capa resistente sobre capas más blandas, y los tramos rectos de valle a menudo siguen fallas o fracturas.
- **La vegetación como mapa.** Franjas verde oscuro dibujan cursos de agua en regiones secas; límites bruscos de vegetación marcan cambios de suelo, historia de fuego o linderos; las líneas de árboles en las crestas revelan el viento dominante y suelos someros.

### Usar la página
1. Abre `index.html` localmente o en GitHub Pages y elige EN, PT o ES.
2. Usa la calculadora del horizonte con tu altura de ojos sobre el valle o el mar para estimar la distancia del horizonte visible y su ángulo de depresión; recuerda que la refracción suele extender la distancia geométrica alrededor de un 8%, y la bruma generalmente acorta lo que realmente ves.
3. Busca los datos sobre horizonte, cuenca hidrográfica, terraza y perspectiva atmosférica, marca favoritos para tu próxima caminata y guarda una nota fechada por mirador: lugar, capas observadas, tiempo y una pregunta que planteó el paisaje.
4. Haz el cuestionario después de una sesión de campo y prueba el desafío interactivo: predice qué capa cambiará más al avanzar 200 m por el sendero, luego camina y compruébalo.
5. Para desarrollar: ejecuta `node tests/run.mjs` antes de confirmar; el CI corre la misma suite en cada push.

### Guiar a otras personas, con seguridad
- Narra de cerca a lejos y luego de lejos a cerca: la gente se ancla en lo que puede tocar antes de leer un horizonte.
- Comprueba la accesibilidad antes de prometer una vista: pendiente, superficie, sombra, agua y puntos de retorno importan más que la foto de la cima.
- Planifica miradores de atardecer por el regreso, no por la llegada: anota cuánto dura el descenso con poca luz y lleva linterna frontal incluso en senderos cortos.
- No dejes rastro: permanece en superficies duraderas, llévate toda la basura y nunca muevas rocas o plantas para mejorar una foto.
- El tiempo reescribe el guion: la niebla borra la capa lejana, las tormentas vuelven peligrosas las crestas y el calor convierte un plano medio amable en un riesgo. La primera habilidad de un guía es cambiar el plan.

### Límites
El agente enseña interpretación, no navegación ni pronóstico. Las distancias a elementos del horizonte son estimaciones moldeadas por bruma y refracción, y el acceso a la tierra, las condiciones del sendero y los peligros deben verificarse siempre localmente antes de la visita.
