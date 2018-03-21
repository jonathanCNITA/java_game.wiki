## Some notes and tips durring this java works

### Random Numbers:
```java
import java.util.concurrent.ThreadLocalRandom;
//--
int randomNum;
// for a random number between 10 & 30
randomNum = ThreadLocalRandom.current().nextInt(10, 30 + 1);
```

### Convert String to int

```java
String text= "12"; 
int i; 

i = Integer.parseInt(phrase); 
```