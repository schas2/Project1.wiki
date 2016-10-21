## Problem
Wie kann die Kamera dazu gebracht werden der Spielfigur zu folgen? Dabei soll eine 3rd Person Perspektive erreicht werden.
## Lösung
### Einfacher Weg
Kamera per Drag-n-Drop auf das Player-Objekt ziehen -> Kamera wird zum "Kind"-Objekt des Players.
### Resultat
Die Kamera bewegt sich nun relativ zum "Parent"-Objekt und führt im Spiel die gleichen Transformationen aus d.h. sie bewegt sich mit dem Spieler.
### Schwieriger Weg
Wenn man nicht will, dass die Kamera jede Bewegung des Spielers mitmacht (z.B. eines Balles).
````
public class CameraController : MonoBehaviour
  {
    public GameObject player;

    private Vector3 offset;

    void Start()
    {
        offset = transform.position - player.transform.position;
    }

    void LateUpdate()
    {
        transform.position = player.transform.position + offset;
    }
}
```

