* **Objetivo:** Retorna o @numero passado sem os "Zeros" a Esquerda (0) ou Direita (1) conforme @direcao indicada

* **Chamada:** dbo.RemoverZeros('@numero', '@direcao')

* **Exemplos:** 
```SQL
Select dbo.RemoverZeros('000012310240000', 0);
Resultado: 12310240000

Select dbo.RemoverZeros('000012310240000', 1);
Resultado: 00001231024