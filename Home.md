Welcome to the Actividad_Reto wiki!

Frida Lizett Zavala Pérez A01275226

Actividad en clase.

Instrucciones de la actividad.

Desarrollar un programa en Processing que mueva un elemento en una pantalla de 680x680 pixeles. Debe usar las teclas "a, s, d, w" para mover el objeto de izquierda, abajo, derecha y arriba; respectivamente.

Cuando el objeto llegue al límite de la pantalla derecho, el fondo cambia a color rosa
Cuando el objeto llegue al límite de la pantalla izquierdo, el fondo cambia a color morado
Cuando el objeto llegue al límite de la pantalla inferior, el fondo cambia a color café
Cuando el objeto llegue al límite de la pantalla superior, el fondo cambia a color amarillo
Al iniciar la animación, el fondo es de color gris. Cambiará siempre y cuando se cumpla una de las condiciones anteriores.

Para iniciar definimos las variables que usaremos, la primera será para manipular el color del background, la segunda es para nuestro objeto de la clase figura.
```C
//variable
color fondo;
//variable de tipo clase 
Figura circulo;
```
Continuamos con el void setup, función donde definimos el color inicial del background, se establece el tamaño de la ventana y creamos nuestro objeto de la clase figura haciendo uso del constructor y el pase de parámetros.
```C
void setup(){
  fondo = color(160);
  size(680,680);
  //creacion del objeto
  circulo = new Figura(color(51,255,51), 100, 100, 5, 100, 100);
}
```
En la función void draw es donde se encuentran las condiciones que hacen que el movimiento se realice con las teclas definidas. En caso de que se cumplan dichas condiciones se manda a llamar una función específica para cada dirección de movimiento.
```C
//condiciones del programa y llamada a las funciones
void draw(){
  background(fondo);
  circulo.display();
  if((keyPressed == true) && (key =='a')){
    circulo.drive_a();
  }else if((keyPressed == true) && (key =='d')){
    circulo.drive_d();
  }else if((keyPressed == true) && (key =='w')){
    circulo.drive_w();
  }else if((keyPressed == true) && (key =='s')){
    circulo.drive_s();
  }
}

```

Definición de la clase y constructor (con el cual haremos el pase de parámetros al crear el objeto). Se definen los atributos para el color, las posiciones y velocidades en x y y respectivamente, al igual que los tamaños.
```C
//definición de la clase
class Figura{
  color c;
  float xpos;
  float ypos;
  float xspeed;
  float yspeed;
  float tam1;
  float tam2;
  
  
  //contructor
  Figura(color tempC, float tempXpos, float tempYpos, float tempXspeed, float temptam1, float temptam2) { 
    c = tempC;
    xpos = tempXpos;
    ypos = tempYpos;
    xspeed = tempXspeed;
    tam1 = temptam1;
    tam2 = temptam2;
  }
```

La función display dibuja nuestro objeto en este caso el elemento a mostrar será una elipse, aquí usamos los atributos como variables.
```C
//dibuja el círculo
  void display(){
  stroke(0);
  fill(c);
  rectMode(CENTER);
  ellipse(xpos,ypos,tam1,tam2);
  
  }
```
A continuación las funciones drive que fueron descritas para cada dirección de movimiento. Estas funciones son las que generan el movimiento haciendo uso de las posiciones en x y y, al igual que las velocidades. Para evitar que la figura salga de la ventana visible se pone un condicional que limita el rango de movimiento del objeto. Ahí mismo al llegar al borde de cada lado de la ventana se cambiará el color del background actualizándose la variable del color, manteniéndose así hasta que el objeto llegue a otro extremo y cumpla con otra condición.
```C
//función mueve con la tecla a
  void drive_a (){
    xpos = xpos - xspeed;
    if (xpos < tam1/2) {
      xpos = tam1/2;
      display();
      fondo = color(204, 153, 255);
      display();
    }
  }
  
  //función mueve con la tecla d
  void drive_d (){
    xpos = xpos + xspeed;
    if (xpos > width-tam1/2) {
      xpos = width-tam1/2;
      fondo = color (255, 153, 204);
      display();
    }
  }
  
  //función mueve con la tecla w
  void drive_w (){
    ypos = ypos - xspeed;
    if (ypos < tam2/2) {
      ypos = tam2/2;
      fondo = color(255, 255, 51);
      display();
    }
  }
  
  //función mueve con la tecla s
  void drive_s (){
    ypos = ypos + xspeed;
    if (ypos > height-tam2/2) {
      ypos = height-tam2/2;
      fondo = color(153, 76, 0);
      display();
    }
  }
```
Teniendo así el código finalizado para la aplicación, en este código se hizo uso de la definición de clases, atributos y métodos. Dibujar objetos, moverlos y manipularlos a través del teclado, del mismo modo realizar una acción determinada al cumplir con ciertas condiciones, en este caso cambiar el color del background y el movimiento.


Video demostrativo de la aplicación:

https://user-images.githubusercontent.com/100945720/156799895-226c5a52-15b5-4421-8d6f-290be5da9a07.mp4

