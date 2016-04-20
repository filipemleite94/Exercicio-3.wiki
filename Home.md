Welcome to the Exercicio-3 wiki!

O polimorfismo é uma ferramenta que permite que uma mesma função seja interpretada de dois jeitos pela mesma função, um exemplo seria se, no exercício anterior quiséssemos implementar várias figuras geométricas e tivéssemos elemento que nos interessavam em todas elas como área ou perímetro. Ora, podemos fazer um switch-case que detecta qual é o tipo geométrico da figura e determinar o caso específico para cada caso, mas, com polimorfismo podemos usar um único texto que vai se referir a várias funções diferentes e dispensar esse switch-case deixando as funções para serem escritas nos objetos das subclasses e declarar as referidas funções como abstratas na superclasse.
Um texto que seria assim:
if(coisa.getClass().getName()=="triangulo") area=(b*h/2);
else if(coisa.getClass().getName()=="quadrado") area=b*h;
else if(coisa.getClass().getName()=="circulo" area=Math.PI*r*r;

Vai virar:
area=coisa.area();
Desde que a função esteja bem definida no objeto e tenha uma versão abstrata na superclasse, o que torna o programa muito mais organizado e fácil de verificar erros.