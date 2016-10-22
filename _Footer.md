```java
new Thread(new Runnable() {
      @Override
      public void run() {
            BigBrother.keepWatching();                   
      }}).start();
```