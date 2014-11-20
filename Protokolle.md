**Protokoll vom 20.11.14**

Gesprächsleiter Christoher; Protokollführer Jan

*Coding Style*

- Input Mapping Dateien werden nun mit map_* bezeichnet

*Subdirectories*

- Subdirectory support wurde in CMake eingebaut und es wurden die bisherigen Klassen in Unterordner einsortiert

*Assimp*

Funktioniert teilweise bei Elvira, muss noch in die Engine eingepflegt werden.

*ShaderManager / Ressources Manager*

in Arbeit

*Logging*

Probleme mit den vorgeschlagenen Libs. Maik wird Niklas bei der Aufgabe unterstützen.

*Normal-Mapping*

in Arbeit

*Licht*

Nachdem die letzten Probleme mit den Klassen gelöst sind, können die Lichtklassen verwendet werden.

*Scenegraph*

Funktioniert soweit gut. Marcel wird noch die letzten Fehler verbessern.

*Debugging*

Funktioniert soweit. Es wird noch eine Testklasse erstellt.

*Input-Mapping*

Die ersten Input-Mappings für die Kameraflüge wurden erstellt und funktionieren. Es werden noch einige Funktion dazu erstellt.

*Kamera*

Trackball-Kamera und Pilotview funktionieren jetzt

**Aufgaben für nächste Woche:**

- Chris erstellt ein Inhalzsverzeichnis für diese Protokollseite und erstellt einen Ordner für Charts in dem diese nochmal als PDF oder ähnliches hochgeladen werden können, da die Wiki Seite langsam zu voll wird.
- Chris sucht Cloud-Dienste für unseren Resourceordner und sammelt Vor- und Nachteile
- Elvira wird weiter an Assimp arbeiten
- Maik arbeitet weiter am ShaderManager / Ressources Manager
- Niklas und Maik kümmern sich ums Logging
- Nicolas arbeitet weiter am Normalmapping
- Kevin wird weiter am FBO arbeiten
- Svenja arbeitet weiter am Debugger und wird eine Testklasse erstellen
- Marcel wird weiter am Scenegraph arbeiten und die letzten Hierarchie-Fehler beseitigen
- Madeleine und Lisa arbeiten weiter am Input-Mapping und fügen noch einige Tastaturbefehle für die Kameraführung hinzu.

->Ziel: Nächste Woche sollen die offenen Themen vollendet sein und die Themen für die 2. Phase beim Treffen verteilt werden.

**Protokoll vom 13.11.14**

*Coding Style*
  - Bennenung der Shader-Dateien: RedShader/RedShader.vert
  - Getter: anstatt getCameraName() nur noch getName() 
  - Typen für Variablen:
      - Normalen: vec3
      - UV- Koordinaten: vec2
      - Colorvektoren, Vertices etc.: vec4
 
*Ordnerhierarchie in Geko-Graphics*
   - Ab nächster Woche sollen Ordner für die jeweils eigenen Projekte wie Kamera, Licht etc. angelegt werden
   - Jan möchte sich bis dahin um die nötigen cmake Grundlagen kümmern, damit die Ordnerstrukturen auch in Visual          Studio richtig angezeigt werden.

*Assimp/ Szenegraph*
   - Da es mit Assimp in Verbindung mit Eclipse noch Probleme gibt, konnte Ellie hatte Probleme nicht builden. 
   - Das Thema wurde erstmal vertagt

*Uniform Variablen*
   - Wir können nun Uniform- Variablen verwenden und übergeben.
   - Wenn das Shader- System komplett fertig ist (inkl. dem Parsing-Ansatz), wird auch die Verwaltung der Uniform- Variablen nochmal überarbeitet.

*Debugging*
   - Das Debugging funktioniert jetzt soweit.
   - Einträge aus dem Debug-Log können ausgelesen werden. 
   - Svenja wird das Debugging noch in eine eigene Klasse auslagern.

*Cmake*
   - Jan hat eine Funktion eingerichtet mit der man den von Visual Studio verwendeten Compiler auf MinGW umstellen kann 
   - Graphviz funktioniert jetzt besser als zuvor. 
   - Das Einbinden von Intel TBB bereitet Probleme und funktioniert nur mit der 64bit- Version von MinGW
   - Wir einigen uns deshalb darauf vorerst die MinGW 64bit- Version vorauszusetzen.

*Texturen/Material*
   - Die Verwendung von Texturen funktioniert.
   - Es wurde der Vorschlag gemacht in der 2. Phase Physically Based Shading/ Rendering zur Darstellung verschiedener Materialien umzusetzen. Das Thema Material wurde deshalb auch zunächst zurückgestellt.

*Buffermanager*
   - Die Kommunikation zwischen Szenegraph, Shader und Geometry (Buffer) funktioniert.
   - Das Rendern mit Normalen und UVs ist möglich.
   - Der Buffermangaer wird noch weiter ausgebaut z.B. durch Index-Buffer-Objekte

*FBO*
   - Die Verwendung von Screen- Filling- Quads und FBOs ist jetzt möglich
   - Letzte Probleme mit dem G- Buffer wurden geklärt, sodass dieser auch bald zur Verfügung stehen wird. 

*Input Mapping*
   - Das Input Mapping funktioniert.
   - Es ist theoretisch möglich in die Szene rein- und wieder herauszuzoomen. Leider konnten wir auf Grund fehlender Uniform- Variablen bisher nur eine Textausgabe in der Konsole sehen.  
   - Bis nächste soll die Trackball-Funktion der Kamera vollständig implementiert sein
   - Außerdem sollen die Uniform-Variablen eingebunden werden, damit wir das Ganze auch auf dem Bildschirm sehen können.

