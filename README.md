# Mango-Automat

![Die Gasse mit dem Mango-Automaten bei Regen](preview/gasse.jpg)

Ein Pixel-3D-Terrarium in Form eines Verkaufsautomaten, in dem ein Mangobaum heranwächst. Der Automat steht in einer verregneten Cyberpunk-Gasse mit Neonschildern, Laternen, Dampf aus den Gullys, fliegenden Autos und Megastrukturen am Horizont.

Gebaut mit [three.js](https://threejs.org) (r128), komplett in einer einzigen `index.html`. Kein Build-Schritt, keine Abhängigkeiten außer den CDN-Skripten.

![Der Automat mit dem Mangobaum und der Info-Tafel](preview/automat.jpg)

## Starten

Die Szene lädt Modelle und Texturen aus `assets/`. Browser blockieren das beim direkten Öffnen per Doppelklick (`file://`), deshalb über einen kleinen lokalen Server starten:

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

Oder als GitHub Pages: Repository → Settings → Pages → Branch `main`, Ordner `/ (root)`. Nach ein, zwei Minuten läuft die Szene unter `https://<name>.github.io/<repo>/`.

Vorschaubild beim Teilen des Repos: Settings → General → Social preview → `preview/gasse.jpg` hochladen (hat schon das passende Format 1280 × 640).

## Bedienung

| Steuerung | Funktion |
|---|---|
| Gießen / Tank füllen | Baum bewässern, Wassertank auffüllen |
| Tempo | Simulationsgeschwindigkeit (Tage pro Minute) |
| Ernten | Reife Mangos ernten, sie landen im Ausgabefach |
| Regen | Regen an/aus |
| Stimmung | Neon (bunt) oder Noir (gedämpft, grünlich) |
| Ton | Ambient-Sound an/aus |
| Automat / Tafel | Kamera fährt zum Automaten bzw. zur Info-Tafel |
| Übersetzung (Taste `T`) | Deutsche Übersetzungen über allen japanischen Schildern |
| Ausblenden (Taste `H`) | Alle Bedienelemente ausblenden |
| Ziehen / Mausrad / Pinch | Umsehen und zoomen |

Der Spielstand (Wachstum, Ernte, Einstellungen) wird im `localStorage` des Browsers gespeichert.

## Übersetzungen

| Japanisch | Lesung | Deutsch | Wo |
|---|---|---|---|
| マンゴー | mangō | Mango | Schild auf dem Automaten, Neon, Hologramm |
| 完熟 | kanjuku | vollreif | Sticker auf der Scheibe |
| 毎日 水やり | mainichi mizuyari | täglich gegossen | Tropfen-Sticker |
| 新鮮 | shinsen | frisch | Sticker rechts |
| 南国フルーツ | nangoku furūtsu | Tropenfrucht | Sticker rechts |
| 12時間 | jūni-jikan | 12 Stunden (Licht) | Sticker links |
| マンゴー 完熟・甘い | mangō kanjuku amai | Mango · vollreif & süß | Hologramm über der Gasse |
| カラオケ | karaoke | Karaoke | Neon |
| ラーメン | rāmen | Ramen (Nudelsuppe) | Neon |
| 居酒屋 | izakaya | Izakaya (Kneipe) | Neon |
| ホテル | hoteru | Hotel | Neon |
| 薬 | kusuri | Apotheke (wörtlich: Medizin) | Neon |
| 日本 | nihon | Japan | runde Neon-Leuchtreklame |
| 新幹線 | shinkansen | Shinkansen (Schnellzug) | Neon am Ende der Gasse |
| コンビニ | konbini | Convenience Store (24h-Laden) | Leuchtschild am Ende der Gasse |
| 寿司 | sushi | Sushi | Leuchtschild am Ende der Gasse |
| 祭 | matsuri | Fest | rote Laternen |
| 茶房 | sabō | Teestube | Noren über dem Eingang |
| ライブ | raibu | Live-Konzert | Plakat |
| マンゴー祭 · 完熟フェア | mangō-matsuri · kanjuku fea | Mangofest · Vollreif-Aktion | Plakat |
| 求人 · 時給1200円 | kyūjin · jikyū 1200 en | Aushilfe gesucht · 1200 Yen pro Stunde | Plakat |
| 夜市 | yoichi | Nachtmarkt | Plakat |
| 猫 さがしています | neko sagashite imasu | Katze vermisst (wörtlich: wir suchen die Katze) | Plakat |

## Projektstruktur

```
index.html          Szene, Simulation, UI, Shader
assets/models/      17 3D-Modelle als .glb (Texturen eingebettet)
assets/textures/    Boden-Texturen und Rauch-Flipbook (.webp)
preview/            Vorschaubilder für README und Social Preview
```

Die Modelle wurden für das Web vereinfacht (weniger Polygone, kleinere Texturen). Mangobaum, Automat-Innenleben, Wände, Regen, Boden-Reflexionen, Hologramme und Megastrukturen sind prozedural in `index.html` erzeugt.

## Credits

3D-Modelle von Sketchfab, alle unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) bzw. gemeinfrei, für die Szene vereinfacht und verkleinert:

