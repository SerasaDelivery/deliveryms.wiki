* **Objetivo:** Retorna se o documento é considerado 'F', 'J', 'FJ' ou 'N' (inválido), no caso, basta passar o @documento na função.

* **Chamada:** dbo.ValidaCPFCNPJ('@documento')

* **Exemplos:** 
```SQL
Select dbo.ValidaCPFCNPJ('000073799483349');
Resultado: 'F'

Select dbo.ValidaCPFCNPJ('002014521000123');
Resultado: 'J'

Select dbo.ValidaCPFCNPJ('000000025291300');
Resultado: 'FJ'

Select dbo.ValidaCPFCNPJ('000035930473731');
Resultado: 'N'
