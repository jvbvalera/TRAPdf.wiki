# Bienvenidos a la wiki de TRAPdf!
 A lo largo de esta pagina queremos enseñaros como fue nuestro trabajo desarrollando TRAPdf y cual es su estado actual.

### FORMULARIO
Primero creamos un formulario para subir el archivo pdf al servidor 
```
<form enctype="multipart/form-data" action="engine.php" method="post">
<input type="text" class="form-control input-ok" style="text-align:center" value="Seleccione un pdf" readonly>
```
Y así se referencia en el php que hace todo
```
// usamos move_uploaded_file para cambiarle el nombre temporal del archivo subido a uno con extensión pdf
move_uploaded_file($_FILES['src-pdf']['tmp_name'], 'document.pdf');
```
### PDF -> HTML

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
### TRADUCCION

Para la traduccion queriamos usar la API de google directamente pero como es de pago tuvimos que buscar alguna clase de php que hiciera esta función, encontramos <https://github.com/Stichoza/google-translate-php> con el cual usamos la API de google indirectamente y de manera gratuita.

```
use Stichoza\GoogleTranslate\TranslateClient;
// NULL significa idioma de origen automatico y el $_POST["lang"] es el idioma destino que le pasa el formulario del index
$tr = new TranslateClient(null, $_POST["lang"]);
// le dices que variable va a traducir
$p = $tr->translate($p);
```
### HTML -> PDF

