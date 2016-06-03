* **Objetivo:** Retorna a informação da @lista sem caracteres especiais.

* **Chamada:** dbo.RemoverCharsEspeciais('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoverCharsEspeciais('Ruå Mac>?@aia M>?@irim, 89 B¡¢l. C2 Apto 953');
Resultado: 'Rua Macaia Mirim 89 Bl C2 Apto 953'

Select dbo.RemoverCharsEspeciais('RÖdr*+,igo Nascimënto ða Sil½¾va Sañuro');
Resultado: 'ROdrigo Nascimento da Silva Sanuro'
