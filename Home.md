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
class TransmittalTool{
    int Bleh
    string Patate
    GuessWhat(tip)
}


class Drawing{
    string Name
    ExportPDF(path)
}

class Transmittal{
    List<Drawing> Drawings
    ExportPDFs()
}

Transmittal <-->  Drawing
```

Un diagram de relations

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```



```c#

        private string ParseMaterialDescription()
        {
            if (Label == "")
                return Subject;

            foreach (var attr in Attributes)
            {
                if (DescriptionAttributes.Contains(attr))
                    return attr;
            }

            string cleaned = Label.Replace("\"\"No Length\" ", "");
            if (cleaned.Contains('('))
            {
                int i = cleaned.IndexOf('(');
                return cleaned.Substring(0, i - 1);
            }
            return cleaned;
        }
```