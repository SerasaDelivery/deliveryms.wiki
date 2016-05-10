* **Objetivo:** Retorna a informação na @posicao da @lista em função do @delimitador definido.

* **Chamada:** dbo.listgetat('@lista', '@delimitador', @posicao)

* **Exemplos:** 
```SQL
Select dbo.ListGetAt('2015-2154/21653241/5489 5412', '/', 1);
Resultado: '2015-2154'

Select dbo.ListGetAt('2015-2154/21653241/5489 5412', '/', 2);
Resultado: '21653241'

Select dbo.ListGetAt('2015-2154/21653241/5489 5412', '/', 3);
Resultado: '5489 5412'
