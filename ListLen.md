* **Objetivo:** Retornar o total de @delimitador utilizados em uma determinada @lista

* **Chamada:** dbo.ListLen('@lista', '@delimitador')

* **Exemplos:** 
```SQL
Select dbo.ListLen('Rodrigo Marcos da Silva Almeida ', ' ')
Resultado: 6

Select dbo.ListLen('Av. Macaia. Mirim, 89 Apto. 16 Bl. 26 C.13.A ', '.')
Resultado: 7