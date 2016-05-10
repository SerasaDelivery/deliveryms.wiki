* **Objetivo:** Define o @novoelemento que sera colocado na @posicao da @lista em função do @delimitador definido

* **Chamada:** dbo.ListSetAt('@lista', @posicao, '@novoelemento', '@delimitador')

* **Exemplos:** 
```SQL
select dbo.ListSetAt('Av. Marcos Almeida / XXXX /1512 Apto 25', 2, ',', '/');

## Arrumar questão de Espaço entre o Delimitador (não pode tirar)
## Arrumar este caso: select dbo.ListSetAt('Edgard - Prado / Miranda',2,',','-')