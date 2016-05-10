* **Objetivo:** Retorna o primeiro item da @lista em função do @delimitador definido

* **Chamada:** dbo.ListFirst('@lista', '@delimitador')

* **Exemplos:** 
```SQL
Select dbo.ListFirst('2015-2154/21653241/5489 5412', '/');
Resultado: '2015-2154'

