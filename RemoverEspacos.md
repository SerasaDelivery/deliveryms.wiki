* **Objetivo:** Substitui os espaços duplos ('  ') por simples (' ') conforme lista passada.

* **Chamada:** dbo.RemoverEspacos('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoverEspacos('  Av.   Macaia     Mirim,  89     Apto. 2315');
Resultado: ' Av. Macaia Mirim, 89 Apto. 2315'

Select dbo.RemoverEspacos('Rodrigo   Nascimento  da     Silva Sauro');
Resultado: 'Rodrigo Nascimento da Silva Sauro'
