* **Objetivo:** Ordena a @lista em função do @delimitador conforme @sorttipo especificado

* **Chamada:** dbo.ListSort('@lista', '@delimitador', '@sorttipo')

* **Exemplos:** 
```SQL
Select dbo.ListSort('654,876,987,765', ',', 'ASC');
Resultado: '654,765,876,987'

Select dbo.ListSort('654,876,987,765', ',', 'DESC');
Resultado: '987,876,765,654'