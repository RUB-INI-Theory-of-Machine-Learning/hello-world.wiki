## Canvas

Der [Canvas](https://tglas.github.io/tscript/?doc=/library/canvas) ist eine weitere Art der Ausgabe in der TScript IDE.

```
canvas.text(canvas.width()/2 - 50, canvas.height()/2,"Hello World!");
```
Die Textausgabe soll in der Mitte des Canvas angezeigt werden. 
Daher wird zur Positionierung auf der X-Achse die Hälfte der Breite des Canvas (`canvas.width()/2`) benutzt. 
Die `-50` tragen dem Umstand Rechnung, dass der Ankerpunkt des Textelements nicht mittig, sondern links oben ist.

Analog wird entlang der Y-Achse verfahren, die Korrektur des Ankerpunkts wird dabei vernachlässigt.

### [Commit](https://github.com/RUB-INI-Theory-of-Machine-Learning/hello-world/commit/d2e6782659ce8b1cddc9082329638ca19bd0e135)


