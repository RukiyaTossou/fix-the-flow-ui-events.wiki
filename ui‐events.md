## schetsen

Ik heb op op papier een aantal schetsen gemaakt,  uiteindelijk heb ik op figma nog wat gemaakt om het duidelijker te maken. 
![image](https://github.com/RukiyaTossou/fix-the-flow-ui-events/assets/114156045/4206bba4-f678-4d46-8ff7-4c8df01c9dc5)
![image](https://github.com/RukiyaTossou/fix-the-flow-ui-events/assets/114156045/cf8654fd-ffa0-450c-82b6-1af81410362c)



## code

Dit is mijn javascript code 
```
let interaction = document.querySelector('a:nth-of-type(12)')

interaction.addEventListener('click', jumpHandler)
interaction.addEventListener('animationend', jumpHandler)



function jumpHandler() {
  interaction.classList.toggle('jump')
}

let frontend = document.querySelector("a:nth-of-type(1)");
let design = document.querySelector("a:nth-of-type(2)");
let and = document.querySelector("a:nth-of-type(3)");
let development = document.querySelector("a:nth-of-type(4)");
let sprint5 = document.querySelector("a:nth-of-type(5)");
let fix = document.querySelector("a:nth-of-type(6)");

```

Hier heb ik al mijn Event listeners bij elekaar gezet. 
```

frontend.addEventListener('click', colorChange)
design.addEventListener('mouseover', colorChange2)
and.addEventListener('dblclick', colorChange3)
development.addEventListener('keydown', keydown)
sprint5.addEventListener('wheel', onMouse)

```
De functies heb ik ook allemaal bij elkaar gezet. 

```
function colorChange() {
  frontend.classList.toggle('frontend-color')
}

function colorChange2() {
  design.classList.toggle('design')
}

function colorChange3() {
  and.classList.toggle('and')
}

function keydown() { 
  if (keydown ==="x") {
   return;  
  }
  development.classList.toggle('development')
}

function onMouse(){
  sprint5.classList.toggle('sprint5')
}
```