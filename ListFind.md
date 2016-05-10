* **Objetivo:** Retorna a posição em uma @lista de um @item em função do @delimitador definido.

* **Chamada:** dbo.ListFind('@lista', '@delimitador', '@item')

* **Exemplos:** 
```SQL
Select dbo.ListFind('5510/5511/5512/5513', '/', '5511');
Resultado: 2

Select dbo.ListFind('Av. Macaia. Mirim, Apto. 25, Bl. 35', '.', 'Mirim, Apto');
Resultado: 3

## Arrumar casos com espaço (' ')