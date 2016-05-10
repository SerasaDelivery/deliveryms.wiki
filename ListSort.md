* **Objetivo:** Ordena a @lista em função do @delimitador conforme @sorttipo especificado

* **Chamada:** dbo.ListSort('@lista', '@delimitador', '@sorttipo')

* **Exemplos:** 
```SQL
Select dbo.ListSort('654,876,987,765', ',', 'ASC');
Select dbo.ListSort('654,876,987,765', ',', 'DESC');