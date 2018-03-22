## Some notes and tips durring this java works
### Reindent in VS
<kbd>Ctrl</kbd><kbd>k</kbd><kbd>Ctrl</kbd><kbd>f</kbd>
### Random Numbers:
```java
import java.util.concurrent.ThreadLocalRandom;
//--
int randomNum;
// for a random number between 10 & 30
randomNum = ThreadLocalRandom.current().nextInt(10, 30 + 1);
```

Solution 2
```java
import java.util.Random;
//--
Random randomGenerator = new Random();
System.out.println(randomGenerator.nextInt(100));
```

### Convert String to int

```java
String text= "12"; 
int i; 

i = Integer.parseInt(phrase); 
```