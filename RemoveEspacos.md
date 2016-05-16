* **Objetivo:** Substitui os espaços duplos ('  ') por simples (' ') conforme lista passada.

* **Chamada:** dbo.RemoveEspacos('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoveEspacos('  Av.   Macaia     Mirim,  89     Apto. 2315');
Resultado: 

Select dbo.RemoveEspacos('Rodrigo   Nascimento  da     Silva Sauro');
Resultado: 
