<h2>Tablas utilizadas</h2>

<table>
 <tbody>
  <tr>
   <th colspan="3">Producte</th>
  </tr>
  <tr>
   <th>Nombre</th>
   <th>Tipo de campo</th>
   <th>Descripcion</th>
  </tr>
  <tr>
   <td>nom</td>
   <td>CharField</td>
   <td>max_length=200</td>
  </tr>
  <tr>
   <td>preu</td>
   <td>FloatField</td>
   <td>default=0.0</td>
 </tbody>
</table>

<table>
 <tbody>
  <tr>
   <th colspan="3">Carrito</th>
  </tr>
  <tr>
   <th>Nombre</th>
   <th>Tipo de campo</th>
   <th>Descripcion</th>
  </tr>
  <tr>
   <td>nom</td>
   <td>CharField</td>
   <td>max_length=200,default=str(date.today())</td>
  </tr>
  <tr>
   <td>obert</td>
   <td>BooleanField</td>
   <td>default=True</td>
  </tr>
  <tr>
   <td>user</td>
   <td>ForeignKey(user)</td>
   <td>Blank=True,null=True</td>
  </tr>
  <tr>
   <td>data</td>
   <td>DateField</td>
   <td>default=date.today()</td>
  </tr>
 </tbody>
</table>

<table>
 <tbody>
  <tr>
   <th colspan="3">Detall</th>
  </tr>
  <tr>
   <th>Nombre</th>
   <th>Tipo de campo</th>
  </tr>
  <tr>
   <td>producte</td>
   <td>Foreignkey(Producte)</td>
  </tr>
  <tr>
   <td>carrito</td>
   <td>Foreignkey(Carrito)</td>
  </tr>
  <tr>
   <td>quantitat</td>
   <td>FloatField</td>
  </tr>
 </tbody>
</table>

<h2>Links de interes</h2>
<ul>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/routes/api.php">URLS</a></li>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/database/seeds/PuntsWifiSeeder.php">VIEWS</a></li>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/database/migrations/2017_13_11_000000_create_PuntsWifi_table.php">MODELS</a></li>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/punts_wifi.csv">PRODUCTES</a></li>
</ul>