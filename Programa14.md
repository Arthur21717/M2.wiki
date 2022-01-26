<?php
// Your code here!

$nom_de_mes = array("de gener", "de febrer", "de març", "d'abril", "de maig", "de juny", "de juliol", "d'agost", "de setembre", "d'octubre", "de novembre", "de desembre"); // Declaració del vector
$d=2;
$m=12;
$a=2022;
$num_mes=$m-1; // El primer terme del vector és 0 !
$nm=$nom_de_mes[$num_mes]; // Obtenció del valor del terme corresponent
echo $d . " " . $nm . " de " . $a . ".";
//var_dump($nom_de_mes);
echo $nom_de_mes[11];

?>
