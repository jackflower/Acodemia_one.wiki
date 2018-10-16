### Kolizja
Obok węzła _CollisionPolygon2D_ widoczna jest ikona z wykrzyknikiem. Takie ostrzeżenie informuje projektanta, że kolizja nie została zdefiniowana. Teraz właśnie zajmiemy się jej zdefiniowaniem.
Musimy zaznaczyć (narysować ) prostokątny obszar, wokół grafiki _Sprite_ naszej sceny. W ten sposób scena **Elixir** będzie mogła reagować na każde zdarzenie związane w wejściem w jej obszar innego obiektu. Może to być na przykład Gracz, który wkroczył na obszar sceny **Elixir**.

***

Wyobraź sobie sytuację, gdy na scenie mamy umieszczone ampułki z magicznym eliksirem. Gracz, zbierając je, może regenerować życie. Wchodząc postacią Gracza na ampułkę z eliksirem następuje _**kolizja**_. Wtedy uruchamiany jest specjalny skrypt, który dodaje Graczowi punkty życia, a ampułka z eliksirem znika ze sceny. Taki właśnie mechanizm chcemy zaprojektować.

***

![Scene Elixir](https://github.com/jackflower/Acodemia_one/blob/master/graphics_p/graphics_010.png)
