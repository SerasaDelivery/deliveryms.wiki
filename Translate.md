* **Objetivo:** Retorna a informação da @lista substituindo informações conforme @substituircharordem por @substituirporcharordem seguindo a mesma ordem.

* **Chamada:** dbo.Translate('@lista', '@substituircharordem', @substituirporcharordem)

* **Exemplos:** 
```SQL
Select dbo.Translate('2015-2154/21653241/5489 5412', '/', 1);
Resultado: 

Select dbo.Translate('2015-2154/21653241/5489 5412', '/', 2);
Resultado: 