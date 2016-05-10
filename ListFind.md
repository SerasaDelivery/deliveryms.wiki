* **Objetivo:** Retorna a posição do @item em função do @delimitador definido para uma @lista.

* **Chamada:** dbo.ListFind('@lista', '@delimitador', '@item')

* **Exemplos:** 
```SQL
Select dbo.ListFind('5510/5511/5512/5513', '/', '5511');

## Arrumar casos com espaço (' ')