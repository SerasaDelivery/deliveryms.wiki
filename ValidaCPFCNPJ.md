* **Objetivo:** Retorna se o documento é considerado 'PF', 'PJ', 'PFPJ' ou 'NN' (inválido), no caso, basta passar o @documento na função.

* **Chamada:** dbo.ValidaCPFCNPJ('@documento')

* **Exemplos:** 
```SQL
Select dbo.ValidaCPFCNPJ('000073799483349');
Resultado: 'PF'

Select dbo.ValidaCPFCNPJ('002014521000123');
Resultado: 'PJ'

Select dbo.ValidaCPFCNPJ('000000025291300');
Resultado: 'PFPJ'

Select dbo.ValidaCPFCNPJ('000035930473731');
Resultado: 'NN'
