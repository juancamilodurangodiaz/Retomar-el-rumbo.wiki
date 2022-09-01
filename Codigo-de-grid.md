# <!DOCTYPE html>
<html>
<head>
	<title></title>
</head>
<body>

<table border="2" width="500" style="background: color:gray">
<tr>
<th>IDGrupo</th> 
<th>Grupo</th>
<th>Descripción</th>
<th>ID_responsable</th>
<th>EDITAR</th>
<th>ELIMINAR</th>
</tr>


<?php
include('principal.php');
$consultar= "SELECT * FROM grupos";
$ejecutar=mysqli_query($con, $consultar);
$i=0;
while ($fila=mysqli_fetch_array($ejecutar) ){

$IDGrupo =$fila['IDGrupo'];
$Grupo=$fila ['Grupo'];
$Descripción=$fila ['Descripción'];
$ID_responsable=$fila ['ID_responsable'];

$i=$i++;
?>
<tr align="center">

<td><?php echo $IDGrupo ;?></td> 
<td><?php echo $Grupo;?></td>
<td><?php echo $Descripción;?></td>
<td><?php echo $ID_responsable;?></td>

<td> <a href="grilla.php? editar=<?php echo $id; ?>">Editar</a></td>
<td> <a href="grilla.php? borrar=<?php echo $id; ?>">Borrar</a></td>

</tr>
<?php } ?>
</table>
<?php

if (isset($_GET['editar'])) {
include('editar.php'); 
}
?>
</body>
</html>