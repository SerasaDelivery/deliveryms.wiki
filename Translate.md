* **Objetivo:** Retorna a informação da @lista substituindo informações conforme @substituircharordem por @substituirporcharordem seguindo a mesma ordem.

* **Chamada:** dbo.Translate('@lista', '@substituircharordem', '@substituirporcharordem')

* **Exemplos:** 
```SQL
Select dbo.Translate('Av. Macaia Mirim, Bl. 2 Apot!asd', '!asd', '');
Resultado: 'Av. Mci Mirim, Bl. 2 Apot'

Select dbo.Translate('Rodrigo Nas.foplmnto da Silva Sauro', '.foplm', 'cime');
Resultado: 'Rmdrigm Nascimentm da Siva Saurm'