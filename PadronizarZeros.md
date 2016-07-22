* **Objetivo:** Retona a @string passada adicionada de "0" a esquerda conforme @quantidade informada na chamada da Função.

* **Chamada:** dbo.PadronizarZeros('@string , @quantidade)

* **Exemplos:** 
```SQL
Select dbo.PadronizarZeros('123541321', 15);
Resultado: '000000123541321'

Select dbo.PadronizarZeros('123541321', 10);
Resultado: '0123541321'