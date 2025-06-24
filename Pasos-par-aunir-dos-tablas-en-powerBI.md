<html>
<body>
<!--StartFragment--><h1 data-start="246" data-end="315"> Cómo unir dos tablas en Power BI (Paso a paso + errores comunes)</h1>
<hr data-start="317" data-end="320">
<h2 data-start="322" data-end="363">✅ Paso 1: Cargar las tablas a Power BI</h2>
<ol data-start="365" data-end="534">
<li data-start="365" data-end="390">
<p data-start="368" data-end="390">Abre Power BI Desktop.</p>
</li>
<li data-start="391" data-end="459">
<p data-start="394" data-end="459">Haz clic en <strong data-start="406" data-end="459">Inicio &gt; Obtener datos &gt; Excel / CSV / SQL / etc.</strong></p>
</li>
<li data-start="460" data-end="534">
<p data-start="463" data-end="534">Selecciona las <strong data-start="478" data-end="492">dos tablas</strong> que deseas unir y haz clic en <strong data-start="523" data-end="533">Cargar</strong>.</p>
</li>
</ol>
<hr data-start="536" data-end="539">
<h2 data-start="541" data-end="580">✅ Paso 2: Ir al editor de relaciones</h2>
<ol data-start="582" data-end="697">
<li data-start="582" data-end="649">
<p data-start="585" data-end="649">Ve a la pestaña de <strong data-start="604" data-end="614">Modelo</strong> (ícono de tres tablas conectadas).</p>
</li>
<li data-start="650" data-end="697">
<p data-start="653" data-end="697">Allí verás todas las tablas que has cargado.</p>
</li>
</ol>
<hr data-start="699" data-end="702">
<h2 data-start="704" data-end="752">✅ Paso 3: Crear una relación entre las tablas</h2>
<p data-start="754" data-end="772">Tienes dos formas:</p>
<h3 data-start="774" data-end="819">Opción A: Automática (arrastrando campos)</h3>
<ol data-start="821" data-end="951">
<li data-start="821" data-end="910">
<p data-start="824" data-end="910">Arrastra un campo (ej. <code data-start="847" data-end="859">id_cliente</code>) de la tabla A hasta el mismo campo en la tabla B.</p>
</li>
<li data-start="911" data-end="951">
<p data-start="914" data-end="951">Power BI intentará crear la relación.</p>
</li>
</ol>
<h3 data-start="953" data-end="973">Opción B: Manual</h3>
<ol data-start="975" data-end="1335">
<li data-start="975" data-end="1038">
<p data-start="978" data-end="1038">Haz clic en <strong data-start="990" data-end="1016">Administrar relaciones</strong> en la cinta superior.</p>
</li>
<li data-start="1039" data-end="1066">
<p data-start="1042" data-end="1066">Luego clic en <strong data-start="1056" data-end="1065">Nueva</strong>.</p>
</li>
<li data-start="1067" data-end="1183">
<p data-start="1070" data-end="1081">Selecciona:</p>
<ul data-start="1085" data-end="1183">
<li data-start="1085" data-end="1133">
<p data-start="1087" data-end="1133">Tabla 1 y campo (ej: <code data-start="1108" data-end="1118">Clientes</code>, <code data-start="1120" data-end="1132">id_cliente</code>)</p>
</li>
<li data-start="1137" data-end="1183">
<p data-start="1139" data-end="1183">Tabla 2 y campo (ej: <code data-start="1160" data-end="1168">Ventas</code>, <code data-start="1170" data-end="1182">id_cliente</code>)</p>
</li>
</ul>
</li>
<li data-start="1184" data-end="1311">
<p data-start="1187" data-end="1194">Define:</p>
<ul data-start="1198" data-end="1311">
<li data-start="1198" data-end="1256">
<p data-start="1200" data-end="1256"><strong data-start="1200" data-end="1216">Cardinalidad</strong> (uno a muchos, muchos a uno, uno a uno)</p>
</li>
<li data-start="1260" data-end="1311">
<p data-start="1262" data-end="1311"><strong data-start="1262" data-end="1294">Dirección del filtro cruzado</strong> (ambos o simple)</p>
</li>
</ul>
</li>
<li data-start="1312" data-end="1335">
<p data-start="1315" data-end="1335">Clic en <strong data-start="1323" data-end="1334">Aceptar</strong>.</p>
</li>
</ol>
<hr data-start="1337" data-end="1340">
<h2 data-start="1342" data-end="1376">✅ Paso 4: Verificar la relación</h2>
<ul data-start="1378" data-end="1562">
<li data-start="1378" data-end="1482">
<p data-start="1380" data-end="1482">Asegúrate de que la línea entre tablas <strong data-start="1419" data-end="1439">no esté punteada</strong>, eso indica que la relación es <strong data-start="1471" data-end="1481">activa</strong>.</p>
</li>
<li data-start="1483" data-end="1562">
<p data-start="1485" data-end="1562">Si está punteada, la relación está <strong data-start="1520" data-end="1532">inactiva</strong> (Power BI no la está usando).</p>
</li>
</ul>
<hr data-start="1564" data-end="1567">
<h2 data-start="1569" data-end="1628">🧠 ¿Qué pasa si quiero combinar datos en una sola tabla?</h2>
<p data-start="1630" data-end="1677">Usa <strong data-start="1634" data-end="1671">Power Query (Editor de consultas)</strong> para:</p>
<h3 data-start="1679" data-end="1719">🔄 Unir por columnas (Merge Queries)</h3>
<ol data-start="1720" data-end="2196">
<li data-start="1720" data-end="1750">
<p data-start="1723" data-end="1750">Ve a <strong data-start="1728" data-end="1749">Transformar datos</strong>.</p>
</li>
<li data-start="1751" data-end="1861">
<p data-start="1754" data-end="1861">En Power Query, selecciona una tabla y haz clic en <strong data-start="1805" data-end="1860">Combinar consultas &gt; Combinar consultas como nuevas</strong>.</p>
</li>
<li data-start="1862" data-end="1893">
<p data-start="1865" data-end="1893">Selecciona la segunda tabla.</p>
</li>
<li data-start="1894" data-end="1939">
<p data-start="1897" data-end="1939">Elige la columna común (ej: <code data-start="1925" data-end="1937">id_cliente</code>).</p>
</li>
<li data-start="1940" data-end="2109">
<p data-start="1943" data-end="1973">Define el tipo de combinación:</p>
<ul data-start="1977" data-end="2109">
<li data-start="1977" data-end="2009">
<p data-start="1979" data-end="2009"><strong data-start="1979" data-end="1988">Inner</strong> (solo coincidencias)</p>
</li>
<li data-start="2013" data-end="2082">
<p data-start="2015" data-end="2082"><strong data-start="2015" data-end="2029">Left Outer</strong> (todo de la izquierda + coincidencias de la derecha)</p>
</li>
<li data-start="2086" data-end="2109">
<p data-start="2088" data-end="2109"><strong data-start="2088" data-end="2103">Right Outer</strong>, etc.</p>
</li>
</ul>
</li>
<li data-start="2110" data-end="2196">
<p data-start="2113" data-end="2196">Luego puedes expandir la tabla combinada y seleccionar solo los campos que quieras.</p>
</li>
</ol>
<hr data-start="2198" data-end="2201">
<h2 data-start="2203" data-end="2251">⚠️ Errores comunes al unir tablas en Power BI</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Error | Causa | Solución
-- | -- | --
❌ Power BI no encuentra coincidencias | Tipos de datos distintos (ej. texto vs número) | Asegúrate que ambos campos tengan el mismo tipo de datos en Power Query (usar "Cambiar tipo")
❌ Relación inactiva (línea punteada) | Ya existe otra relación activa con ese campo | Ve a "Administrar relaciones" y desactiva la anterior, o cambia la lógica del modelo
❌ Duplicados inesperados | Cardinalidad mal definida (ej. muchos a muchos) | Revisa si alguna tabla debería tener valores únicos. Aplica transformaciones para remover duplicados si es necesario
❌ Error al expandir campos en combinación | Tabla secundaria sin columnas | Asegúrate de expandir la tabla unida y seleccionar columnas visibles
❌ Relación incorrecta | Campos con nombres similares pero datos diferentes | Verifica si los campos realmente deben coincidir. Usa una tabla puente si hace falta

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="3198" data-end="3201">
<h2 data-start="3203" data-end="3231">✅ Recomendaciones finales</h2>
<ul data-start="3233" data-end="3536">
<li data-start="3233" data-end="3299">
<p data-start="3235" data-end="3299">Siempre revisa los <strong data-start="3254" data-end="3272">tipos de datos</strong> antes de crear relaciones.</p>
</li>
<li data-start="3300" data-end="3370">
<p data-start="3302" data-end="3370">Usa el <strong data-start="3309" data-end="3332">Editor de consultas</strong> para transformar y limpiar los datos.</p>
</li>
<li data-start="3371" data-end="3456">
<p data-start="3373" data-end="3456">Usa la vista de modelo para mantener las relaciones bien organizadas y entendibles.</p>
</li>
<li data-start="3457" data-end="3536">
<p data-start="3459" data-end="3536">Si tienes muchas relaciones, considera crear <strong data-start="3504" data-end="3521">tablas puente</strong> (dimensiones).</p></li></ul><!--EndFragment-->
</body>
</html>