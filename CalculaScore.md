* **Objetivo:** Retorna um score de Matching conforme comparação enviadas na @lista01 e @lista02. Se for necessário pode-se utilizar o @delimitador.

* **Chamada:** dbo.CalculaScore('@lista01', '@lista02', '@delimitador')

* **Exemplos:** 
```SQL
Select dbo.CalculaScore('Av. Macaia Mirim, 89 Apto 29', 'Av Maca Mir, 89 Ap 29');
Resultado: 

Select dbo.CalculaScore('Rodrigo Nascimento Faria da Silva', 'Rodrigo Nasc Faria da S.');
Resultado: 