* **Objetivo:** Remover qualquer Número existente na lista ('String') passada.

* **Chamada:** dbo.RemoverNumeros('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoverNumeros('Rodrigo 618N321ascimento da99541 Silva');
Resultado: Rodrigo Nascimento da Silva'

Select dbo.RemoverNumeros('Rua Manoel 124125 da No1234brega, Nº 13254');
Resultado: 'Rua Manoel  da Nobrega, Nº '