<?php
// Your code here!

$c= (random_int(0,100));


if (($c>=21) && ($c<=30)) {

echo "Bingo";
} elseif($c<10) {
    
echo "2do premio para ti";    
    
} else {

echo "Lamentabemente no acertaste";

//echo "<h1 style='text-align: center; font-size: 40px; color: red'>Lamentabemente no acertaste</h1>";
}



?>