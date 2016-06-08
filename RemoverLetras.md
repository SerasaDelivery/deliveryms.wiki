* **Objetivo:** Remover qualquer letra existente na lista ('String') passada.

* **Chamada:** dbo.RemoverLetras('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoverLetras('99767-3608 mae');
Resultado: '99767-3608 '

Select dbo.RemoverLetras('asde215a.643.748-31aa');
Resultado: '215.643.748-31'