<html>
<body>
<!--StartFragment--><h1 data-start="190" data-end="255">Cómo validar y actualizar los <strong data-start="225" data-end="243">tipos de datos</strong> en Power BI</h1>
<hr data-start="257" data-end="260">
<h2 data-start="262" data-end="306">✅ ¿Por qué es importante el tipo de dato?</h2>
<p data-start="308" data-end="363">Power BI necesita conocer correctamente si un campo es:</p>
<ul data-start="365" data-end="460">
<li data-start="365" data-end="384">
<p data-start="367" data-end="384">Texto (categoría)</p>
</li>
<li data-start="385" data-end="412">
<p data-start="387" data-end="412">Número (entero o decimal)</p>
</li>
<li data-start="413" data-end="425">
<p data-start="415" data-end="425">Fecha/Hora</p>
</li>
<li data-start="426" data-end="444">
<p data-start="428" data-end="444">Booleano (sí/no)</p>
</li>
<li data-start="445" data-end="453">
<p data-start="447" data-end="453">Moneda</p>
</li>
<li data-start="454" data-end="460">
<p data-start="456" data-end="460">Etc.</p>
</li>
</ul>
<p data-start="462" data-end="569">🔍 Esto es <strong data-start="473" data-end="484">crucial</strong> para que los filtros, medidas, visualizaciones y relaciones funcionen correctamente.</p>
<hr data-start="571" data-end="574">
<h2 data-start="576" data-end="620">🛠️ ¿Dónde se validan los tipos de datos?</h2>
<p data-start="622" data-end="728">En <strong data-start="625" data-end="647">Power Query Editor</strong>, que es el entorno donde transformas los datos antes de usarlos en los informes.</p>
<hr data-start="730" data-end="733">
<h2 data-start="735" data-end="786">🚶 Paso a paso: Validar y cambiar tipos de datos</h2>
<hr data-start="788" data-end="791">
<h3 data-start="793" data-end="825">🟢 Paso 1: Abrir Power Query</h3>
<ol data-start="827" data-end="971">
<li data-start="827" data-end="885">
<p data-start="830" data-end="885">En Power BI Desktop, haz clic en la pestaña <strong data-start="874" data-end="884">Inicio</strong>.</p>
</li>
<li data-start="886" data-end="928">
<p data-start="889" data-end="928">Luego selecciona <strong data-start="906" data-end="927">Transformar datos</strong>.</p>
</li>
<li data-start="929" data-end="971">
<p data-start="932" data-end="971">Se abrirá el <strong data-start="945" data-end="970">Editor de Power Query</strong>.</p>
</li>
</ol>
<hr data-start="973" data-end="976">
<h3 data-start="978" data-end="1025">🟢 Paso 2: Ver y revisar los tipos de datos</h3>
<ul data-start="1027" data-end="1248">
<li data-start="1027" data-end="1099">
<p data-start="1029" data-end="1099">En cada columna, verás un <strong data-start="1055" data-end="1098">ícono pequeño a la izquierda del nombre</strong>.</p>
</li>
<li data-start="1100" data-end="1248">
<p data-start="1102" data-end="1135">Este ícono indica el tipo actual:</p>
<ul data-start="1138" data-end="1248">
<li data-start="1138" data-end="1153">
<p data-start="1140" data-end="1153"><code data-start="1140" data-end="1145">ABC</code> → texto</p>
</li>
<li data-start="1156" data-end="1172">
<p data-start="1158" data-end="1172"><code data-start="1158" data-end="1163">123</code> → número</p>
</li>
<li data-start="1175" data-end="1189">
<p data-start="1177" data-end="1189"><code data-start="1177" data-end="1181">📅</code> → fecha</p>
</li>
<li data-start="1192" data-end="1211">
<p data-start="1194" data-end="1211"><code data-start="1194" data-end="1198">🕒</code> → fecha/hora</p>
</li>
<li data-start="1214" data-end="1231">
<p data-start="1216" data-end="1231"><code data-start="1216" data-end="1221">1.2</code> → decimal</p>
</li>
<li data-start="1234" data-end="1248">
<p data-start="1236" data-end="1248"><code data-start="1236" data-end="1239">$</code> → moneda</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1250" data-end="1253">
<h3 data-start="1255" data-end="1305">🟢 Paso 3: Cambiar el tipo de dato manualmente</h3>
<ol data-start="1307" data-end="1661">
<li data-start="1307" data-end="1362">
<p data-start="1310" data-end="1362">Haz clic en el ícono del tipo de dato en la columna.</p>
</li>
<li data-start="1363" data-end="1497">
<p data-start="1366" data-end="1418">Selecciona el tipo correcto en la lista desplegable.</p>
<ul data-start="1422" data-end="1497">
<li data-start="1422" data-end="1497">
<p data-start="1424" data-end="1497">Ejemplo: cambiar de “texto” a “fecha” si el campo trae fechas como texto.</p>
</li>
</ul>
</li>
<li data-start="1498" data-end="1562">
<p data-start="1501" data-end="1562">Verifica que no haya errores en las filas después del cambio.</p>
</li>
<li data-start="1563" data-end="1661">
<p data-start="1566" data-end="1661">Si es necesario, puedes hacer clic derecho en la columna y seleccionar <strong data-start="1637" data-end="1661">"Cambiar tipo &gt; ..."</strong></p>
</li>
</ol>
<hr data-start="1663" data-end="1666">
<h3 data-start="1668" data-end="1702">🟢 Paso 4: Aplicar los cambios</h3>
<ol data-start="1704" data-end="1861">
<li data-start="1704" data-end="1798">
<p data-start="1707" data-end="1757">Una vez terminada la validación o cambio de tipos:</p>
<ul data-start="1761" data-end="1798">
<li data-start="1761" data-end="1798">
<p data-start="1763" data-end="1798">Haz clic en <strong data-start="1775" data-end="1797">"Cerrar y aplicar"</strong>.</p>
</li>
</ul>
</li>
<li data-start="1799" data-end="1861">
<p data-start="1802" data-end="1861">Power BI aplicará los cambios al modelo de datos principal.</p>
</li>
</ol>
<hr data-start="1863" data-end="1866">
<h2 data-start="1868" data-end="1927">⚠️ Errores comunes con tipos de datos y cómo resolverlos</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Error / Síntoma | Causa | Solución
-- | -- | --
❌ Columnas con valores Error o null | Cambio de tipo incorrecto (ej. texto a número con letras) | Revisa los valores antes del cambio. Usa “Detectar tipo” o corrige los datos
❌ Gráficos no agrupan bien | Tipo de dato como texto cuando debería ser numérico o fecha | Corrige el tipo de dato en Power Query
❌ No puedes sumar o promediar una columna | Está como texto | Cambia el tipo a número (entero o decimal)
❌ Filtros de fecha no funcionan | Está como texto | Cambia a tipo Fecha o Fecha/Hora
❌ No puedes crear relaciones | Tipos de columnas diferentes en campos relacionados | Asegúrate de que ambos campos tengan el mismo tipo

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="2677" data-end="2680">
<h2 data-start="2682" data-end="2698">🧠 Tips extra</h2>
<ul data-start="2700" data-end="3043">
<li data-start="2700" data-end="2793">
<p data-start="2702" data-end="2793">Puedes usar la opción <strong data-start="2724" data-end="2752">"Detectar tipo de datos"</strong> en Power Query (Inicio &gt; Detectar tipo).</p>
</li>
<li data-start="2794" data-end="2912">
<p data-start="2796" data-end="2912">Revisa siempre el <strong data-start="2814" data-end="2840">paso de cambio de tipo</strong> en el panel derecho (pasos aplicados) para ver cuándo y cómo se cambió.</p>
</li>
<li data-start="2913" data-end="3043">
<p data-start="2915" data-end="3043">Siempre cambia los tipos <strong data-start="2940" data-end="2958">en Power Query</strong>, no en el panel de campos de Power BI Desktop, para mantener todo limpio y trazable.</p></li></ul><!--EndFragment-->
</body>
</html>