* **Objetivo:** Retonar o último item da @lista em função do @delimitador definido

* **Chamada:** dbo.ListLast('@lista', '@delimitador')

* **Exemplos:** 
```SQL
Select dbo.ListLast('2015-2154/21653241/5489 5412', '/');
Resultado: '5489 5412'

Select dbo.ListLast('Av. Macaia. Mirim, Apto. 25, Bl. 35', ' ');
Resultado: '35'