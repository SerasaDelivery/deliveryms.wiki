* **Objetivo:** Substitui os espaços duplos ('  ') por simples (' ') conforme lista passada.

* **Chamada:** dbo.RemoveEspacos('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoveEspacos('  Av.   Macaia     Mirim,  89     Apto. 2315');
Resultado: ' Av. Macaia Mirim, 89 Apto. 2315'

Select dbo.RemoveEspacos('Rodrigo   Nascimento  da     Silva Sauro');
Resultado: 'Rodrigo Nascimento da Silva Sauro'