*Mögliche Themen für die 2. Phase*
   - Es wurden mögliche Themen für die 2. Phase gesammelt und notiert wie viele sich für welches Thema interessieren würden.
   - Außerdem wurde noch geklärt was noch in der 1. Phase implementiert werden könnte/sollte.

1. Teil:
   - Normal Mapping
   - Deferred Shading
   - Skybox
   - Ressourcenmanager
   - Shadermanager
2. Teil:
   - Partikelsystem (Feuer, Rauch, etc)  9
   - Beleuchtungszyklen (Tag/Nacht)  9
   - Post Processing (SSAO, GodRay, Bloom,...) 8
   - Physik / Kollisionerkennung / (GPGPU)  7
   - Schatten (Shadow Mapping)   7
   - physically-based Shading (Material)  6
   - KI      6
   - Wasser     5
   - Gameplay / Entity-Component-System  3
   - Animation     3
   - Anti Aliasing     2
   - Sound      2
   - Level of Detail / Große Welten  2
   - Netzwerk / Speichersystem   1
   - (WebGL)     1
   - Scriptsprache     0
   - Softbodies / (Fell)    0
   - (real-time-Global-Illumination)
3. Teil: 
   - Editor / GUI / Text
   
*Sonstiges*
   - Maik vergibt an alle, die sich mit Git sicher fühlen, Rechte zur Verwaltung des Repositorys (dazu einfach bei Maik melden)   
   - Die Ausarbeitungen sollen mit Latex verfasst werden.
   - Die Issues sollen mehr genutzt werden! (aktueller Status, Probleme etc.)

*Aufgaben für nächste Woche*

   - Alle: die Präsentationen und Protokolle ins neue Repo ("GameEngineKoblenz") übertragen
   - Ellie kümmert sich noch einmal um Assimp
   - Maik beschäftigt sich damit das Shader- System zu überarbeiten (Parsen der Shader zum Auslesen der nötigen Uniforms etc.)
   - Chris hat sich bereit erklärt das neue Repo durch die Sachen aus dem alten Repo zu ergänzen und für Protokolle, Vorträge etc. eine Ordnerstruktur anzulegen
   - Jan beschäftigt sich noch einmal damit Intel TPP mit cmake einzubinden
   - Nikolas möchte bis nächste Woche Normal Mapping implementieren
   - Michi kümmert sich um die Implementierung einer Skybox und weiterhin um die FBOs
   - Marcel erweitert den Buffermanager und kümmert sich nun auch um die Uniform- Variablen
   - Svenja und Niklas bearbeiten weiter das Thema Debugging/ Logging
   - Lisa und Madeleine vervollständigen ihre Trackball-Funktion (inkl. Uniforms)
   - Marcel und Michi wollen sich außerdem um das Licht kümmern. 


**Protokoll vom 06.11.2014**

   -	Kevin und Marcel erhalten einen Schlüssel für die Räume B319, CG-Labor, C208
   -	OpenGL-Debugger funktioniert noch nicht
      o	Svenja hat uns Funktionen und grundlegende Befehle erklärt
   -	Debugging wurde von Niklas vorgestellt
      o	Beim Debugging wird ein log-file mit timestamps erstellt
      o	Es wurde besprochen welche assertions sinnvoll wären und das Prioritäten der Errormeldungen von Vorteil wären
   - 	Kevin hat sich mit FBO’s beschäftigt
      o	Funktioniert soweit, jedoch gibt es noch Probleme beim Kompilieren
   -	Input ist noch nicht fertig
      o	Grundgerüst steht soweit
      o	Kamera vom CVK übernommen 
   -	Marcel hat den Szenegraphen erweitert
      o	Er enthält nun Kamerafunktionen
      o	Node.h wurde die Schnittstelle für die Kamera hinzugefügt
      o	Erste Bufferimplementation wurde ebenfalls vorgestellt 
      o	Memorymanagement-System wurde empfohlen
   -	Nico hat eine Texturklasse vorgestellt 
      o	Noch fehlerhaft 
      o	AM CVK orientiert
      o	Hat sich mit Materialklasse beschäftigt
   -	Codingstyle wurde nochmals angesprochen
      o	Alle Kommentare kommen nun in die Headerdatei
   -	Elli hat 3 GUI’s vorgestellt
      o	CEGUI, FLTK, Qt
      o	Weitere GUI-Entwicklung in Phase 2 verschoben
   -	Multithreading wurde von Christopher vorgestellt
      o	Wir wollen Intel Threading Building Blocks benutzen
   -	Lisa hat das fertige Logo präsentiert

        Aufgaben zum nächsten Treffen:

   -	Svenja und Niklas arbeiten weiter am Debugging
   -	(Überlegungen was wir in der 2. Phase machen und wer würde was machen?)
   -	Nico arbeitet weiter an Textur und Material
   -	Lisa und Madeleine arbeiten weiter an Input
   -	Maik arbeitet weiter an den Uniforms 
   -	Marcel arbeitet weiter am Buffer und Szenegraphen und an den Schnittstellen
   -	Kevin arbeitet an den FBO’s weiter
   -	 Elli arbeitet an Assimp 
   -	Christopher hilft bei den Shadern
   -    Jan soll Intel TBB in CMake einbinden
