* **Objetivo:** Retorna a informação da @lista sem caracteres especiais.

* **Chamada:** dbo.RemoverCharsEspeciais('@lista')

* **Exemplos:** 
```SQL
Select dbo.RemoverCharsEspeciais('Ruå Mac>?@aia M>?@irim, 89 B¡¢l. C2 Apto 953');
Resultado: 

Select dbo.RemoverCharsEspeciais('RÖdr*+,igo Nascimënto ða Sil½¾va Sañuro');
Resultado: 
