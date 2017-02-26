# Bienvenidos a la wiki de TRAPdf!
 A lo largo de esta pagina queremos enseñaros como fue nuestro trabajo desarrollando TRAPdf y cual es su estado actual.

Primero creamos un formulario para subir el archivo pdf al servidor 
```
formulario aquí
```
Este es el codigo que le hace referencia en el engine.php
```
// usamos move_uploaded_file para cambiarle el nombre temporal del archivo subido a uno con extensión pdf
move_uploaded_file($_FILES['src-pdf']['tmp_name'], 'document.pdf');
```

Una vez consegimos que el formulario enviase el documento pdf a una variable buscamos como convertir el pdf en html, esto lo con seguimos con <http://www.pdfparser.org/> usando sus librerías y clases conseguimos convertir pdf en una variable html pero no guardaba el formato de los background imágenes, figuras etc... despues de mucho buscar al final encontramos <https://github.com/mgufrone/pdf-to-html> que era una herramienta muy potente que guardaba el formato de todo el pdf y lo guardaba en una variable HTML.

```
// CONFIGURACION DEL CONVERTIDOR A HTML
use Gufy\PdfToHtml\Config;
Config::set('pdftohtml.bin', 'C:/poppler-0.51/bin/pdftohtml.exe');
Config::set('pdfinfo.bin', 'C:/poppler-0.51/bin/pdfinfo.exe');
// buscar el archivo pdf
$pdf = new Gufy\PdfToHtml\Pdf('document.pdf');
// sacas el total de paginas
$total_pages = $pdf->getPages();
// conviertes el pdf en HTML de la pagina que quieras
$html = $pdf->html($page);
```


