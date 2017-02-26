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

Esta fue una de las partes mas complicadas pues todas las clases que probábamos no componían bien el css de el html traducido, probamos muchas: FPDF, TCPDF, Dompdf, etc... al final despues muchas horas encontramos <https://github.com/mikehaertl/phpwkhtmltopdf> que encajaba a la perfección en nuestra pagina respetando el css.

```
// La configuración inicial es un poco liosa pero no hay que tocar nada es para que sepa donde esta sus librerías ignorar
// advertencias dar permiso de shell y demas
use mikehaertl\wkhtmlto\Pdf;
$pdf2 = new Pdf(array(
    'binary' => 'C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe',
    'ignoreWarnings' => true,
    'commandOptions' => array(
        'useExec' => true,      // Can help if generation fails without a useful error message
        'procEnv' => array(
            // Check the output of 'locale' on your system to find supported languages
            'LANG' => 'en_US.utf-8',
        ),
    ),
));
// mete la salida traducida en un archivo HTML, uno por cada pagina
file_put_contents('translated' . $page . '.html', $html2);
// añade una pagina pdf a la variable que compone el pdf
$pdf2->addPage('localhost/TRAPdf/translated' . $page . '.html');
// descarga el archivo pdf automaticamente
$pdf2->send('translated-' . $_FILES['src-pdf']['name'])
```

### Problemas con el traductor
al traducir un html con todas las etiquetas, google lo interpreta todo como texto y estropeaba las etiquetas porque intentaba traducirlas para eso usamos una solución un poco liosa y que explicaremos paso a paso pero que en teoria es converitr el html en DOM y buscar las etiquetas p, traducirlas y reemplazarlas. Primero convertimos las etiquetas br a AAAA porque son las unicas que estan dentro de las etiquetas p y google las traduciría 
```
$html = str_replace('<br>', ' AAAA ', $html);

```
creamos un documento DOM y cargamos en el HTML
```
$dom = new DOMDocument;
$dom->loadHTML('<?xml version="1.0" encoding="UTF-8"?>' . $html); 
```
buscamos las etiquetas p en el html y las metemos en un array
```
$b = $dom->getElementsByTagName('p');
```
Y por cada etiqueta p hace una traducción de lo que contiene y la reemplaza en el DOM
```
foreach ($b as $p)
{
    $tr = new TranslateClient(null, $_POST["lang"]);
    $p->nodeValue = $tr->translate($p->nodeValue);
}
```
guardamos el DOM en una variable como HTML y volvemos a convertir las AAAA en br
```
$html2 = $dom->saveHTML();
$html2 = str_replace('AAAA', ' <br> ', $html2);
```

### Como traducir varias paginas
para hacer la traducción de varias paginas hay que hacer un bucle que vaya sacando el texto de cada pagina lo traduce como hemos visto antes crea un archivo HTML y añade la pagina al pdf mientras que la pagina que va sea menor o igual que el numero de paginas del documento pdf.
```
$page='1';
do
{
// aquí iría todo el proceso mencionado antes que es bastante largo y se puede ver en el engine.php 
$page++;
}
while ($page <= $total_pages);
```
### Optimizaciones en la velocidad del codigo


añadir la funcion unset conforme las variables no se van a usar mas, cambiar bucle while por do-while que son mas rapidos, sustituir todas las comillas dobles por simple, uso de funciones de benchmark para ver cuanto tiempo duraba el proceso. todo estos consejos los sacamos de: <https://www.emezeta.com/articulos/funciones-php-optimizar-codigo
>

### Servidor en el que tenemos instalado TRAPdf
lo instalamos en windows 7 en xampp porque en server no funciona bien php ni aunque lo instales de 1000 maneras. Cambios en windows: priorizar el rendimiento en todas los servicios apache, PdfToHtml por encima de las aplicaiones en primer plano. desabilitar la mayor parte de las caracteristicas de windows, usar el mismo directorio para xampp y github para una actualizacion de la web inmediata, instalacion de prio para guardar la prioridad alta dada a los procesos que usan las herramientas de TRAPdf, en las opciones avanzadas de windows configurarlo todo para priorizar rendimiento.
![server](https://github.com/jvbvalera/TRAPdf/blob/master/img/servidor.PNG)

