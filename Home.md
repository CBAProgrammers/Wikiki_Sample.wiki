Welcome to the Wikiki Sample wiki!

Un test de lien: [Description](Description)

Un flow chart!!!
```mermaid
graph TD;
A[Debut]-->B[Option 1];
A-->C[Option 2];
B-->D[Fin];
C-->D;
```


Un diagram de class!
```mermaid
classDiagram
class Transmittal{
    int Bleh
    string Patate
    GuessWhat(tip)
}
```

Un diagram de relations

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```