- [Tropical Mango Trees](https://sketchfab.com/3d-models/tropical-mango-trees-6997814540f14929bf13cf3828b5dc90) von [Jagobo](https://sketchfab.com/Jagobo)
- [Japanese Torii Gate](https://sketchfab.com/3d-models/japanese-torii-gate-2027a248de1b4b70985ff97e708fb50d) von [Sahir Virmani](https://sketchfab.com/sahirvirmani)
- Street Asset Pack von [vmatthew](https://sketchfab.com/vmatthew)
- FREE – Sci-fi LODs – set 010 von [Unity Fan](https://sketchfab.com/unityfan777)
- [Old Drain Grate](https://sketchfab.com/3d-models/old-drain-grate-6c95d5646f4e4e5a8114c0b38841d6fd) von [Zhuier](https://sketchfab.com/Zhuier)
- [Mango Scan LOWPOLY](https://sketchfab.com/3d-models/mango-scan-lowpoly-2d2e669a730a434db589819d16261026) von [EvanLegrand](https://sketchfab.com/evan4129)
- [Sci-fi LODs – set 002](https://sketchfab.com/3d-models/free-sci-fi-lods-set-002-public-domain-8d8c5124ad994cee81a70fa42c938f7e), [set 004](https://sketchfab.com/3d-models/free-sci-fi-lods-set-004-public-domain-a80763a421e446e38460a6c0c3f27e96) und [Sci-Fi Vehicle 012 03](https://sketchfab.com/3d-models/free-sci-fi-vehicle-012-03-public-domain-cc0-aa1c88740d924f8c8e60b15c69f47b57) von [Unity Fan](https://sketchfab.com/unityfan777) (gemeinfrei)
- Lowpoly Airco Set (Bangkok Cityscene) von [ArneDC](https://sketchfab.com/arnedecoster)
- Neon Signs von [Shalmon](https://sketchfab.com/nashalanandas)
- box-Electronic von [adventurer](https://sketchfab.com/ahmagh2e)
- Case boxes von [YJ_](https://sketchfab.com/YJ_)
- Gilla – Roller Shutter von [stripes](https://sketchfab.com/stripesvr)
- Garbage bags von [DJMaesen](https://sketchfab.com/bumstrum)
- Garbage Bin von [Glen Ortiz](https://sketchfab.com/roberto_ortiz)
- Garbage Bin von [kubassa](https://sketchfab.com/kubassa)

Rauch-Textur für den Gully-Dampf (`assets/textures/smoke.webp`): Flipbook aus einer Rauch-Bildsequenz. **Quelle und Lizenz hier noch eintragen.**

Schriften: [DotGothic16](https://fonts.google.com/specimen/DotGothic16), [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) und [VT323](https://fonts.google.com/specimen/VT323) über Google Fonts (SIL Open Font License).

## Lizenz

Die Modelle und Texturen unter `assets/` gehören ihren jeweiligen Urhebern und stehen unter den oben genannten Lizenzen. Für den eigenen Code in `index.html` kannst du eine Lizenz deiner Wahl als `LICENSE` ergänzen.
